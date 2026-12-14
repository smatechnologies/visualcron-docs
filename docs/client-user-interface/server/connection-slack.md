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

_App-Level Token_

The App-Level Token of your Slack app, which starts with "xapp-". Only the Slack Trigger needs it, because the Trigger receives messages through Slack Socket Mode. The Slack Task works on a Connection without it. A Trigger on a Connection without an App-Level Token turns itself off and writes the reason to the job log. After you save the Connection, the box shows asterisks.

The web client cannot set this token. A token that is already saved stays in place when you edit the Connection in the web client; to enter a new one, use the Client.

### Proxy

The Slack Task, the Slack Trigger and _Authenticate_ do not use the settings on this tab. They connect to Slack directly.

### Set up the Slack app

To connect VisualCron to Slack, complete the following steps:

1. On ***Main settings***, click _Setup application_. The Slack app management page opens.
2. Create a Slack app in the workspace that VisualCron works with.
3. Add the _Redirect Url_ value of the Connection, for example "https://localhost:9999", to the redirect URLs of the app.
4. Add these Bot Token Scopes to the app: "commands", "chat:write", "channels:read", "files:write", "users:read", "groups:read", "channels:history", "groups:history", "im:history", "mpim:history" and "im:write".
5. Only for the Slack Trigger: turn on Socket Mode in the app, and create an App-Level Token with the "connections:write" scope.
6. Only for the Slack Trigger: under Event Subscriptions, subscribe the app to the bot events "message.channels", "message.groups", "message.im" and "message.mpim".
7. Copy the Client ID of the app into _Client ID_.
8. Copy the Client Secret of the app into _Client Secret_.
9. Only for the Slack Trigger: copy the App-Level Token into _App-Level Token_.
10. In _Certificate_, select a certificate with a private key.
11. Click _Authenticate_.
12. In the web browser, allow the app access to the workspace.
13. Click _OK_.

For the Slack Trigger, also invite the app's bot to each channel that the Trigger watches. Slack delivers no messages from a channel that the bot is not in.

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

_Authenticate_ requests these Bot Token Scopes: "commands", "chat:write", "channels:read", "files:write", "users:read", "groups:read", "channels:history", "groups:history", "im:history", "mpim:history" and "im:write". Add all eleven to the Slack app, then click _Authenticate_ again.

The Connection keeps the scopes that the Slack app granted at the last _Authenticate_. Adding a scope to the Slack app has no effect until you click _Authenticate_ again. Without "files:write", "users:read" or "groups:read", file uploads, the user list or private channel lookups fail. Sending a file with _To user_ also needs "im:write".

A Connection that you signed in with before these scopes were added keeps its older grant. The Slack Trigger needs "channels:history", "groups:history", "im:history" and "mpim:history". When one is missing, the Trigger marks the Connection as expired, turns itself off, and writes "Connection is missing scopes Socket Mode needs to receive messages" followed by the four scope names to the job log. Click _Authenticate_ again, then activate the Trigger.

#### "Connection has no app-level token configured" error

A Slack Trigger turns itself off and writes "Connection has no app-level token configured. Slack Socket Mode requires an app-level token (xapp-...) in addition to the bot token." to the job log. Create an App-Level Token with the "connections:write" scope in the Slack app, enter it in _App-Level Token_ on the Connection, then activate the Trigger. Connections saved before the Trigger moved to Socket Mode have no App-Level Token, so each existing Slack Trigger stays off until you enter one.
