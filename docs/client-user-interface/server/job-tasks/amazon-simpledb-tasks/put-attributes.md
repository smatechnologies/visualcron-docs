---
sidebar_label: 'Task Amazon SimpleDB - Put Attributes'
hide_title: 'true'
---

## Task Amazon SimpleDB - Put Attributes

The Amazon SimpleDB - Put attributes Task writes attributes to an item in an Amazon SimpleDB domain, using an Amazon Connection. When the domain has no item with that name, SimpleDB creates the item.

![SimpleDB - Put attributes Task settings, with the Connection, Domain name, Item name, and Update condition fields](../../../../../static/img/Client%20User%20Interface/Main%20Menu/Server/Jobs/Job%20Tasks/Tasks/Amazon%20SimpleDB%20Tasks/Put%20attributes.png)

The ***Main settings***, ***Flow***, ***On error***, ***Conditions***, and ***TimeOut*** tabs are the same for every Task; see [Job - Tasks](../../job-tasks).

### SimpleDB - Put attributes tab

#### Connection

- _Connection_: the Amazon Connection to use; see [Connection - Amazon](../../connection-amazon). Click the button next to the list to manage Connections. The Client asks you to select a Connection before it saves the Task

The Task signs in with the _Access Key ID_ and _Secret Access Key_ of the Connection and connects to its _Region_. The other settings of the Connection do not apply to this Task.

:::note

Amazon SimpleDB is available only in some AWS regions. Set the _Region_ of the Connection to a region that offers SimpleDB, for example "us-east-1".

:::

#### Parameters

- _Domain name_: the domain that holds the item. Click the refresh button to fill the list with the domains of the account. The Client asks for a domain name before it saves the Task
- _Item name_: the name of the item to write. The Client asks for an item name before it saves the Task

#### Update condition

- "None": the Task sends the request without a condition. This is the default, and the two fields below are unavailable
- "Attribute exists": the condition requires that the item has the attribute in _Attribute name_
- "Attribute do not exists": the condition requires that the item does not have the attribute in _Attribute name_
- _Attribute name_: the name of the attribute that the condition checks
- _Attribute value_: the value of the attribute that the condition checks

#### Attribute items

Attribute items are the attributes that the Task writes. To add an attribute, click _Add_. To change an attribute, select it and click _Edit_, or double-click it. _Delete_ removes the selected attribute, and _Clear all_ removes every attribute. The _Add/Edit attribute item_ window has these fields:

- _Name_: the name of the attribute
- _Value_: the value of the attribute
- _Replace_: when selected, the value replaces the existing values of the attribute. When cleared, SimpleDB adds the value to the existing values

The domain name, the item name, and the names and values of the attribute items accept Variables.

### Output

When SimpleDB accepts the request, the Task output is "Success".

### Related topics

- [Connection - Amazon](../../connection-amazon)
- [Job - Tasks](../../job-tasks)
