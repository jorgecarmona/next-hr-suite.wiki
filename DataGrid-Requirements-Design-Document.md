# Problem Statement
As a developer, I need a DataGrid component that allows me to display and manage tabular data effectively. It supports various functionalities such as sorting, filtering and pagination to handle diverse data manipulation needs. The DataGrid component provides a flexible and user-friendly interface, making it easy for users to view and interact with large datasets within the application.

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
*   color?: 'primary' | 'secondary' | 'default' | 'inherit';  open: boolean;
*   onClick: () => void;
*   open: boolean;
*   onClose: () => void;
*   content: React.ReactNode;
*   actions: DialogAction[];"

```<Dialog open={open} onClose={onClose}>
      <DialogTitle>{title}</DialogTitle>
      <DialogContent>{content}</DialogContent>
      <DialogActions>
        {actions.map((action, index) => (
          <Button
            key={index}
            onClick={action.onClick}
            color={action.color || 'primary'}
          >
            {action.label}
          </Button>
        ))}
      </DialogActions>
    </Dialog>
```

