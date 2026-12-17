---
sidebar_label: 'Task Amazon SimpleDB - Select'
hide_title: 'true'
---

## Task Amazon SimpleDB - Select

The Amazon SimpleDB - Select Task runs a select expression against Amazon SimpleDB and writes the items that match to the Task output. It uses an Amazon Connection.

![SimpleDB - Select Task settings, with the Connection, Select expression, and Consistent read fields](../../../../../static/img/Client%20User%20Interface/Main%20Menu/Server/Jobs/Job%20Tasks/Tasks/Amazon%20SimpleDB%20Tasks/Select.png)

The ***Main settings***, ***Flow***, ***On error***, ***Conditions***, and ***TimeOut*** tabs are the same for every Task; see [Job - Tasks](../../job-tasks).

### SimpleDB - Select tab

#### Connection

- _Connection_: the Amazon Connection to use; see [Connection - Amazon](../../connection-amazon). Click the button next to the list to manage Connections. The Client asks you to select a Connection before it saves the Task

The Task signs in with the _Access Key ID_ and _Secret Access Key_ of the Connection and connects to its _Region_. The other settings of the Connection do not apply to this Task.

:::note

Amazon SimpleDB is available only in some AWS regions. Set the _Region_ of the Connection to a region that offers SimpleDB, for example "us-east-1".

:::

#### Index comparison

- _Select expression_: the SimpleDB select expression to run. The expression names the domain to read. The Client asks for a select expression before it saves the Task. The expression accepts Variables
- _Consistent read_: when selected, the Task asks SimpleDB for a consistent read, which returns the result of every earlier write. Cleared by default

### Output tab

- _Include field names_: writes the name before each value, followed by the field separator. Cleared by default
- _Field separator_: the character between a name and its value. Default: "Tab"
- _Line break_: the character written after each value. Default: "CrLf"
- _Text qualifier_: a character written before and after each value: none, a double quote, or a single quote. Default: none
- _Indent XML_: when selected, the Client sets _Line break_ to "NoLineBreak" and _Field separator_ to "None", and makes both fields unavailable

### Output

For each item that matches, the Task writes these lines to the Task output:

- The name of the item. When _Include field names_ is selected, the line starts with "Item.Name" and the field separator
- A line with "Attributes:" when _Include field names_ is selected, or an empty line when it is cleared
- One line for each attribute value of the item. When _Include field names_ is selected, each line starts with the attribute name and the field separator
- An empty line

When no item matches, the Task output is "OK".

### Related topics

- [Connection - Amazon](../../connection-amazon)
- [Job - Tasks](../../job-tasks)
