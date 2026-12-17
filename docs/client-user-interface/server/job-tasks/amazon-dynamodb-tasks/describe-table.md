---
sidebar_label: 'Task Amazon DynamoDB - Describe Table'
hide_title: 'true'
---

## Task Amazon DynamoDB - Describe Table

The Amazon DynamoDB - Describe table Task reads the details of an Amazon DynamoDB table, such as its status, its key attributes, its capacity, and its secondary indexes, and writes them to the Task output. It uses an Amazon Connection.

![DynamoDB - Describe table Task settings, with the Connection and Table name fields](../../../../../static/img/Client%20User%20Interface/Main%20Menu/Server/Jobs/Job%20Tasks/Tasks/Amazon%20DynamoDB%20Tasks/Describe%20Table.png)

The ***Main settings***, ***Flow***, ***On error***, ***Conditions***, and ***TimeOut*** tabs are the same for every Task; see [Job - Tasks](../../job-tasks).

### DynamoDB - Describe table tab

#### Connection

- _Connection_: the Amazon Connection to use; see [Connection - Amazon](../../connection-amazon). Click the button next to the list to manage Connections. The Client asks you to select a Connection before it saves the Task

The Task signs in with the _Access Key ID_ and _Secret Access Key_ of the Connection and connects to its _Region_. The other settings of the Connection do not apply to this Task.

#### Parameters

- _Table name_: the table to describe. Click the refresh button to fill the list with the tables of the account. The Client asks for a table name before it saves the Task. The table name accepts Variables

### Output tab

- _Include field names_: writes the name before each value, followed by the field separator. Cleared by default
- _Field separator_: the character between a name and its value. Default: "Tab"
- _Line break_: the character written after each value. Default: "CrLf"
- _Text qualifier_: a character written before and after each value: none, a double quote, or a single quote. Default: none
- _Show field infos_: the details that the Task writes. All details are selected by default

| Detail in _Show field infos_ | Name in the output | Value |
|---|---|---|
| "TableName" | `TableName` | The name of the table |
| "CreationDateTime" | `CreationDateTime` | The date and time when the table was created |
| "TableStatus" | `TableStatus` | The status of the table |
| "TableArn" | `TableArn` | The Amazon Resource Name of the table |
| "ItemCount" | `ItemCount` | The number of items that DynamoDB reports for the table |
| "TableSizeBytes" | `TableSizeBytes` | The size of the table in bytes |
| "KeySchema" | `KeySchema` | The key type and the name of each key attribute of the table |
| "ProvisionedThroughput" | `Table.ProvisionedThroughput` | The read and write capacity units of the table |
| "GlobalSecondaryIndexName" | `GSI(n).Name` | The name of a global secondary index |
| "GlobalSecondaryIndexKey" | `GSI(n).Key` | The key type and the name of each key attribute of the index |
| "GlobalSecondaryIndexProjection" | `GSI(n).Projection` | The projection type of the index, or the projected attribute names |
| "GlobalSecondaryIndexProvisionedThroughput" | `GSI(n).ProvisionedThroughput` | The read and write capacity units of the index |
| "LocalSecondaryIndexName" | `LSI(n).Name` | The name of a local secondary index |
| "LocalSecondaryIndexKey" | `LSI(n).Key` | The key type and the name of each key attribute of the index |
| "LocalSecondaryIndexProjection" | `LSI(n).Projection` | The projection type of the index, or the projected attribute names |
| "AttributeDefinitions" | `AttributeDefinitions` | The name and the data type of each key and index attribute |
| "StreamSpecification" | `StreamSpecification` | "Enabled" with the stream view type, or "Not enabled" |

In the index names, `n` is the number of the index, starting at 0.

### Output

The Task writes one line for each selected detail to the Task output. When _Include field names_ is selected, each line starts with the name from the table above and the field separator.

### Related topics

- [Connection - Amazon](../../connection-amazon)
- [Job - Tasks](../../job-tasks)
