# Problem Statement
As a developer, I need a Dialog component that allows me to display modal windows to users. It supports different types, severities, and messages to suit various interaction needs. The Dialog component can be used for critical information, user confirmations, or complex forms and floats above the UI to ensure user focus and interaction. The Dialog provides a flexible way to handle user input and feedback within an app's processes.

### Design
## **Alerts**

![image](https://github.com/user-attachments/assets/5f2aae89-7192-4ffa-b41a-72dba6e3c7e6)

## **Form dialogs**

![image](https://github.com/user-attachments/assets/127491cb-6511-4aab-b3d7-4c282afde11b)

## **Optional Sizes**

![image](https://github.com/user-attachments/assets/1a882199-c118-4820-9ce8-bc40baa0a599)

 
**The following are the properties to be exposed:**

*   label: string;
*   title: string;
*   color?: 'primary' | 'secondary' | 'default' | 'inherit';  
*   open: boolean;
*   onClick: () => void;
*   open: boolean;
*   onClose: () => void;
*   content: React.ReactNode;
*   actions: DialogAction[];"
*   type?: 'button' | 'submit' | 'reset'; 

```   <Dialog open={open} onClose={onClose}>
      <DialogTitle>{title}</DialogTitle>
      <DialogContent>{content}</DialogContent>
      <DialogActions>
        {actions.map((action, index) => (
          <Button
            key={index}
            onClick={action.onClick}
            color={action.color || 'primary'}
            type={action.type || 'button'}
          >
            {action.label}
          </Button>
        ))}
      </DialogActions>
    </Dialog>
``` 

