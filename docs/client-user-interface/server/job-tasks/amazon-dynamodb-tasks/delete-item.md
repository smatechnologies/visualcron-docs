---
sidebar_label: 'Task Amazon DynamoDB - Delete Item'
hide_title: 'true'
---

## Task Amazon DynamoDB - Delete Item

The Amazon DynamoDB - Delete item Task deletes one item from an Amazon DynamoDB table by its primary key, using an Amazon Connection. Attribute filters make the delete conditional.

![DynamoDB - Delete item Task settings, with the Connection, Table name, Index comparison, and Attribute filters sections](../../../../../static/img/Client%20User%20Interface/Main%20Menu/Server/Jobs/Job%20Tasks/Tasks/Amazon%20DynamoDB%20Tasks/Delete%20Item.png)

The ***Main settings***, ***Flow***, ***On error***, ***Conditions***, and ***TimeOut*** tabs are the same for every Task; see [Job - Tasks](../../job-tasks).

### DynamoDB - Delete item tab

#### Connection

- _Connection_: the Amazon Connection to use; see [Connection - Amazon](../../connection-amazon). Click the button next to the list to manage Connections. The Client asks you to select a Connection before it saves the Task

The Task signs in with the _Access Key ID_ and _Secret Access Key_ of the Connection and connects to its _Region_. The other settings of the Connection do not apply to this Task.

#### Parameters

- _Table name_: the table that holds the item. Click the refresh button to fill the list with the tables of the account. The Client asks for a table name before it saves the Task. The table name accepts Variables

#### Index comparison

This section sets the primary key of the item to delete. It shows the key attributes of the table, each with its data type.

- _Partition key_: the value of the partition key. The comparison is always "="
- _Sort key_: the value of the sort key. This row appears only when the table has a sort key. The comparison is always "="

Both key values accept Variables.

#### Attribute filters

Attribute filters make the delete conditional. DynamoDB deletes the item only when the item matches every filter. When the list is empty, the Task deletes the item without a condition.

To add a filter, click _Add_. To change a filter, select it and click _Edit_, or double-click it. _Delete_ removes the selected filter, and _Clear all_ removes every filter. Each filter has these fields:

- _Name_: the name of the attribute to check
- The data type of the attribute: "String", "Number", or "Binary"
- The comparison, for example "=", "<>", "Between", "Contains", or "Begin with". For "Between", enter a second value in the _And_ field
- The value to compare with. For "Binary", enter the bytes as decimal numbers separated by commas, or click _Add/Edit Multi-Value_

The Task skips a filter whose value is empty. Filter values accept Variables. Attribute names do not accept Variables.

### Output

When the Task deletes an item, it writes one line for each attribute of the deleted item to the Task output, in the format `name="value"`. Only key and index attributes show their value. Other attributes show an empty value.

When the table has no item with that key, the Task output is "OK".

### Related topics

- [Connection - Amazon](../../connection-amazon)
- [Job - Tasks](../../job-tasks)
