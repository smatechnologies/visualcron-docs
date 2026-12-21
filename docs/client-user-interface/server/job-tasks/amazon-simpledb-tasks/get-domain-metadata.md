---
sidebar_label: 'Task Amazon SimpleDB - Get Domain Metadata'
hide_title: 'true'
---

## Task Amazon SimpleDB - Get Domain Metadata

The Amazon SimpleDB - Get domain metadata Task reads the details of an Amazon SimpleDB domain, such as the number of items and the size of its attribute names and values, and writes them to the Task output. It uses an Amazon Connection.

![SimpleDB - Get domain metadata Task settings, with the Connection and Domain name fields](../../../../../static/img/Client%20User%20Interface/Main%20Menu/Server/Jobs/Job%20Tasks/Tasks/Amazon%20SimpleDB%20Tasks/Get%20domain%20metadata.png)

The ***Main settings***, ***Flow***, ***On error***, ***Conditions***, and ***TimeOut*** tabs are the same for every Task; see [Job - Tasks](../../job-tasks).

### SimpleDB - Get domain metadata tab

#### Connection

- _Connection_: the Amazon Connection to use; see [Connection - Amazon](../../connection-amazon). Click the button next to the list to manage Connections. The Client asks you to select a Connection before it saves the Task

The Task signs in with the _Access Key ID_ and _Secret Access Key_ of the Connection and connects to its _Region_. The other settings of the Connection do not apply to this Task.

:::note

Amazon SimpleDB is available only in some AWS regions. Set the _Region_ of the Connection to a region that offers SimpleDB, for example "us-east-1".

:::

#### Parameters

- _Domain name_: the domain to read. Click the refresh button to fill the list with the domains of the account. The Client asks for a domain name before it saves the Task. The domain name accepts Variables

### Output tab

- _Include field names_: writes the name before each value, followed by the field separator. Cleared by default
- _Field separator_: the character between a name and its value. Default: "Tab"
- _Line break_: the character written after each value. Default: "CrLf"
- _Text qualifier_: a character written before and after each value: none, a double quote, or a single quote. Default: none
- _Show field infos_: the details that the Task writes. All details are selected by default

| Detail in _Show field infos_ | Name in the output | Value |
|---|---|---|
| "DomainName" | `DomainName` | The name of the domain |
| "Timestamp" | `Timestamp` | The date and time, in UTC, when SimpleDB calculated the metadata |
| "ItemCount" | `ItemCount` | The number of items in the domain |
| "ItemNamesSizeBytes" | `ItemNameSizeBytes` | The total size of all item names, in bytes |
| "AttributeNameCount" | `AttributeNameCount` | The number of unique attribute names in the domain |
| "AttributeValueCount" | `AttributeValueCount` | The number of attribute name and value pairs in the domain |
| "AttributeNamesSizeBytes" | `AttributeNamesSizeBytes` | The total size of all unique attribute names, in bytes |
| "AttributeValuesSizeBytes" | `AttributeValuesSizeBytes` | The total size of all attribute values, in bytes |

### Output

The Task writes one line for each selected detail to the Task output. When _Include field names_ is selected, each line starts with the name from the table above and the field separator.

### Related topics

- [Connection - Amazon](../../connection-amazon)
- [Job - Tasks](../../job-tasks)
