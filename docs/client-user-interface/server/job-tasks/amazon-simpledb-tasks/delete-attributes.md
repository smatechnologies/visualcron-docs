---
sidebar_label: 'Task Amazon SimpleDB - Delete Attributes'
hide_title: 'true'
---

## Task Amazon SimpleDB - Delete Attributes

The Amazon SimpleDB - Delete attributes Task deletes attributes from one item in an Amazon SimpleDB domain, using an Amazon Connection.

![SimpleDB - Delete attributes Task settings, with the Connection, Domain name, Item name, and Update condition fields](../../../../../static/img/Client%20User%20Interface/Main%20Menu/Server/Jobs/Job%20Tasks/Tasks/Amazon%20SimpleDB%20Tasks/Delete%20Attributes.png)

The ***Main settings***, ***Flow***, ***On error***, ***Conditions***, and ***TimeOut*** tabs are the same for every Task; see [Job - Tasks](../../job-tasks).

### SimpleDB - Delete attributes tab

#### Connection

- _Connection_: the Amazon Connection to use; see [Connection - Amazon](../../connection-amazon). Click the button next to the list to manage Connections. The Client asks you to select a Connection before it saves the Task

The Task signs in with the _Access Key ID_ and _Secret Access Key_ of the Connection and connects to its _Region_. The other settings of the Connection do not apply to this Task.

:::note

Amazon SimpleDB is available only in some AWS regions. Set the _Region_ of the Connection to a region that offers SimpleDB, for example "us-east-1".

:::

#### Parameters

- _Domain name_: the domain that holds the item. Click the refresh button to fill the list with the domains of the account. The Client asks for a domain name before it saves the Task
- _Item name_: the name of the item. The Client asks for an item name before it saves the Task

#### Update condition

- "None": the Task sends the request without a condition. This is the default, and the field below is unavailable
- "Attribute exists": the condition requires that the item has the attribute in _Attribute name_
- "Attribute do not exists": the condition requires that the item does not have the attribute in _Attribute name_
- _Attribute name_: the name of the attribute that the condition checks

#### Attribute items

Attribute items are the attributes that the Task deletes. To add an attribute, click _Add_. To change an attribute, select it and click _Edit_, or double-click it. _Delete_ removes the selected attribute from the list, and _Clear all_ removes every attribute from the list. The _Add/Edit attribute item_ window has these fields:

- _Name_: the name of the attribute
- _Value_: the value of the attribute

The domain name, the item name, and the names and values of the attribute items accept Variables.

### Output

When SimpleDB accepts the request, the Task output is "Success".

### Related topics

- [Connection - Amazon](../../connection-amazon)
- [Job - Tasks](../../job-tasks)
