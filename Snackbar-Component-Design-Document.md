# Problem Statement
As a developer I need a SnackBar component that allows me to display brief, informative messages to users. It supports different types, severities, and messages to suit various notification needs. The Snackbar component appears temporarily and floats above the UI to provide users with (non-critical) updates on an app's processes.

### Design
## **Basics**

![image](https://github.com/user-attachments/assets/d09bdbe5-929f-4412-bdc4-048afd70d894)
![image](https://github.com/user-attachments/assets/3dcd47f9-a5ac-43d3-a7ac-9b8da41af3e4)

## **Alerts**

![image](https://github.com/user-attachments/assets/f9a3057e-832f-451f-aa9b-9e1242762cfc)

 
**The following are the properties to be exposed:**

  * type: 'default' | 'alert';
  * severity?: 'success' | 'error' | 'warning' | 'info';
  * message: string
  * duration?: number;
  * transient?: boolean;
  * icon?: IconType;

`<Snackbar 
  type="alert" 
  severity="success" 
  message="This is a success message" 
  duration={3000} 
  transient={true} 
  icon: {IconType.Add}
/>`

### Coments

Reviewed and approved ✅