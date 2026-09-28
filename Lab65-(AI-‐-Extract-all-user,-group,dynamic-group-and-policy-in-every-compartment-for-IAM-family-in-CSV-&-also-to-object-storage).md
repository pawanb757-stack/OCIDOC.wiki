         import os
         import csv
         import json
         import oci

        # --- CONFIGURATION ---
        PARENT_COMPARTMENT_ID = "ocid1.tenancy.oc1..aaaaaaaabu6k373dxjtdouaasv5gsg2ra2eqgftnmy52sf7ozj2wytiwjdyq"
        BUCKET_NAME = "oci-compute-capacity-analysis-1789827527-d8f0ed"
        OUTPUT_DIR = "output"
        CSV_FILE_NAME = "oci_policies_inventory.csv"

         # OCI Clients Initialization
     config = oci.config.from_file()
     identity_client = oci.identity.IdentityClient(config)
      object_storage_client = oci.object_storage.ObjectStorageClient(config)

     tenancy_id = config['tenancy']

        print(f"Fetching parent compartment and hierarchical child compartments for ID: {PARENT_COMPARTMENT_ID}...")

         # Step 1: Tenancy ke saare compartments fetch karein
       all_compartments = oci.pagination.list_call_get_all_results(
       identity_client.list_compartments,
       compartment_id=tenancy_id,
       compartment_id_in_subtree=True,
       access_level='ACCESSIBLE'
    ).data

      # Step 2: Parent compartment details fetch karein
    try:
         parent_comp = identity_client.get_compartment(PARENT_COMPARTMENT_ID).data
         except oci.exceptions.ServiceError as e:
         print(f"Error fetching parent compartment: {e.message}")
           raise SystemExit(e)

      # Step 3: Hierarchical active child compartments filter karein (Recursive)
      def get_child_compartments(parent_id, all_comps):
       children = []
     for c in all_comps:
           if c.compartment_id == parent_id and c.lifecycle_state == 'ACTIVE':
            children.append(c)
            children.extend(get_child_compartments(c.id, all_comps))
       return children

        target_compartments = [parent_comp] + get_child_compartments(PARENT_COMPARTMENT_ID, all_compartments)
         print(f"Found total {len(target_compartments)} active compartment(s) in hierarchy.")

      output_data = []

       # Step 4: Policy Details scan karein
       for comp in target_compartments:
          print(f"Scanning IAM Policies in compartment: {comp.name} ({comp.id})...")
        try:
              policies = oci.pagination.list_call_get_all_results(
                 identity_client.list_policies,
                  compartment_id=comp.id
              ).data

              for policy in policies:
               if policy.lifecycle_state == 'TERMINATED':
                continue

            # Multiple policy statements ko single line text mein combine karne ke liye
            statements_str = " | ".join(policy.statements) if getattr(policy, 'statements', None) else "N/A"

            output_data.append({
                'policy_name': getattr(policy, 'name', 'N/A'),
                'policy_id': policy.id,
                'compartment_name': comp.name,
                'compartment_id': comp.id,
                'description': getattr(policy, 'description', 'N/A'),
                'statements': statements_str,
                'time_created': policy.time_created.strftime('%Y-%m-%dT%H:%M:%SZ') if policy.time_created else 'N/A'
            })

             except oci.exceptions.ServiceError as error:
             print(f"Skipping Policies in {comp.name}: {error.message}")

      # Step 5: CSV File mein Save karein
        os.makedirs(OUTPUT_DIR, exist_ok=True)
       csv_file_path = os.path.join(OUTPUT_DIR, CSV_FILE_NAME)

        fieldnames = [
        'policy_name',
         'policy_id',
        'compartment_name',
        'compartment_id',
         'description',
        'statements',
          'time_created'
    ]

          with open(csv_file_path, mode='w', newline='', encoding='utf-8') as csv_file:
          writer = csv.DictWriter(csv_file, fieldnames=fieldnames)
           writer.writeheader()
          writer.writerows(output_data)

        print(f"CSV successfully generated at: {csv_file_path}")

         # Step 6: CSV ko Object Storage Bucket mein Upload karein
         namespace = object_storage_client.get_namespace().data

        with open(csv_file_path, 'rb') as csv_file:
         object_storage_client.put_object(
        namespace_name=namespace,
        bucket_name=BUCKET_NAME,
        object_name=CSV_FILE_NAME,
        put_object_body=csv_file,
        content_type='text/csv'
        )
      
        verification = object_storage_client.head_object(namespace, BUCKET_NAME, CSV_FILE_NAME)

         # Print Final Summary JSON
         print(json.dumps({
              'parent_compartment_id': PARENT_COMPARTMENT_ID,
              'total_compartments_scanned': len(target_compartments),
              'total_policies_found': len(output_data),
              'csv_path': csv_file_path,
              'bucket': BUCKET_NAME,
              'object': CSV_FILE_NAME,
              'upload_status': verification.status,
              'content_length': verification.headers.get('content-length')
       }, indent=2))
<img width="1835" height="776" alt="image" src="https://github.com/user-attachments/assets/2fe7a0b3-be30-4108-92cd-54833407b5bb" />
<img width="1871" height="585" alt="image" src="https://github.com/user-attachments/assets/30a82442-8780-4c2e-bcfe-f6bf6ed9f8d5" />

<img width="1912" height="382" alt="image" src="https://github.com/user-attachments/assets/3bdc98e6-8efd-41da-880b-3013517b124c" />
