---
sidebar_label: 'Task Amazon SimpleDB - Create Domain'
hide_title: 'true'
---

## Task Amazon SimpleDB - Create Domain

The Amazon SimpleDB - Create domain Task creates a domain in Amazon SimpleDB, using an Amazon Connection.

![SimpleDB - Create domain Task settings, with the Connection and Domain name fields](../../../../../static/img/Client%20User%20Interface/Main%20Menu/Server/Jobs/Job%20Tasks/Tasks/Amazon%20SimpleDB%20Tasks/Create%20Domain.png)

The ***Main settings***, ***Flow***, ***On error***, ***Conditions***, and ***TimeOut*** tabs are the same for every Task; see [Job - Tasks](../../job-tasks).

### SimpleDB - Create domain tab

#### Connection

- _Connection_: the Amazon Connection to use; see [Connection - Amazon](../../connection-amazon). Click the button next to the list to manage Connections. The Client asks you to select a Connection before it saves the Task

The Task signs in with the _Access Key ID_ and _Secret Access Key_ of the Connection and connects to its _Region_. The other settings of the Connection do not apply to this Task.

:::note

Amazon SimpleDB is available only in some AWS regions. Set the _Region_ of the Connection to a region that offers SimpleDB, for example "us-east-1".

:::

#### Parameters

- _Domain name_: the name of the new domain. The Client asks for a domain name before it saves the Task. The domain name accepts Variables

### Output

When SimpleDB creates the domain, the Task output is "Success".

### Related topics

- [Connection - Amazon](../../connection-amazon)
- [Job - Tasks](../../job-tasks)
