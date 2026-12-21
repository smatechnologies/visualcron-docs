---
sidebar_label: 'Task Amazon SimpleDB - List Domains'
hide_title: 'true'
---

## Task Amazon SimpleDB - List Domains

The Amazon SimpleDB - List domains Task lists the domains of an Amazon SimpleDB account in one region, using an Amazon Connection.

![SimpleDB - List domains Task settings, with the Connection field](../../../../../static/img/Client%20User%20Interface/Main%20Menu/Server/Jobs/Job%20Tasks/Tasks/Amazon%20SimpleDB%20Tasks/List%20Domains.png)

The ***Main settings***, ***Flow***, ***On error***, ***Conditions***, and ***TimeOut*** tabs are the same for every Task; see [Job - Tasks](../../job-tasks).

### SimpleDB - List domains tab

#### Connection

- _Connection_: the Amazon Connection to use; see [Connection - Amazon](../../connection-amazon). Click the button next to the list to manage Connections. The Client asks you to select a Connection before it saves the Task

The Task signs in with the _Access Key ID_ and _Secret Access Key_ of the Connection and connects to its _Region_. The other settings of the Connection do not apply to this Task.

:::note

Amazon SimpleDB is available only in some AWS regions. Set the _Region_ of the Connection to a region that offers SimpleDB, for example "us-east-1".

:::

The Task lists the domains in the _Region_ of the Connection. It has no other settings.

### Output

The Task writes the name of each domain to the Task output, one name on each line.

### Related topics

- [Connection - Amazon](../../connection-amazon)
- [Job - Tasks](../../job-tasks)
