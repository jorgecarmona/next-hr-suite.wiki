# Problem Statement
As a developer I need a SnackBar component that allows me to display brief, informative messages to users. It supports different types, severities, and messages to suit various notification needs. The Snackbar component appears temporarily and floats above the UI to provide users with (non-critical) updates on an app's processes.

### Design
## **Basics**

![image](https://github.com/user-attachments/assets/d09bdbe5-929f-4412-bdc4-048afd70d894)
![image](https://github.com/user-attachments/assets/3dcd47f9-a5ac-43d3-a7ac-9b8da41af3e4)

## **Alerts**

![image](https://github.com/user-attachments/assets/f9a3057e-832f-451f-aa9b-9e1242762cfc)

 
**The following are the properties to be exposed:**

  * duration?: number;
  * message: string;
  * onClose?: () => void;
  * severity?: 'success' | 'info' | 'warning' | 'error';
  * transient?: boolean;
  * type?: 'default' | 'alert';
  * vertical?: 'top' | 'bottom';
  * horizontal?: 'left' | 'center' | 'right';
  * open: boolean;

`
  <Snackbar
        duration={3000}
        message="This is a message"
        onClose={() => setSnackbarOpen(false)}
        open={snackbarOpen}
        severity="error"
        type="alert"
        transient={true}
        horizontal="left"
        vertical="bottom"
      />
`

### Coments

Reviewed and approved ✅