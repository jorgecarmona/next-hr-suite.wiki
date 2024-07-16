# Problem Statement
As a developer, I need a DataGrid component that allows me to display and manage tabular data effectively. It supports various functionalities such as sorting, filtering and pagination to handle diverse data manipulation needs. The DataGrid component provides a flexible and user-friendly interface, making it easy for users to view and interact with large datasets within the application.

### Design
## **Sorting**

![Captura de Pantalla 2024-07-11 a la(s) 10 29 26 a  m](https://github.com/user-attachments/assets/7fd415a9-01d3-4f7b-8e2f-92191e6b608a)

## **Filtering**

![Captura de Pantalla 2024-07-11 a la(s) 10 29 59 a  m](https://github.com/user-attachments/assets/2120beb3-d251-48e9-a69a-1693214c249e)
![Captura de Pantalla 2024-07-11 a la(s) 10 30 24 a  m](https://github.com/user-attachments/assets/f6315295-4282-4b77-b391-750a5d0c739d)

## **Optional Sizes**

![image](https://github.com/user-attachments/assets/c76bc9f9-a5e1-4731-a5e8-3abfbfd86eb7)
 
**The following are the properties to be exposed:**

## Sorting
*   field: string;
*   operator: string;
*   value: 'primary' | 'secondary' | 'default' | 'inherit';  open: boolean;
*   id: () => void;


```
<DataGrid
  initialState={{
    filter: {
      filterModel: {
        items: [{ field: 'rating', operator: '>', value: '2.5' }],
      },
    },
  }}
/>

```

## Filtering



## Pagination

