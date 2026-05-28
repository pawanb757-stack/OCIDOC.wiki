# Telnet vs Ping

Both Ping and Telnet are networking tools used for troubleshooting but they check different things.

## What is Ping?

Ping is used to check whether a server or network device is reachable over the network.

**It uses:**

* ICMP protocol

* Tests connectivity only

### Why Use Ping?
* Check if server is reachable
* Verify network connectivity
* Troubleshoot network issues
* Test latency (response time)

**Real-Time Example**

Suppose you created an OCI Compute Instance.

You want to check:

“Is my server reachable?”

<img width="1057" height="175" alt="image" src="https://github.com/user-attachments/assets/1c4bb006-0e15-42a9-a12a-fdbb3d9c9580" />
Network connectivity exists.

# What is Telnet?

Telnet checks whether a specific port/service is open and reachable.

It uses:

* TCP protocol
* Port-based testing

 Why Use Telnet?

* Verify service availability
* Check open ports
* Test application connectivity
* Troubleshoot firewall rules

**Real-Time Example**

Suppose:

* Server is reachable via ping
* But SSH login is failing
<img width="1152" height="516" alt="image" src="https://github.com/user-attachments/assets/3d8c5f35-1471-473c-b241-54927c49939e" />

<img width="1031" height="407" alt="image" src="https://github.com/user-attachments/assets/6188f907-9f65-41f3-a83f-bd97a6bcc704" />


