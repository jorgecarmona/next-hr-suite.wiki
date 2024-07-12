### Problem Stament
As a developer I need a SnackBar component that allows me to display brief, informative messages to users. It supports different types, severities, and messages to suit various notification needs.

### Design
## **Basics**

![image](https://github.com/user-attachments/assets/01464482-ecaf-4958-a26a-c48e9df98643)
## **Alerts**

![image](https://github.com/user-attachments/assets/7cb18462-aa60-4a2a-a9f9-3e5c6b6be2a0)

 
**The following are the properties to be exposed:**

* Type: default | alert
* severity: success | info | warning | error
    Default Value: info
* Options:
    success: For successful operations or confirmations.
    info: For general information.
    warning: For warnings about potential issues.
    error: For error messages or failed operations.
* message: string
    Default Value: ""