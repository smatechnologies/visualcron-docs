---
sidebar_label: 'Task Amazon DynamoDB - Query Item'
hide_title: 'true'
---

## Task Amazon DynamoDB - Query Item

The Amazon DynamoDB - Query item Task reads items from an Amazon DynamoDB table, using an Amazon Connection. A query finds the items with one partition key value, in the table or in a secondary index. A scan reads the whole table or index. Attribute filters limit the items that either one returns.

![DynamoDB - Query item Task settings, with the Connection, Parameters, Index comparison, and Attribute filters sections](../../../../../static/img/Client%20User%20Interface/Main%20Menu/Server/Jobs/Job%20Tasks/Tasks/Amazon%20DynamoDB%20Tasks/Query%20Item.png)

The ***Main settings***, ***Flow***, ***On error***, ***Conditions***, and ***TimeOut*** tabs are the same for every Task; see [Job - Tasks](../../job-tasks).

### DynamoDB - Query item tab

#### Connection

- _Connection_: the Amazon Connection to use; see [Connection - Amazon](../../connection-amazon). Click the button next to the list to manage Connections. The Client asks you to select a Connection before it saves the Task

The Task signs in with the _Access Key ID_ and _Secret Access Key_ of the Connection and connects to its _Region_. The other settings of the Connection do not apply to this Task.

#### Parameters

- _Table name_: the table to read. Click the refresh button to fill the list with the tables of the account. The Client asks for a table name before it saves the Task. The table name accepts Variables
- _Index name_: the table key or the secondary index to read. Click the refresh button to fill the list. An entry that starts with "[Table]" is the primary key of the table. An entry that starts with "[Index]" is a secondary index. Each entry shows the names of its key attributes
- _Sort key_, the list below _Index name_: "Query" or "Scan". Default: "Query". For "Scan", the Client hides the _Index comparison_ section

#### Index comparison

This section sets the key values of a query. It shows the key attributes of the entry selected in _Index name_, each with its data type.

- The first row is the partition key. Enter the value to find. The comparison is always "="
- The second row is the sort key. It appears only when the selected entry has a sort key. Select a comparison, such as "=" or "Between", and enter the value. For "Between", enter the second value in the field below

Both key values accept Variables.

#### Attribute filters

Attribute filters limit the items that the Task returns to the items that match every filter. They apply to a query and to a scan.

To add a filter, click _Add_. To change a filter, select it and click _Edit_, or double-click it. _Delete_ removes the selected filter, and _Clear all_ removes every filter. Each filter has these fields:

- _Name_: the name of the attribute to check
- The data type of the attribute: "String", "Number", or "Binary"
- The comparison, for example "=", "<>", "Between", "Contains", or "Begin with". For "Between", enter a second value in the _And_ field
- The value to compare with. For "Binary", enter the bytes as decimal numbers separated by commas, or click _Add/Edit Multi-Value_

The Task skips a filter whose value is empty. Filter values accept Variables. Attribute names do not accept Variables.

### Output tab

- _Include field names_: writes the name before each value, followed by the field separator. Cleared by default
- _Field separator_: the character between a name and its value. Default: "Tab"
- _Line break_: the character written after each value. Default: "CrLf"
- _Text qualifier_: a character written before and after each value: none, a double quote, or a single quote. Default: none
- _Indent XML_: when selected, the Client sets _Line break_ to "NoLineBreak" and _Field separator_ to "None", and makes both fields unavailable
- _Show attributes_: the attributes to return. Click the refresh button to fill the list with the key and index attributes of the table. When no attribute is selected, the Task returns every attribute
- _Only count_: when selected, the Task returns the number of matching items instead of the items. _Show attributes_ and _Descending order_ are unavailable
- _Descending order_: when selected, a query returns the items in descending order of the sort key

### Output

The Task writes one line for each attribute of each item to the Task output. When _Include field names_ is selected, each line starts with the attribute name and the field separator. Only key and index attributes show their value. Other attributes show an empty value. Binary values are written as Base64 text.

When _Only count_ is selected, the Task writes the number of matching items. When _Include field names_ is also selected, the line starts with "Count".

### Related topics

- [Connection - Amazon](../../connection-amazon)
- [Job - Tasks](../../job-tasks)
