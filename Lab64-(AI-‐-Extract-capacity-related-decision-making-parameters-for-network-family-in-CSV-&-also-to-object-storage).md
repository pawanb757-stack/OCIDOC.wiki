    import os
    import csv
    import json
    import oci

       # --- CONFIGURATION ---
       PARENT_COMPARTMENT_ID = "ocid1.compartment.oc1..aaaaaaaavztyqbuupf4k7ujbof5khvklliexzwsr6tow63jstydryk4vqkfa"
       BUCKET_NAME = "oci-compute-capacity-analysis-1789827527-d8f0ed"
       OUTPUT_DIR = "output"
       CSV_FILE_NAME = "oci_vcn_inventory.csv"

         # OCI Clients Initialization
        config = oci.config.from_file()
         identity_client = oci.identity.IdentityClient(config)
          virtual_network_client = oci.core.VirtualNetworkClient(config)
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

          # Step 4: VCN Details scan karein
        for comp in target_compartments:
           print(f"Scanning VCNs in compartment: {comp.name} ({comp.id})...")
       try:
               vcns = oci.pagination.list_call_get_all_results(
                 virtual_network_client.list_vcns,
                 compartment_id=comp.id
             ).data

               for vcn in vcns:
                 if vcn.lifecycle_state == 'TERMINATED':
                   continue

                  # CIDR blocks ko format karein
                      cidr_blocks_str = ", ".join(vcn.cidr_blocks) if getattr(vcn, 'cidr_blocks', None) else getattr(vcn, 'cidr_block', 'N/A')

                 output_data.append({
                    'compartment_name': comp.name,
                     'compartment_id': comp.id,
                     'vcn_name': getattr(vcn, 'display_name', 'N/A'),
                     'vcn_id': vcn.id,
                     'cidr_blocks': cidr_blocks_str,
                     'dns_label': getattr(vcn, 'dns_label', 'N/A'),
                     'vcn_domain_name': getattr(vcn, 'vcn_domain_name', 'N/A'),
                     'time_created': vcn.time_created.strftime('%Y-%m-%dT%H:%M:%SZ') if vcn.time_created else 'N/A'
                })

              except oci.exceptions.ServiceError as error:
                 print(f"Skipping VCNs in {comp.name}: {error.message}")

         # Step 5: CSV File mein Save karein
        os.makedirs(OUTPUT_DIR, exist_ok=True)
        csv_file_path = os.path.join(OUTPUT_DIR, CSV_FILE_NAME)

          fieldnames = [
         'compartment_name',
           'compartment_id',
           'vcn_name',
           'vcn_id',
        'cidr_blocks',
      'dns_label',
        'vcn_domain_name',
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
    'total_vcns_found': len(output_data),
    'csv_path': csv_file_path,
    'bucket': BUCKET_NAME,
    'object': CSV_FILE_NAME,
    'upload_status': verification.status,
    'content_length': verification.headers.get('content-length')
     }, indent=2))

<img width="1877" height="742" alt="image" src="https://github.com/user-attachments/assets/15128acf-bdcb-4228-8d85-38b3964e16a2" />

<img width="1876" height="732" alt="image" src="https://github.com/user-attachments/assets/1386b9cb-628e-47ca-b0a6-d2bcc4607310" />

<img width="1672" height="181" alt="image" src="https://github.com/user-attachments/assets/17db70ca-268b-4d4d-ba96-3eaf59fa1701" />
