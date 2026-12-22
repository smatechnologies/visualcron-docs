---
sidebar_label: 'Connection - Slack'
hide_title: 'true'
---

## Connection - Slack

The Slack Connection stores the sign-in and security settings that the [Slack - Send message](job-tasks/messaging-tasks/slack-send-message) Task and the [Slack Trigger](event-trigger-slack) use to connect to a Slack workspace.
 
### Common settings

![Slack Connection, Common settings tab with the Protocol and Information groups](../../../static/img/Client%20User%20Interface/Main%20Menu/Server/Global%20Objects/Global%20-%20Connections/Slack/Slack.png)

The ***Common settings*** and ***Proxy*** tabs are the same for every Connection type that has them; see [Common settings](global-connections#common-settings) and [Proxy](global-connections#proxy). The Slack Connection has no _Test_ button.

### Main settings

These fields are on ***Connection settings*** -> ***Main settings***.

The ***Connection settings*** tab holds two tabs: ***Main settings*** and ***Proxy***.

![Slack Connection, Main settings tab with the Credentials group](../../../static/img/Client%20User%20Interface/Main%20Menu/Server/Global%20Objects/Global%20-%20Connections/Slack/Settings.png)

_Client ID_

The Client ID of your Slack app. Required.

_Client Secret_

The Client Secret of your Slack app.

_Redirect Url_

The HTTPS address that receives the reply from Slack after sign-in, on the computer that runs the Client. The default is "https://localhost:9999". It must start with "https://" and must match a redirect URL of the Slack app.

_Auto-accept server certificates_

Selected by default. The Slack sign-in, the Slack Task and the Slack Trigger do not use this setting.

_Certificate_

Required. The certificate that _Authenticate_ uses for its HTTPS listener at _Redirect Url_. Select a certificate with a private key from [Certificates](global-certificates). Slack accepts only HTTPS redirect URLs, so a certificate is needed even for "localhost".

_Setup application_

Opens the Slack app management page in the web browser, where you create and manage Slack apps.

_Authenticate_

Opens the Slack authorization page in the web browser. After you allow access, the Slack token is saved in the Connection. The Slack Task and the Slack Trigger use this token.

### Proxy

The Slack Task, the Slack Trigger, and the user and channel lists in their editors use the settings on this tab when _Proxy type_ is "HTTP Proxy". With "No proxy", "SOCKS4" or "SOCKS5" they connect to Slack directly. _Authenticate_ does not use this tab and always connects directly. For the fields, see [Proxy](global-connections#proxy).

When _Use credentials_ is selected, the _Domain_, _Username_ and _Password_ are sent to the proxy.

A Slack Trigger reads the proxy when it starts. After you change the proxy, deactivate and activate the Trigger.

A saved HTTP proxy that cannot be used does not fall back to a direct connection. The Slack Task, the Slack Trigger and the lists fail with an error that names the Connection, and the Slack Trigger is deactivated. A leading `http://` or `https://` on the _Address_ is removed. The proxy cannot be used when:

- the _Address_ is empty
- the _Port_ is not a number from 1 to 65535
- the proxy settings cannot be set up; the server log has the error

For the error text, see "Error naming an HTTP proxy on the connection" under Troubleshooting.

### Set up the Slack app

To connect VisualCron to Slack, complete the following steps:

1. On ***Main settings***, click _Setup application_. The Slack app management page opens.
2. Create a Slack app in the workspace that VisualCron works with.
3. Add the _Redirect Url_ value of the Connection, for example "https://localhost:9999", to the redirect URLs of the app.
4. Add these Bot Token Scopes to the app: "commands", "chat:write", "channels:read", "files:write", "users:read" and "groups:read".
5. Copy the Client ID of the app into _Client ID_.
6. Copy the Client Secret of the app into _Client Secret_.
7. In _Certificate_, select a certificate with a private key.
8. Click _Authenticate_.
9. In the web browser, allow the app access to the workspace.
10. Click _OK_.

The Connection is ready for the Slack Task and the Slack Trigger. The screenshots below show these steps on the Slack site.
 
### Setting up Slack -> Create workspace

![](../../../static/img/10workplace.png)

### Setting up Slack -> Sign in

![](../../../static/img/slack_signin.png)

### Setting up Slack -> Create Slack app

![](../../../static/img/slack_createapp.png)

### Setting up Slack -> Edit permissions

![](../../../static/img/slack_clickpermissions.png)

### Setting up Slack -> Set Redirect URLs

The Redirect URL configured in the Slack app must use HTTPS (for example `https://localhost:9999`) and must match the Redirect Url set on the VisualCron connection.

![](../../../static/img/slack_setredirecturi.png)

### Setting up Slack -> Set Basic information

![](../../../static/img/slack_basicinformation.png)

### Setting up Slack -> Authorize permissions for VisualCron

![](../../../static/img/slack_visualcronpermissions.png)

### Troubleshooting

#### "Missing scope" error

_Authenticate_ requests these Bot Token Scopes: "commands", "chat:write", "channels:read", "files:write", "users:read" and "groups:read". Add all six to the Slack app, then click _Authenticate_ again.

The Connection keeps the scopes that the Slack app granted at the last _Authenticate_. Adding a scope to the Slack app has no effect until you click _Authenticate_ again. Without "files:write", "users:read" or "groups:read", file uploads, the user list or private channel lookups fail.

#### Error naming an HTTP proxy on the connection

When the Connection has an HTTP proxy that cannot be used, the Slack Task fails and the Slack Trigger is deactivated. The Task reports the error, and the Trigger writes it to the log after "Trigger error:". When you click the refresh button next to a user or channel list in the Task or Trigger editor, a message box titled _Error retrieving data_ shows the error after "Error retrieving data:". The message has one of these forms:

- `The HTTP proxy on connection '<name>' has no host.`
- `The HTTP proxy on connection '<name>' has the port '<port>', which is not a number from 1 to 65535.`
- `The HTTP proxy on connection '<name>' could not be set up. See the server log for the error.`

`<name>` is the name of the Slack Connection and `<port>` is the port saved on it. To fix it:

1. Open **Manage Connections** and edit the Slack Connection.
2. Go to the ***Connection settings*** tab, then the ***Proxy*** tab.
3. Enter the proxy _Address_ and a _Port_ from 1 to 65535, or set _Proxy type_ to "No proxy" to connect directly.
4. Click OK to save. Then run the Task again, or activate the Trigger.
