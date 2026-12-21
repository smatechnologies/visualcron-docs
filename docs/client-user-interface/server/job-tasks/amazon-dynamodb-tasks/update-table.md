---
sidebar_label: 'Task Amazon DynamoDB - Update Table'
hide_title: 'true'
---

## Task Amazon DynamoDB - Update Table

The Amazon DynamoDB - Update table Task changes an existing Amazon DynamoDB table, using an Amazon Connection. It changes the provisioned capacity of the table, and it creates, updates, or deletes global secondary indexes.

![DynamoDB - Update table Task settings, with the Connection, Parameters, Provision, and Secondary indexes sections](../../../../../static/img/Client%20User%20Interface/Main%20Menu/Server/Jobs/Job%20Tasks/Tasks/Amazon%20DynamoDB%20Tasks/Update%20Table.png)

The ***Main settings***, ***Flow***, ***On error***, ***Conditions***, and ***TimeOut*** tabs are the same for every Task; see [Job - Tasks](../../job-tasks).

### DynamoDB - Update table tab

#### Connection

- _Connection_: the Amazon Connection to use; see [Connection - Amazon](../../connection-amazon). Click the button next to the list to manage Connections. The Client asks you to select a Connection before it saves the Task

The Task signs in with the _Access Key ID_ and _Secret Access Key_ of the Connection and connects to its _Region_. The other settings of the Connection do not apply to this Task.

#### Parameters

- _Table name_: the table to change. Click the refresh button to fill the list with the tables of the account. The Client asks for a table name before it saves the Task

#### Provision

- _Read/write capacity mode_: "On-demand" or "Provisioned". Default: "On-demand". For "On-demand", the capacity fields are unavailable and the Task sends no capacity for the table
- _Read capacity units_ and _Write capacity units_: the new capacity of the table. Available for "Provisioned"

#### Secondary indexes

The list shows the changes that the Task makes to the global secondary indexes of the table. Its columns are _Action_, _Name_, _Key(s)_, _Type_, _Read/write capacity_, and _Projected attributes_.

To add a change, click _Add_. To edit a change, select it and click _Edit_, or double-click it. _Delete_ removes the selected change from the list, and _Clear all_ removes every change. The _Add/Edit secondary index_ window has these fields:

- _Name_: the name of the index. _OK_ is available when the name is not empty
- The action, in the list next to _Name_: "Create", "Update", or "Delete". Default: "Create"
- _Create as Local Secondary Index_: unavailable in this Task
- _Partition key_: the name of the partition key attribute of the index, and its data type: "String", "Number", or "Binary"
- _Add sort key_: when selected, shows a field for the name of the sort key attribute and a list for its data type
- _Projection type_: the attributes that the index holds: "All", "Keys only", or "Include". For "Include", enter the attribute names, or click _Add/Edit Multi-Value_
- _Use default settings_: when selected, the index takes the capacity that this Task sets for the table, and the capacity fields of the index are unavailable
- _Read/write capacity mode_, _Read capacity units_, and _Write capacity units_: the capacity of the index. The unit fields are available for "Provisioned"

The action sets which fields are available:

| Action | _Primary key_ section | _Provision_ section |
|---|---|---|
| "Create" | Available | Available |
| "Update" | Unavailable | Available |
| "Delete" | Unavailable | Unavailable |

"Create" adds a global secondary index with the name, keys, projection, and capacity that you enter. "Update" changes the capacity of the index with that name. "Delete" removes the index with that name.

### Output

When DynamoDB accepts the request, the Task output is "OK".

### Related topics

- [Connection - Amazon](../../connection-amazon)
- [Job - Tasks](../../job-tasks)
