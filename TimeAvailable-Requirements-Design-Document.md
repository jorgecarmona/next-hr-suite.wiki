## Problem Statement
As a developer I need a component that allows me to display information related to the user's time availability.

## Design
![Screenshot 2024-06-25 164853](https://github.com/jorgecarmona/next-hr-suite/assets/137454549/cb5344d5-b974-4267-adf0-81fc7bea6326)

## Requirements
the following are the properties to be expected.

`data: [`
  `{`
    `title: string;`
    `timeUsed: number;`
    `timeRemaining: number;`
  `}`
`];`

```
<TimeAvailable data={data} />
```