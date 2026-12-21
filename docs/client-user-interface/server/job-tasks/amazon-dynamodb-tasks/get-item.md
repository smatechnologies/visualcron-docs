---
sidebar_label: 'Task Amazon DynamoDB - Get Item'
hide_title: 'true'
---

## Task Amazon DynamoDB - Get Item

The Amazon DynamoDB - Get item Task reads one item from an Amazon DynamoDB table by its primary key, using an Amazon Connection.

![DynamoDB - Get item Task settings, with the Connection, Table name, and Index comparison fields](../../../../../static/img/Client%20User%20Interface/Main%20Menu/Server/Jobs/Job%20Tasks/Tasks/Amazon%20DynamoDB%20Tasks/Get%20Item.png)

The ***Main settings***, ***Flow***, ***On error***, ***Conditions***, and ***TimeOut*** tabs are the same for every Task; see [Job - Tasks](../../job-tasks).

### DynamoDB - Get item tab

#### Connection

- _Connection_: the Amazon Connection to use; see [Connection - Amazon](../../connection-amazon). Click the button next to the list to manage Connections. The Client asks you to select a Connection before it saves the Task

The Task signs in with the _Access Key ID_ and _Secret Access Key_ of the Connection and connects to its _Region_. The other settings of the Connection do not apply to this Task.

#### Parameters

- _Table name_: the table to read. Click the refresh button to fill the list with the tables of the account. The Client asks for a table name before it saves the Task. The table name accepts Variables

#### Index comparison

This section sets the primary key of the item. It shows the key attributes of the table, each with its data type.

- _Partition key_: the value of the partition key. The comparison is always "="
- _Sort key_: the value of the sort key. This row appears only when the table has a sort key. The comparison is always "="

Both key values accept Variables.

### Output tab

- _Include field names_: writes the name before each value, followed by the field separator. Cleared by default
- _Field separator_: the character between a name and its value. Default: "Tab"
- _Line break_: the character written after each value. Default: "CrLf"
- _Text qualifier_: a character written before and after each value: none, a double quote, or a single quote. Default: none
- _Indent XML_: when selected, the Client sets _Line break_ to "NoLineBreak" and _Field separator_ to "None", and makes both fields unavailable
- _Show attributes_: the attributes to return. Click the refresh button to fill the list with the key and index attributes of the table. When no attribute is selected, the Task returns every attribute

### Output

When the item exists, the Task writes one line for each attribute of the item to the Task output. When _Include field names_ is selected, each line starts with the attribute name and the field separator. Only key and index attributes show their value. Other attributes show an empty value. Binary values are written as Base64 text.

When the table has no item with that key, the Task output is "OK".

### Related topics

- [Connection - Amazon](../../connection-amazon)
- [Job - Tasks](../../job-tasks)
