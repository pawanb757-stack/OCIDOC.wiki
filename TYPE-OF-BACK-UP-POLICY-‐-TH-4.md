“## OCI provides **Gold, Silver, Bronze**, and Custom backup policies. These define backup frequency and retention based on data importance.”

**What is Backup Policy in OCI?**

A backup policy is a rule that tells OCI:

When to take backup (daily/weekly)

How long to keep it (retention)

How often full backup happens

 It helps in data protection and recovery

**1.**Gold Policy** (High Protection)**

**Features**:

Daily incremental backup

Weekly full backup

Long retention (e.g., 30–60 days)

**Example:**

A banking or payroll server

If data is lost today, you can restore yesterday’s backup easily

**2.**Silver Policy (Medium Protection)****

Features:

Daily incremental backup

Weekly full backup

Medium retention (e.g., 15–30 days)

Example:

A college management system

Important data is safe but cost is controlled

**3. Bronze Policy (Basic Protection)**

Features:

Weekly full backup only

Short retention (e.g., 7–15 days)

Example:

A training lab or test server

 If data is lost, backup is available but not very frequen

**4. Custom Policy (User-defined)**

Features:

You decide schedule (daily/weekly/monthly)

You decide retention period

Flexible as per need

Example:

A company wants backup only on month-end

 Create custom policy for last day of every month

## Where Backup Policy is Used in OCI

**Block Volume** → Data disk backup

**Boot Volume** → OS disk backup

**Database** → Automatic DB backup


