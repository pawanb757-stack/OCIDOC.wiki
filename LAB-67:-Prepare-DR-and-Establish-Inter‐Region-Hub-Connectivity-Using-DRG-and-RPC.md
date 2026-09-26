
<img width="1536" height="1024" alt="image" src="https://github.com/user-attachments/assets/d7c1f1d8-f710-4c50-8189-462c04e5aa2e" />





<html>
<body>
<!--StartFragment--><html><head></head><body><h1>OCI Disaster Recovery Setup and Inter-Region Connectivity Using DRG and RPC</h1><h2>1. Lab Objective</h2><p>The objective of this lab is to build a basic Disaster Recovery (DR) network in a secondary Oracle Cloud Infrastructure (OCI) region and establish secure private communication between the Primary and DR environments.</p><p>The lab demonstrates how to:</p><ul><li><p>Create a DR VCN in another OCI region.</p></li><li><p>Configure public and private subnets.</p></li><li><p>Deploy and attach a Dynamic Routing Gateway (DRG).</p></li><li><p>Create Remote Peering Connections (RPCs).</p></li><li><p>Establish inter-region peering between two DRGs.</p></li><li><p>Configure routing for private 


IP communication.</p></li><li><p>Configure ICMP security rules.</p></li><li><p>Deploy a test compute instance in the DR environment.</p></li><li><p>Validate connectivity between the Primary and DR regions.</p></li><li><p>Troubleshoot common inter-region connectivity problems.</p></li></ul><hr><h1>2. Lab Environment</h1><h3>Primary Environment</h3><p><strong>Region:</strong> Mumbai (<code inline="">ap-mumbai-1</code>)</p><p><strong>Primary Hub VCN:</strong> <code inline="">10.10.0.0/24</code></p>
Component | CIDR / Details
-- | --
Hub VCN | 10.10.0.0/24

Public Subnet | 10.10.0.0/26

Private Subnet | 10.10.0.64/26

Bastion Server | 10.10.0.x

DRG | mumbai-hub-drg

RPC | mumbai-to-hyd-rpc

<hr><h1>8. Interview Questions and Answers</h1><h3>Q1. What is the purpose of an RPC in OCI?</h3><p><strong>Answer:</strong><br>A Remote Peering Connection allows VCNs in different OCI regions to communicate privately through OCI's backbone network.</p><hr><h3>Q2. What is the role of the DRG?</h3><p><strong>Answer:</strong><br>A Dynamic Routing Gateway provides routing between a VCN and other networks such as another VCN, an on-premises network, or a remotely peered OCI region.</p><hr><h3>Q3. Is creating an RPC enough to establish connectivity?</h3><p><strong>Answer:</strong><br>No. The RPCs must be peered, and the required routes must be configured through the DRGs and VCN route tables. Security rules must also permit the required traffic.</p><hr><h3>Q4. Why should VCN CIDRs not overlap?</h3><p><strong>Answer:</strong><br>Overlapping address ranges make routing ambiguous because the same destination IP range can exist on both sides. Separate CIDR ranges provide a clear routing path.</p><hr><h3>Q5. What routes are required in this lab?</h3><p><strong>Answer:</strong></p><p>Mumbai:</p><pre><code class="language-text">10.20.0.0/24 → Mumbai DRG
</code></pre><p>Hyderabad:</p><pre><code class="language-text">10.10.0.0/24 → Hyderabad DRG
</code></pre><p>This provides the forward and return paths.</p><hr><h3>Q6. How did you verify inter-region connectivity?</h3><p><strong>Answer:</strong><br>I first verified that the RPCs were in the <code inline="">PEERED</code> state. I then checked the DRG and VCN route tables and security rules. Finally, I connected to the Mumbai bastion and pinged the Hyderabad VM using its private IP.</p><hr><h3>Q7. What would you check if RPC is PEERED but ping fails?</h3><p><strong>Answer:</strong></p><p>I would troubleshoot layer by layer:</p><pre><code class="language-text">RPC
 ↓
DRG Attachment
 ↓
DRG Route Table
 ↓
VCN Route Table
 ↓
Security List / NSG
 ↓
OS Firewall
 ↓
VM
</code></pre><p>I would also verify that the test VM is deployed in the correct VCN and subnet.</p><hr><h3>Q8. Why use private IP instead of public IP for this test?</h3><p><strong>Answer:</strong><br>The objective is to validate private inter-region connectivity. Using the private IP confirms that traffic is travelling through the OCI networking path rather than through the public internet.</p><hr><h3>Q9. What happens if the ICMP security rule is removed?</h3><p><strong>Answer:</strong><br>The network route can remain available, but the security policy will block ICMP traffic. Therefore, the ping will fail even though the RPC and routing configuration are still operational.</p><hr><h3>Q10. What is the difference between DRG and RPC?</h3><p><strong>Answer:</strong></p><p><strong>DRG</strong> is the routing component that connects a VCN to other networks.</p><p><strong>RPC</strong> is the peering component used to establish connectivity between DRGs located in different OCI regions.</p><p>A simplified view is:</p><pre><code class="language-text">VCN
 |
DRG
 |
RPC
 |
OCI Backbone
 |
RPC
 |
DRG
 |
VCN
</code></pre><hr><h1>9. Final Connectivity Flow</h1><p>The complete traffic path in this lab is:</p><pre><code class="language-text">Mumbai Bastion
10.10.0.x
     |
     | Destination: 10.20.0.x
     |
Mumbai VCN Route Table
     |
     | 10.20.0.0/24 → DRG
     |
Mumbai DRG
     |
Mumbai RPC
     |
     | OCI Backbone
     |
Hyderabad RPC
     |
Hyderabad DRG
     |
Hyderabad VCN Route Table
     |
     | 10.20.0.0/24
     |
Hyderabad Test VM
10.20.0.x
</code></pre><p>The return traffic follows the reverse path:</p><pre><code class="language-text">Hyderabad VM
     ↓
Hyderabad DRG
     ↓
Hyderabad RPC
     ↓
OCI Backbone
     ↓
Mumbai RPC
     ↓
Mumbai DRG
     ↓
Mumbai VCN
     ↓
Mumbai Bastion
</code></pre><p>This completes the basic <strong>OCI inter-region private connectivity and DR network preparation lab using DRG and RPC</strong>.</p></body></html><!--EndFragment-->
</body>
</html>