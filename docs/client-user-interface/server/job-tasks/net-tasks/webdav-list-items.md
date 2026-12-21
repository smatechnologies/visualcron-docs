---
sidebar_label: 'Task Net - WebDAV - List Items'
hide_title: 'true'
---

## Task Net - WebDAV - List Items

The WebDAV - List items Task lists the files, the folders or both in a folder on a WebDAV server, selected with a remote file filter. The output has the full URL of each matching item, one item on each line. To list folders only, you can also use the [WebDAV - List folders Task](webdav-list-folders).

![Remote file filter of the WebDAV - List items Task, Location subtab with the Connection group and the Source group](../../../../../static/img/Client%20User%20Interface/Main%20Menu/Server/Jobs/Job%20Tasks/Tasks/Net%20Tasks/WebDAV%20-%20List%20Items.png)

:::warning

This Task uses a WebDAV Connection; see [Connection - WebDAV](../../connection-webdav). Any server certificate is accepted, so the Server cannot tell the real server from another server that answers at the same address. _Port_ is the local port, not the port of the server.

A new WebDAV Connection has _Authentication type_ "Basic", which sends the user name and password in a form that anyone who can see the traffic can read, unless the address starts with "https://"; see [Connection - WebDAV](../../connection-webdav).

:::

The ***Main settings***, ***Flow***, ***On error***, ***Conditions*** and ***TimeOut*** tabs are the same for every Task; see [Job - Tasks](../../job-tasks).

### Location subtab

- _Connection_: the WebDAV Connection with the server address, sign-in and proxy settings. It is required
- _Source folder URL_: the folder to list, relative to the address of the Connection. It is required

  Use the folder browse button to select a folder from the server; select a Connection first. You can use Variables.

- _Item mask_: the names to list, `*` by default

  Enter an exact name or a wildcard pattern such as `*` for all items or `*.csv` for CSV files. Separate several masks with `;`. You can use Variables.

- _Filter_: what to list
  - "Files" (default): the matching files
  - "Folders": the matching folders
  - "All": the matching files and folders
- _Case sensitive_: when selected, _Item mask_ is matched with regard to case

  Cleared by default.

- _Include sub folders_: when selected, the items in the subfolders of the source folder are also listed

  Cleared by default.

### Date subtab

Optionally, filter the items by date. Set a _Newer than_ condition, an _Older than_ condition or both. Both the created-date and the modified-date choices compare the item's modified date on the server. Two conditions can be combined with AND or OR.

### Size subtab

Optionally, filter the items by size. Select _Check if file is smaller than x size_, _Check if file is larger than x size_ or both, and enter the size in bytes, kilobytes, megabytes, gigabytes or terabytes. Two conditions can be combined with AND or OR.

### Result subtab

- _Sort_: when selected, sorts the matching items

  Select the column to sort by and the direction, ascending or descending.

- _Limit_: when selected, limits the number of items that are listed

  Enter the number, "10" by default, or a Variable. The limit is applied after the filter and the sort.

### Test subtab

Click _Show filtered files_ to try the filter against the server without saving the Task. The matching items are listed in the window.

### Output

The output has the full URL of each matching item, one item on each line.

### Related topics

- [Task Net - WebDAV - List Folders](webdav-list-folders)
- [Task Net - WebDAV - Download](webdav-download)
- [Connection - WebDAV](../../connection-webdav)
