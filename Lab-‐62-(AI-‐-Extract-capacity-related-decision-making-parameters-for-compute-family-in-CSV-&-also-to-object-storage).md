       import os
       import csv
       import json
       import oci

       config = oci.config.from_file()
       identity_client = oci.identity.IdentityClient(config)
        compute_client = oci.core.ComputeClient(config)
      object_storage_client = oci.object_storage.ObjectStorageClient(config)
       tenancy_id = config['tenancy']
       target_name = 'St_practice3'

        print('Fetching St_practice3 compartment...')
       compartments = identity_client.list_compartments(
    compartment_id=tenancy_id,
    compartment_id_in_subtree=True,
    access_level='ACCESSIBLE',
     ).data
          target = next((item for item in compartments if 'practice3' in item.name.lower() and item.lifecycle_state == 'ACTIVE'), None)
       if target is None:
       raise SystemExit(f'Active compartment not found: {target_name}')

    availability_domains = identity_client.list_availability_domains(tenancy_id).data
        output_data = []
      print(f'Extracting shapes for {target_name}...')
        for ad in availability_domains:
      try:
         shapes = oci.pagination.list_call_get_all_results(
            compute_client.list_shapes,
            compartment_id=target.id,
            availability_domain=ad.name,
        ).data
        for shape in shapes:
            output_data.append({
                'availability_domain': ad.name,
                'compartment_name': target.name,
                'compartment_id': target.id,
                'shape_name': getattr(shape, 'shape', 'N/A'),
                'ocpus': getattr(shape, 'ocpus', 'N/A'),
                'memory_in_gbs': getattr(shape, 'memory_in_gbs', 'N/A'),
            })
    except oci.exceptions.ServiceError as error:
        print(f'Skipping {ad.name}: {error.status}')

        output_dir = 'output'
        os.makedirs(output_dir, exist_ok=True)
        csv_file_path = os.path.join(output_dir, 'oci_compute_capacity.csv')
        fieldnames = ['availability_domain', 'compartment_name', 'compartment_id', 'shape_name', 'ocpus', 'memory_in_gbs']
         with open(csv_file_path, mode='w', newline='', encoding='utf-8') as csv_file:
         writer = csv.DictWriter(csv_file, fieldnames=fieldnames)
        writer.writeheader()
       writer.writerows(output_data)

     bucket = 'oci-compute-capacity-analysis-1789827527-d8f0ed'
    namespace = object_storage_client.get_namespace().data
       with open(csv_file_path, 'rb') as csv_file:
      object_storage_client.put_object(
        namespace_name=namespace,
        bucket_name=bucket,
        object_name='oci_compute_capacity.csv',
        put_object_body=csv_file,
        content_type='text/csv',
    )
        verification = object_storage_client.head_object(namespace, bucket, 'oci_compute_capacity.csv')
      print(json.dumps({
    'compartment': target.name,
    'compartment_id': target.id,
    'row_count': len(output_data),
    'csv': csv_file_path,
    'bucket': bucket,
    'object': 'oci_compute_capacity.csv',
    'upload_status': verification.status,
    'content_length': verification.headers.get('content-length'),
         }, indent=2))
     
<img width="1831" height="597" alt="image" src="https://github.com/user-attachments/assets/7966ded1-2256-4d22-a0de-1eb51378db77" />
<img width="1877" height="762" alt="image" src="https://github.com/user-attachments/assets/164c72af-7634-4dc7-b7c7-4e5fcb3339c5" />
<img width="1882" height="615" alt="image" src="https://github.com/user-attachments/assets/255d4426-85c5-41dc-a7c9-7a0be3525fcd" />
