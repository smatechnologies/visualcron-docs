---
sidebar_label: 'Task Amazon EC2 - Unregister Image'
hide_title: 'true'
---

## Task Amazon EC2 - Unregister Image

The Amazon EC2 - Unregister image Task unregisters an Amazon EBS-backed Amazon Machine Image (AMI), using an Amazon Connection. An image that is unregistered can no longer be used to launch new instances. To create an image, use [Create Image](create-image).

![EC2 - Unregister image Task settings, with the Connection and ImageId fields](../../../../../static/img/Client%20User%20Interface/Main%20Menu/Server/Jobs/Job%20Tasks/Tasks/Amazon%20EC2%20Tasks/Unregister%20Image.png)

:::warning

The Task unregisters the image in AWS. VisualCron cannot undo this.

:::

The ***Main settings***, ***Flow***, ***On error***, ***Conditions*** and ***TimeOut*** tabs are the same for every Task; see [Job - Tasks](../../job-tasks).

### EC2 - Unregister image tab

- _Connection_: the Amazon Connection to use; see [Connection - Amazon](../../connection-amazon). Click the button next to the list to manage Connections. The Client asks you to select a Connection before it saves the Task
- _ImageId_: the image to unregister. Click the refresh button to fill the list with the images that the Server finds with the Connection. The list shows the name of each image. The Client asks you to select an image before it saves the Task

### Output

When Amazon accepts the request, the Task writes the result that Amazon returns to the Task output.

### Related topics

- [Overview](overview)
- [Task Amazon EC2 - Create Image](create-image)
- [Connection - Amazon](../../connection-amazon)
- [Job - Tasks](../../job-tasks)
