# Problem Statement 

As a developer, I need a Skeleton component that allows me to display clear and effective visual feedback during data loading in my web applications. This Skeleton component should facilitate the integration of loading indicators in various situations, enhancing the user experience by providing a visual indication that content is loading.**

# Design

Desing 1. 
![image](https://github.com/user-attachments/assets/caad8f65-8153-4930-bb7d-2112b2a36a49)


Design 2.
![image](https://github.com/user-attachments/assets/38d76952-2c57-4baf-acb2-896882173792)

Design 3.
![image](https://github.com/user-attachments/assets/1315b1d2-d99e-45b5-8858-b73e56727bf5)

# Requirements

The following are the properties to be exposed:

* animation : "wave" | false
* children: node
* classes: object.
* height: number
* sx: 
* variant: "circular"| "rectangular"|"rounded"| "text"
* widht: number 
* component: elementType

<Skeleton variant="circular" width={40} height={40} />

<Skeleton animation="wave" />

<Skeleton
  sx={{ bgcolor: 'grey.900' }}
  variant="rectangular"
  width={210}
  height={118}
/>

