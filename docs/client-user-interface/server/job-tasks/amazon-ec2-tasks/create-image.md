---
sidebar_label: 'Task Amazon EC2 - Create Image'
hide_title: 'true'
---

## Task Amazon EC2 - Create Image

The Amazon EC2 - Create image Task creates an Amazon EBS-backed Amazon Machine Image (AMI) from an Amazon EBS-backed instance, using an Amazon Connection. Use an image to launch new instances with the same setup; see [Launch Instance](launch-instance).

![EC2 - Create image Task settings, with the Connection, Instance, Name and Description fields and the No reboot check box](../../../../../static/img/Client%20User%20Interface/Main%20Menu/Server/Jobs/Job%20Tasks/Tasks/Amazon%20EC2%20Tasks/Create%20Image.png)

The ***Main settings***, ***Flow***, ***On error***, ***Conditions*** and ***TimeOut*** tabs are the same for every Task; see [Job - Tasks](../../job-tasks).

### EC2 - Create image tab

- _Connection_: the Amazon Connection to use; see [Connection - Amazon](../../connection-amazon). Click the button next to the list to manage Connections. The Client asks you to select a Connection before it saves the Task
- _Instance_: the ID of the instance to create the image from. Click the refresh button to fill the list with the instances that the Server finds with the Connection. The Client asks you to select an instance before it saves the Task. Variables are not resolved in this field
- _Name_: the name of the new image. The Client asks you to set a name before it saves the Task. Variables are not resolved in this field
- _Description_: a description of the new image. Variables are not resolved in this field
- _No reboot_: the Task asks Amazon to create the image without shutting down and rebooting the instance. Unchecked by default. When the instance is not shut down, Amazon cannot guarantee the file system integrity of the image

### Output

When Amazon accepts the request, the Task writes the result that Amazon returns to the Task output.

### Related topics

- [Overview](overview)
- [Task Amazon EC2 - Unregister Image](unregister-image)
- [Task Amazon EC2 - Launch Instance](launch-instance)
- [Connection - Amazon](../../connection-amazon)
- [Job - Tasks](../../job-tasks)
