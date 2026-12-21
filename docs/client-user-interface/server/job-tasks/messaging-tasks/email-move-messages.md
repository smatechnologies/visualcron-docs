---
sidebar_label: 'Task Messaging - Email - Move Messages'
hide_title: 'true'
---

## Task Messaging - Email - Move Messages

The Email - Move messages Task moves or copies the messages in a mail folder that match its conditions and attachment filter to another folder of the same mailbox, using a mail Connection. For each message it moves or copies, it writes one line with the ID and the subject of the message.

The ***Main settings***, ***Flow***, ***On error***, ***Conditions*** and ***TimeOut*** tabs are the same for every Task; see [Job - Tasks](../../job-tasks).

### Email - Move messages: Main settings tab

![Email - Move messages tab, Main settings tab with the Connection, Source folder, Destination folder, Message on Server and Decryption by groups](../../../../../static/img/Client%20User%20Interface/Main%20Menu/Server/Jobs/Job%20Tasks/Tasks/Messaging%20Tasks/email%20-%20move%20messages.png)

- _Connection_: the Connection to the mailbox. The list offers these types: [Connection - POP3](../../connection-pop3), [Connection - IMAP4](../../connection-imap4), [Connection - Exchange EWS](../../connection-exchange-ews), [Connection - Exchange WebDAV](../../connection-exchange-webdav) and [Connection - Microsoft Graph API](../../connection-microsoft-graph-api).
- _Source folder_: the folder to take the messages from
  - _Use default folder_ (default): the default folder of the mailbox, the Inbox
  - _Use specified folder_: type the folder path, or click the folder button to choose it from the server. You can use Variables
  - _Is public folder_: select it when the specified folder is an Exchange public folder. It is applied with Exchange EWS and Microsoft Graph API Connections only
- _Destination folder_: the folder to move or copy the messages to. It is required. Type the folder path, or click the folder button to choose it from the server. You can use Variables
  - _Is public folder_: select it when the destination folder is an Exchange public folder. It is applied with Exchange EWS and Microsoft Graph API Connections only
- _Message on Server_: what happens to each matching message
  - _Move message_ (default): the message is moved to the destination folder and is no longer in the source folder
  - _Copy message_: the message is copied to the destination folder and stays in the source folder
- _Decryption by..._: _Certificate_ is the certificate that decrypts encrypted messages; see [Global - Certificates](../../global-certificates).

### Email - Move messages: Conditions tab

The fields and their limits are the same as on the ***Conditions*** tab of [Task Messaging - Email - Get Headers](email-get-headers): _From address_, _Subject_, _Body_, _Received date_ and _Read option_. A message is moved or copied only when it matches every condition that is set.

### Email - Move messages: Attachment filter tab

The fields are the same as on the ***Attachment filter*** tab of [Task Messaging - Email - Get Headers](email-get-headers). When _File mask_ is not `*`, or a size check is selected, a message is moved or copied only when at least one of its attachments matches; messages without attachments are left in place.

### Output tab

The Task window adds an ***Output*** tab for this Task type. For each message that is moved or copied, the Task writes one line with two fields: the ID of the message and its subject.

- _Output to standard output_ (default) or _Output to file_: where the lines are written
- _Include field names_: the first line holds the field names, "ID" and "Subject". It is written only when at least one message is moved or copied
- _Field separator_, _Text qualifier_ and _Line break_: how fields and lines are separated. By default, the fields are separated by a tab, there is no text qualifier, and each line ends with a carriage return and line feed
- _File path_, _Append to file_ (selected by default), _Include BOM (if UTF8)_ (selected by default) and a Credential: used with _Output to file_. The file uses _Encoding_ from the Task window's ***Main settings*** tab

### Related topics

- [Task Messaging - Email - Get Headers](email-get-headers)
- [Task Messaging - Email - Get Messages](email-get-messages)
- [Task Messaging - Email - Delete Messages](email-delete-messages)
