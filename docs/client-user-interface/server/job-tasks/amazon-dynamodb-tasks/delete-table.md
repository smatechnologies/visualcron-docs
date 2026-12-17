---
sidebar_label: 'Task Amazon DynamoDB - Delete Table'
hide_title: 'true'
---

## Task Amazon DynamoDB - Delete Table

The Amazon DynamoDB - Delete table Task deletes a table and all of its items from Amazon DynamoDB, using an Amazon Connection.

![DynamoDB - Delete table Task settings, with the Connection and Table name fields](../../../../../static/img/Client%20User%20Interface/Main%20Menu/Server/Jobs/Job%20Tasks/Tasks/Amazon%20DynamoDB%20Tasks/Delete%20Table.png)

The ***Main settings***, ***Flow***, ***On error***, ***Conditions***, and ***TimeOut*** tabs are the same for every Task; see [Job - Tasks](../../job-tasks).

### DynamoDB - Delete table tab

#### Connection

- _Connection_: the Amazon Connection to use; see [Connection - Amazon](../../connection-amazon). Click the button next to the list to manage Connections. The Client asks you to select a Connection before it saves the Task

The Task signs in with the _Access Key ID_ and _Secret Access Key_ of the Connection and connects to its _Region_. The other settings of the Connection do not apply to this Task.

#### Parameters

- _Table name_: the table to delete. Click the refresh button to fill the list with the tables of the account. The Client asks for a table name before it saves the Task. The table name accepts Variables

### Output

When DynamoDB accepts the request, the Task output is "Success".

### Related topics

- [Connection - Amazon](../../connection-amazon)
- [Job - Tasks](../../job-tasks)
