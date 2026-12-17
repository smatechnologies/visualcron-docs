---
sidebar_label: 'Task Net - WebDAV - List Folders'
hide_title: 'true'
---

## Task Net - WebDAV - List Folders

The WebDAV - List folders Task lists the folders in a folder on a WebDAV server. The output has the full URL of each folder, one folder on each line. To list files, or to select items by name, use the [WebDAV - List items Task](webdav-list-items).

![Remote file filter of the WebDAV - List folders Task, Location subtab with the Connection group and the Source group, where Item mask and the Filter list are unavailable](../../../../../static/img/Client%20User%20Interface/Main%20Menu/Server/Jobs/Job%20Tasks/Tasks/Net%20Tasks/WebDAV%20-%20List%20Folders.png)

:::warning

This Task uses a WebDAV Connection; see [Connection - WebDAV](../../connection-webdav). Any server certificate is accepted, so the Server cannot tell the real server from another server that answers at the same address. _Port_ is the local port, not the port of the server.

A new WebDAV Connection has _Authentication type_ "Basic", which sends the user name and password in a form that anyone who can see the traffic can read, unless the address starts with "https://"; see [Connection - WebDAV](../../connection-webdav).

:::

The ***Main settings***, ***Flow***, ***On error***, ***Conditions*** and ***TimeOut*** tabs are the same for every Task; see [Job - Tasks](../../job-tasks).

The Task uses the same remote file filter as the WebDAV - List items Task, with the settings that do not apply to folders turned off.

### Location subtab

- _Connection_: the WebDAV Connection with the server address, sign-in and proxy settings. It is required
- _Source folder URL_: the folder to list, relative to the address of the Connection. It is required

  Use the folder browse button to select a folder from the server; select a Connection first. You can use Variables.

- _Item mask_: unavailable. The Task always uses `*`, so folders cannot be selected by name
- _Filter_: unavailable. The Task always lists folders only
- _Case sensitive_: has no effect on this Task, because _Item mask_ is always `*`
- _Include sub folders_: when selected, the folders inside the subfolders of the source folder are also listed

  Cleared by default.

### Date and Size subtabs

The date conditions and the size checks are not used by this Task. Date conditions that you set on the ***Date*** subtab are not saved, and the size checks on the ***Size*** subtab are unavailable.

### Result subtab

- _Sort_: when selected, sorts the folders

  Select the column to sort by and the direction, ascending or descending.

- _Limit_: when selected, limits the number of folders that are listed

  Enter the number, "10" by default, or a Variable. The limit is applied after the sort.

### Test subtab

Click _Show filtered files_ to try the settings against the server without saving the Task. The folders are listed in the window.

### Output

The output has the full URL of each folder, one folder on each line.

### Related topics

- [Task Net - WebDAV - List Items](webdav-list-items)
- [Task Net - WebDAV - Create Folder](webdav-create-folder)
- [Connection - WebDAV](../../connection-webdav)
