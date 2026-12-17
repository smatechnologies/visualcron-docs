---
sidebar_label: 'Task Amazon SimpleDB - Get Attributes'
hide_title: 'true'
---

## Task Amazon SimpleDB - Get Attributes

The Amazon SimpleDB - Get attributes Task reads the attributes of one item in an Amazon SimpleDB domain, using an Amazon Connection.

![SimpleDB - Get attributes Task settings, with the Connection, Domain name, Item name, Attribute name, and Consistent read fields](../../../../../static/img/Client%20User%20Interface/Main%20Menu/Server/Jobs/Job%20Tasks/Tasks/Amazon%20SimpleDB%20Tasks/Get%20attributes.png)

The ***Main settings***, ***Flow***, ***On error***, ***Conditions***, and ***TimeOut*** tabs are the same for every Task; see [Job - Tasks](../../job-tasks).

### SimpleDB - Get attributes tab

#### Connection

- _Connection_: the Amazon Connection to use; see [Connection - Amazon](../../connection-amazon). Click the button next to the list to manage Connections. The Client asks you to select a Connection before it saves the Task

The Task signs in with the _Access Key ID_ and _Secret Access Key_ of the Connection and connects to its _Region_. The other settings of the Connection do not apply to this Task.

:::note

Amazon SimpleDB is available only in some AWS regions. Set the _Region_ of the Connection to a region that offers SimpleDB, for example "us-east-1".

:::

#### Parameters

- _Domain name_: the domain that holds the item. Click the refresh button to fill the list with the domains of the account. The Client asks for a domain name before it saves the Task

#### Index comparison

- _Item name_: the name of the item to read. The Client asks for an item name before it saves the Task
- _Attribute name_: the attributes to return. Separate several names with commas. When the field is empty, the Task returns every attribute of the item
- _Consistent read_: when selected, the Task asks SimpleDB for a consistent read, which returns the result of every earlier write. Cleared by default

The domain name, the item name, and the attribute name accept Variables.

### Output tab

- _Include field names_: writes the name before each value, followed by the field separator. Cleared by default
- _Field separator_: the character between a name and its value. Default: "Tab"
- _Line break_: the character written after each value. Default: "CrLf"
- _Text qualifier_: a character written before and after each value: none, a double quote, or a single quote. Default: none
- _Indent XML_: when selected, the Client sets _Line break_ to "NoLineBreak" and _Field separator_ to "None", and makes both fields unavailable

### Output

The Task writes one line for each attribute value to the Task output. When _Include field names_ is selected, each line starts with the attribute name and the field separator.

When SimpleDB returns no attributes, the Task output is "OK".

### Related topics

- [Connection - Amazon](../../connection-amazon)
- [Job - Tasks](../../job-tasks)
