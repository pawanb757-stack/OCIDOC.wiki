# What is a Topic?
 Definition

A Topic is a communication channel where messages (alerts/events) are sent.

Think of it like a WhatsApp group:

Many people join
One message → reaches everyone.


# What is a Notification?
Definition

A Notification is the actual message/alert sent through a topic to subscribers.

 Example:

“Server is down”
“Backup completed”
“High CPU usage detected”

**When to Use It**

**Monitoring Alerts:**

Get notified when CPU usage is high or a database is down.


**Infrastructure Changes**:

Get an alert when someone deletes a resource or changes a security rule.

**Automation:**

Automatically scale resources or trigger backups by linking a notification to an OCI Function.


**Steps to create Notification:**
1.Log in to your OCI Console.

2.Open the Navigation Menu select Developer service & Click on Notification
<img width="1862" height="897" alt="image" src="https://github.com/user-attachments/assets/942ffbd9-1bad-4f10-b2c2-475b49beba9a" />

Choose the Correct Compartment
On the left side of the screen, ensure you have selected the correct Compartment where you want the Topic to reside & hit Create topic.
<img width="988" height="695" alt="image" src="https://github.com/user-attachments/assets/954aea19-0f7e-4040-a0c6-d652a3db13a0" />

create topic details;
In the dialog box, enter the following:
o Name: Give it a clear, descriptive name (e.g., Network_Alarms_Topic).

o Description (Optional): Briefly explain what this topic is for & click on create.
<img width="1897" height="860" alt="image" src="https://github.com/user-attachments/assets/0131f9e0-469c-40c0-8bce-f4ade2d49431" />

Add a Subscription
A Topic is just a "container" until you add a subscription to tell OCI where to send the data.
Click on the Name of the topic you just created
<img width="1902" height="776" alt="image" src="https://github.com/user-attachments/assets/85b2a03c-1a3c-4cac-b221-0e88a77f4c9e" />
Click Create Subscription.
<img width="1907" height="708" alt="image" src="https://github.com/user-attachments/assets/ac1f4602-1625-45f7-a29a-0c95cc69baa2" />

Select a Protocol (e.g., Email).

Enter the Value (e.g., your email address).

Click Create.
<img width="1907" height="917" alt="image" src="https://github.com/user-attachments/assets/d8105486-d069-4840-9405-d6c720e63125" />
Check your inbox for a "Notification Subscription Confirmation" email from Oracle.

Click the Confirm Subscription link in that email.

Refresh your OCI Console; the status should now change to Deleted (if rejected) or Active.
<img width="1908" height="850" alt="image" src="https://github.com/user-attachments/assets/4235577d-7bfb-4646-8ff8-a2e4881037ad" />

