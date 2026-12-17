---
sidebar_label: 'Task Amazon SimpleDB - Delete Domain'
hide_title: 'true'
---

## Task Amazon SimpleDB - Delete Domain

The Amazon SimpleDB - Delete domain Task deletes a domain and all of its items from Amazon SimpleDB, using an Amazon Connection.

![SimpleDB - Delete domain Task settings, with the Connection and Domain name fields](../../../../../static/img/Client%20User%20Interface/Main%20Menu/Server/Jobs/Job%20Tasks/Tasks/Amazon%20SimpleDB%20Tasks/Delete%20Domain.png)

The ***Main settings***, ***Flow***, ***On error***, ***Conditions***, and ***TimeOut*** tabs are the same for every Task; see [Job - Tasks](../../job-tasks).

### SimpleDB - Delete domain tab

#### Connection

- _Connection_: the Amazon Connection to use; see [Connection - Amazon](../../connection-amazon). Click the button next to the list to manage Connections. The Client asks you to select a Connection before it saves the Task

The Task signs in with the _Access Key ID_ and _Secret Access Key_ of the Connection and connects to its _Region_. The other settings of the Connection do not apply to this Task.

:::note

Amazon SimpleDB is available only in some AWS regions. Set the _Region_ of the Connection to a region that offers SimpleDB, for example "us-east-1".

:::

#### Parameters

- _Domain name_: the domain to delete. Click the refresh button to fill the list with the domains of the account. The Client asks for a domain name before it saves the Task. The domain name accepts Variables

### Output

When SimpleDB accepts the request, the Task output is "Success".

### Related topics

- [Connection - Amazon](../../connection-amazon)
- [Job - Tasks](../../job-tasks)
