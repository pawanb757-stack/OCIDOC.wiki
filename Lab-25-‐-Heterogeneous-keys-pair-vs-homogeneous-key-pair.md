# Key Pair in OCI

In Oracle Corporation OCI, a Key Pair is used for secure login authentication to compute instances (Linux servers).

A key pair contains:


<img width="952" height="257" alt="image" src="https://github.com/user-attachments/assets/8891afc0-1d41-48ce-914c-d0e0e65d317e" />

### Example

Suppose you have:

A house lock
A unique key

Only the correct key can open the lock.

Similarly:

Public key = Lock

Private key = Original key

OCI uses this system for secure SSH login.

# What is Homogeneous Key Pair?

**Definition**

A Homogeneous Key Pair means Both systems or environments use the same type of platform, technology, or architecture.

In simple terms:

Linux ↔ Linux
Same encryption standards
Same environment

### Example of Homogeneous Environment

**Suppose:**

Your laptop uses Linux

OCI server also uses Linux

Both support OpenSSH keys

This is a homogeneous setup.

**Homogeneous Key Pair in OCI**

Usually used when:

Linux admin connects to Linux VM

Same SSH standard used everywhere

# What is Heterogeneous Key Pair?

### Definition

A Heterogeneous Key Pair means Different systems, technologies, or platforms are communicating.

Example:

Windows ↔ Linux

Different authentication methods

Different environments

### Example of Heterogeneous Environment

**Suppose:**

User laptop = Windows

OCI server = Linux

Windows may use:

PuTTY

PPK key format

Linux server uses:

OpenSSH format

This becomes a heterogeneous environment.

<img width="1032" height="266" alt="image" src="https://github.com/user-attachments/assets/a7991f58-8eb0-45c2-b4ba-0433ff8a871c" />
<img width="802" height="295" alt="image" src="https://github.com/user-attachments/assets/83043fc2-a6e4-48a5-a11d-407f36f566d1" />
<img width="865" height="435" alt="image" src="https://github.com/user-attachments/assets/ebbbdce0-3f27-49f1-bc5f-18f72a3ba4e8" />

