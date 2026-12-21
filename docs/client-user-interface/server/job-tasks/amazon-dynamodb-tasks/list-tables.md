---
sidebar_label: 'Task Amazon DynamoDB - List Tables'
hide_title: 'true'
---

## Task Amazon DynamoDB - List Tables

The Amazon DynamoDB - List tables Task lists the tables of an Amazon DynamoDB account in one region, using an Amazon Connection.

![DynamoDB - List tables Task settings, with the Connection field](../../../../../static/img/Client%20User%20Interface/Main%20Menu/Server/Jobs/Job%20Tasks/Tasks/Amazon%20DynamoDB%20Tasks/List%20Tables.png)

The ***Main settings***, ***Flow***, ***On error***, ***Conditions***, and ***TimeOut*** tabs are the same for every Task; see [Job - Tasks](../../job-tasks).

### DynamoDB - List tables tab

#### Connection

- _Connection_: the Amazon Connection to use; see [Connection - Amazon](../../connection-amazon). Click the button next to the list to manage Connections. The Client asks you to select a Connection before it saves the Task

The Task signs in with the _Access Key ID_ and _Secret Access Key_ of the Connection and connects to its _Region_. The other settings of the Connection do not apply to this Task.

The Task lists the tables in the _Region_ of the Connection. It has no other settings.

### Output

The Task writes the name of each table to the Task output, one name on each line.

### Related topics

- [Connection - Amazon](../../connection-amazon)
- [Job - Tasks](../../job-tasks)
