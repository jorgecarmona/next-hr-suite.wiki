### Problem Stament
As a developer I need a SnackBar component that allows me to display brief, informative messages to users. It supports different types, severities, and messages to suit various notification needs.

### Design
## **Basics**

![image](https://github.com/user-attachments/assets/d09bdbe5-929f-4412-bdc4-048afd70d894)
![image](https://github.com/user-attachments/assets/3dcd47f9-a5ac-43d3-a7ac-9b8da41af3e4)

## **Alerts**

![image](https://github.com/user-attachments/assets/f9a3057e-832f-451f-aa9b-9e1242762cfc)

 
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

`
<Snackbar .../>

<Snackbar type="alert" severity="success" message="This is snackbar"/>
`