# Problem Statement 

As a developer I need a skeleton component that allows me to improve the user experience by providing visual feedback during data loading. 

## Some of the key benefits are: 
**Enhanced User Experience** – Skeletons can provide users with a clear indication that content is being loaded, reassuring them that the application is responsive and working. Using placeholders (skeleton) in the layout of the actual content helps them understand what to expect when the data loads.

**Reduce Perceived Load Time** – Skeletons help users remain engaged with the application making it visually appealing even during data fetching. They also make the transition from loading state to displaying data seamless, creating a smoother user experience.

### Improved Development Process
**Design consistency** - Skeletons maintain the layout's structure during loading, helping to keep the interface stable and visually consistent. And can be used as placeholders during the development phase, allowing designers to see the expected layout even before the actual data is integrated.

**Simplified State Management** - Skeletons provide a simple way to manage loading states without the need for custom loading indicators or spinners, reducing development time and effort.

# Design

### Variants 
![image](https://github.com/user-attachments/assets/281b8c8c-f608-4ac0-871e-9b015c3c645d)
![image](https://github.com/user-attachments/assets/3ead4133-b534-4e86-88c5-510c3146b05d)
![image](https://github.com/user-attachments/assets/61f784cd-388c-4649-b529-d1a003ff8c43)
![image](https://github.com/user-attachments/assets/826d2bda-b64f-41bf-8cb2-18c5d62cef72)

## Animations
![image](https://github.com/user-attachments/assets/609d5098-162d-4b98-b190-d6e156ea94ff)

## Component
![image](https://github.com/user-attachments/assets/b71fd3cd-edc3-41a5-a91e-f17fcaccac5e)

## Inferring Dimensions 
![image](https://github.com/user-attachments/assets/e4a65ab4-1b2f-4da7-9635-18deb86355a1)

# Requirements
Skeleton is a wrapper for [MUI Skeleton](https://mui.com/material-ui/react-skeleton/)

The following are the properties to be exposed:

* animation?: 'pulse' | 'wave' | 'false'
* children?: React.ReactNode
* classes?: object.
* component?: string | React.ReactNode
* height: number | string
* sx?: object
* variant?: 'circular' | 'rectangular' | 'rounded' | 'text' | string
* width: number | string

/// ingenieros, el componente soporta Inferring dimensions?

```
<Skeleton 
  animation='wave'
  component='span'
  height= 40
  variant='rectangular'
  width= '60%'
>
  {children}
</Skeleton>
```