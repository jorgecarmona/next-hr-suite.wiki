# Snackbar Component Design Document
As a developer I need a SnackBar component that allows me to display brief, informative messages to users. It supports different types, severities, and messages to suit various notification needs.
 
**Props**
1. type
* Description: Defines the type of the Snackbar.
* Type: default | alert
* Default Value: default
* Options:
     default: Standard Snackbar.
     alert: Snackbar with a specific severity level.

2. severity
* Description: Indicates the severity level of the alert. Only applicable when type is alert.
* Type: success | info | warning | error
* Default Value: info
* Options:
    success: For successful operations or confirmations.
    info: For general information.
    warning: For warnings about potential issues.
    error: For error messages or failed operations.
3. message
* Description: The message text to be displayed in the Snackbar.
* Type: string
* Default Value: ""