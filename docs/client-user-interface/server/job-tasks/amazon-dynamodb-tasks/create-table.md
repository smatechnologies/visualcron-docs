---
sidebar_label: 'Task Amazon DynamoDB - Create Table'
hide_title: 'true'
---

## Task Amazon DynamoDB - Create Table

The Amazon DynamoDB - Create table Task creates a table in Amazon DynamoDB, using an Amazon Connection. You set the primary key of the table, and you can add secondary indexes.

![DynamoDB - Create table Task settings, with the Connection, Parameters, Provision, and Secondary indexes sections](../../../../../static/img/Client%20User%20Interface/Main%20Menu/Server/Jobs/Job%20Tasks/Tasks/Amazon%20DynamoDB%20Tasks/Create%20Table.png)

The ***Main settings***, ***Flow***, ***On error***, ***Conditions***, and ***TimeOut*** tabs are the same for every Task; see [Job - Tasks](../../job-tasks).

### DynamoDB - Create table tab

#### Connection

- _Connection_: the Amazon Connection to use; see [Connection - Amazon](../../connection-amazon). Click the button next to the list to manage Connections. The Client asks you to select a Connection before it saves the Task

The Task signs in with the _Access Key ID_ and _Secret Access Key_ of the Connection and connects to its _Region_. The other settings of the Connection do not apply to this Task.

#### Parameters

- _Table name_: the name of the new table. The Client asks for a table name before it saves the Task
- _Primary key_: the name of the partition key attribute, and its data type in the list next to it: "String", "Number", or "Binary". Default data type: "String". The Client asks for a primary key before it saves the Task
- _Add sort key_: when selected, shows a field for the name of the sort key attribute and a list for its data type
- _Use default settings_: when selected, hides the _Provision_ and _Secondary indexes_ sections, and the Task creates the table without secondary indexes

The table name and the key attribute names accept Variables.

#### Provision

- _Read/write capacity mode_: "On-demand" or "Provisioned". Default: "On-demand"
- _Read capacity units_ and _Write capacity units_: the capacity of the table. Available for "Provisioned"

#### Secondary indexes

The list shows the secondary indexes that the Task creates with the table. Its columns are _Name_, _Type_, _Partition key_, _Sort key_, and _Projected attributes_. _Type_ shows "LSI" for a local secondary index and "GSI" for a global secondary index.

To add an index, click _Add_. To change an index, select it and click _Edit_, or double-click it. _Delete_ removes the selected index, and _Clear all_ removes every index. The _Add/Edit secondary index_ window has these fields:

- _Name_: the name of the index. _OK_ is available when the name is not empty
- _Create as Local Secondary Index_: when selected, the Task creates a local secondary index. When cleared, it creates a global secondary index
- _Partition key_: the name of the partition key attribute of the index, and its data type: "String", "Number", or "Binary"
- _Add sort key_: when selected, shows a field for the name of the sort key attribute and a list for its data type
- _Projection type_: the attributes that the index holds: "All", "Keys only", or "Include". For "Include", enter the attribute names, or click _Add/Edit Multi-Value_
- _Use default settings_: when selected, a global secondary index takes the capacity of the table, and the capacity fields of the index are unavailable
- _Read/write capacity mode_, _Read capacity units_, and _Write capacity units_: the capacity of a global secondary index. The unit fields are available for "Provisioned"

### Output

When DynamoDB accepts the request, the Task output is "OK".

### Related topics

- [Connection - Amazon](../../connection-amazon)
- [Job - Tasks](../../job-tasks)
