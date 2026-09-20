      I want to complete my OCI Compute capacity analysis lab in the **OCI Cloud Shell Code Editor**, not my local VS Code.

     Please automate these steps:

     1. Open/use the OCI Cloud Shell Code Editor.
     2. Create a project folder named `oci-compute-capacity-analysis`.
     3. Create the Python file `oci_compute_capacity.py`.
     4. Create a virtual environment and install the OCI Python SDK.
     5. Use my existing `~/.oci/config` for authentication.
     6. Collect ONLY OCI Compute shape/capacity data:

      * Shape name
     * Shape family
     * OCPU
     * Memory
     * Network bandwidth
     * GPU/VPU
     * Architecture
      * Flexible shape details
    7. Generate `oci_compute_capacity.csv`.
    8. Store the CSV in an `output` folder.
    9. Upload ONLY this CSV to my existing OCI Object Storage bucket using `put_object()`.
    10. Do not collect or analyze Object Storage data.
    11. Do not create, modify, or delete OCI resources. Only upload the CSV.
    12. Verify that the CSV was uploaded successfully.
    13. Create a simple README explaining the lab.

   Use the correct OCI Python SDK APIs. Do not guess API attributes.

<img width="1845" height="740" alt="image" src="https://github.com/user-attachments/assets/646f444c-3618-4243-a602-7feaf3450cdd" />


Start from the project-folder creation and proceed step-by-step. If any information is required from me, ask only for that information.


<img width="1166" height="740" alt="image" src="https://github.com/user-attachments/assets/4ae7b50b-c8e0-49e2-bbdf-461981867d17" />

