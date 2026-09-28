       import os
       import csv
        import json
        import oci

       # --- CONFIGURATION ---
       PARENT_COMPARTMENT_ID = "ocid1.compartment.oc1..aaaaaaaavztyqbuupf4k7ujbof5khvklliexzwsr6tow63jstydryk4vqkfa"
        BUCKET_NAME = "oci-compute-capacity-analysis-1789827527-d8f0ed"
       OUTPUT_DIR = "output"
       CSV_FILE_NAME = "oci_storage_resources_inventory.csv"

         # OCI Clients Initialization
        config = oci.config.from_file()
        identity_client = oci.identity.IdentityClient(config)
       compute_client = oci.core.ComputeClient(config)
      block_storage_client = oci.core.BlockstorageClient(config)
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

       # Step 3: Hierarchical active child compartments filter karein
      def get_child_compartments(parent_id, all_comps):
       children = []
      for c in all_comps:
        if c.compartment_id == parent_id and c.lifecycle_state == 'ACTIVE':
            children.append(c)
            children.extend(get_child_compartments(c.id, all_comps))
    return children

        target_compartments = [parent_comp] + get_child_compartments(PARENT_COMPARTMENT_ID, all_compartments)
     print(f"Found total {len(target_compartments)} active compartment(s) in hierarchy.")

     namespace = object_storage_client.get_namespace().data
    output_data = []

       # Step 4: Storage resources scan karein (Block Volumes + Object Storage Buckets)
     for comp in target_compartments:
    print(f"Scanning storage resources in compartment: {comp.name} ({comp.id})...")
    
    # ---------------------------------------------------------
    # A. BLOCK VOLUMES & ATTACHMENT MAPPING
    # ---------------------------------------------------------
    try:
        # Pre-fetch volume attachments to map volumes to instance IDs
        attachments = oci.pagination.list_call_get_all_results(
            compute_client.list_volume_attachments,
            compartment_id=comp.id
        ).data

        attachment_map = {}
        for att in attachments:
            if att.lifecycle_state in ['ATTACHED', 'ATTACHING']:
                attachment_map[att.volume_id] = {
                    'instance_id': getattr(att, 'instance_id', 'N/A'),
                    'attachment_type': getattr(att, 'attachment_type', 'N/A')
                }

        # Fetch Block Volumes
        volumes = oci.pagination.list_call_get_all_results(
            block_storage_client.list_volumes,
            compartment_id=comp.id
        ).data

        for vol in volumes:
            if vol.lifecycle_state == 'TERMINATED':
                continue

            att_info = attachment_map.get(vol.id, {})
            auto_tune = "AutoTune: Enabled" if getattr(vol, 'is_auto_tune_enabled', False) else "AutoTune: Disabled"
            
            output_data.append({
                'compartment_name': comp.name,
                'compartment_id': comp.id,
                'availability_domain': getattr(vol, 'availability_domain', 'N/A'),
                'resource_name': getattr(vol, 'display_name', 'N/A'),
                'resource_id': vol.id,
                'storage_type': 'Block Volume',
                'size_gb': getattr(vol, 'size_in_gbs', 'N/A'),
                'object_count': 'N/A',
                'storage_tier_performance': f"VPU/GB: {getattr(vol, 'vpus_per_gb', 'N/A')}",
                'attached_to_instance_id': att_info.get('instance_id', 'Unattached'),
                'attachment_type': att_info.get('attachment_type', 'Unattached'),
                'public_access_type': 'N/A',
                'encryption_key_id': getattr(vol, 'kms_key_id', 'Oracle-Managed'),
                'auto_tiering_versioning': auto_tune,
                'time_created': vol.time_created.strftime('%Y-%m-%dT%H:%M:%SZ') if vol.time_created else 'N/A'
            })
       except oci.exceptions.ServiceError as error:
        print(f"Skipping Block Volumes in {comp.name}: {error.message}")

    # ---------------------------------------------------------
    # B. OBJECT STORAGE BUCKETS
    # ---------------------------------------------------------
    try:
        buckets = oci.pagination.list_call_get_all_results(
            object_storage_client.list_buckets,
            namespace_name=namespace,
            compartment_id=comp.id
        ).data

        for b in buckets:
            # Detailed details fetch karein size/object count calculate karne ke liye
            bucket_info = object_storage_client.get_bucket(
                namespace_name=namespace,
                bucket_name=b.name,
                fields=['approximateCount', 'approximateSize', 'autoTiering']
                ).data

            raw_size = getattr(bucket_info, 'approximate_size', 0) or 0
            size_gb = round(raw_size / (1024**3), 2)
            
            auto_tier = getattr(bucket_info, 'auto_tiering', 'Disabled')
            versioning = getattr(bucket_info, 'versioning', 'Disabled')
            auto_tier_ver_str = f"AutoTiering: {auto_tier} | Versioning: {versioning}"

            output_data.append({
                'compartment_name': comp.name,
                'compartment_id': comp.id,
                'availability_domain': 'Regional',
                'resource_name': bucket_info.name,
                'resource_id': getattr(bucket_info, 'id', 'N/A'),
                'storage_type': 'Object Storage',
                'size_gb': size_gb,
                'object_count': getattr(bucket_info, 'approximate_count', 0),
                'storage_tier_performance': getattr(bucket_info, 'storage_tier', 'Standard'),
                'attached_to_instance_id': 'N/A',
                'attachment_type': 'N/A',
                'public_access_type': getattr(bucket_info, 'public_access_type', 'NoPublicAccess'),
                'encryption_key_id': getattr(bucket_info, 'kms_key_id', 'Oracle-Managed'),
                'auto_tiering_versioning': auto_tier_ver_str,
                'time_created': bucket_info.time_created.strftime('%Y-%m-%dT%H:%M:%SZ') if bucket_info.time_created else 'N/A'
            })
            except oci.exceptions.ServiceError as error:
        print(f"Skipping Object Buckets in {comp.name}: {error.message}")

       # Step 5: Save to CSV
    os.makedirs(OUTPUT_DIR, exist_ok=True)
      csv_file_path = os.path.join(OUTPUT_DIR, CSV_FILE_NAME)

    fieldnames = [
    'compartment_name',
    'compartment_id',
    'availability_domain',
    'resource_name',
    'resource_id',
    'storage_type',
    'size_gb',
    'object_count',
    'storage_tier_performance',
    'attached_to_instance_id',
    'attachment_type',
    'public_access_type',
    'encryption_key_id',
    'auto_tiering_versioning',
    'time_created'
   ]

     with open(csv_file_path, mode='w', newline='', encoding='utf-8') as csv_file:
    writer = csv.DictWriter(csv_file, fieldnames=fieldnames)
    writer.writeheader()
    writer.writerows(output_data)

               print(f"CSV successfully generated at: {csv_file_path}")

            # Step 6: Upload CSV to Object Storage
         with open(csv_file_path, 'rb') as csv_file:
         object_storage_client.put_object(
        namespace_name=namespace,
        bucket_name=BUCKET_NAME,
        object_name=CSV_FILE_NAME,
        put_object_body=csv_file,
        content_type='text/csv'
      )

     verification = object_storage_client.head_object(namespace, BUCKET_NAME, CSV_FILE_NAME)

   # Print Summary Output
     print(json.dumps({
    'parent_compartment_id': PARENT_COMPARTMENT_ID,
    'total_compartments_scanned': len(target_compartments),
    'total_storage_resources_found': len(output_data),
    'csv_path': csv_file_path,
    'bucket': BUCKET_NAME,
    'object': CSV_FILE_NAME,
    'upload_status': verification.status,
    'content_length': verification.headers.get('content-length')
   }, indent=2))

<img width="1821" height="722" alt="image" src="https://github.com/user-attachments/assets/f435d521-dfcf-44cf-961a-e4db09d8f338" />
<img width="1630" height="667" alt="image" src="https://github.com/user-attachments/assets/aaf24d37-b80c-442f-8f24-673b9d064d03" />

<img width="1857" height="226" alt="image" src="https://github.com/user-attachments/assets/3e95ecd8-fd21-4a16-a7c6-7656468c6aab" />

