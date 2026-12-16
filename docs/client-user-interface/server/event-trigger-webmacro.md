---
sidebar_label: 'Event Trigger - Webmacro'
hide_title: 'true'
---

## Event Trigger - Webmacro

The Webmacro Trigger plays a web macro in a browser on the VisualCron Server and fires when an attribute of an HTML element that the macro watches changes, for example when the text or the status shown on a web page changes. The macro is recorded and played back in the same way as in the [Web Macro Task](job-tasks/net-tasks/web-macro), with one more action: the _Element attribute changed trigger_ action, which names the element and the attribute to watch.

**How the Trigger works**

* When the Trigger starts, the Server plays the macro in the background. No one has to be logged on
* The Trigger fires each time the macro reports that the watched attribute has changed. The old and the new value are available as result Variables; see [Result Variables](#result-variables)
* A change that happens during a time exception of the Job does not start the Job
* This Trigger does not use *Run delay* and does not support *Expire after being triggered*; see [Event Triggers](event-triggers)

The settings are on the ***Webmacro*** tab, which has five sub tabs: ***Main settings***, ***Steps***, ***Proxy***, ***Certificates*** and ***Plugins***. The _Record_ and _Test run_ buttons are shown under every sub tab.

### Webmacro: Main settings sub tab

![Add/Edit event window, Webmacro tab, Main settings sub tab with the Browser options group, the Google API group and the Test run and Record buttons](../../../static/img/Client%20User%20Interface/Main%20Menu/Server/Jobs/Job%20Triggers/Event%20Triggers/Event%20Trigger%20-%20Web%20Macro.png)

The _Browser options_ and _Google API_ groups hold the same settings as the Web macro ***Main settings*** tab of the Web Macro Task: _Load images_, _Block popups_, _Lite mode_, _Disable WebSecurity_, _Override User-Agent_, _Store cookies_, _Pass cookies between Tasks in Job session_, _Constantly update previews_, _Extended variables_, _Override referer_, _Accept-Language_, _GoogleClientID_, _GoogleAPIKey_ and _GoogleClientSecret_. For what each setting does, and for the warnings about _Disable WebSecurity_ and _Store cookies_, see [Task Net - Web Macro](job-tasks/net-tasks/web-macro#web-macro-main-settings-tab).

### Webmacro: Steps sub tab

![Add/Edit event window, Webmacro tab, Steps sub tab with the Toolbox on the left and a Sequence that holds a Launch new instance step in the workflow designer](../../../static/img/Client%20User%20Interface/Main%20Menu/Server/Jobs/Job%20Triggers/Event%20Triggers/Event%20Trigger%20-%20Web%20Macro%20Steps.png)

The ***Steps*** sub tab shows the steps of the macro in a workflow designer, like the ***Actions*** tab of the Web Macro Task. A new Trigger starts with a _Sequence_ that holds a _Launch new instance_ step.

Click _Record_ to open the _Web recorder_ window and record the steps of the macro; see [Web recorder window](job-tasks/net-tasks/web-macro#web-recorder-window). The element to watch is set in the _Action - Element attribute changed trigger_ window, which has these settings:

* _Element path_: the path of the element to watch; see [Element path](job-tasks/net-tasks/element-path)
* _Attribute type_: the attribute of the element to watch
* _Refresh the page before checking_

If the workflow has errors, an errors panel opens on the sub tab, and the Trigger cannot be saved until the errors are fixed.

To set the wait before and after every step at once, click _Set wait for all steps_. The button shows only on the ***Steps*** sub tab.

Click _Test run_ to play the macro in the Client. When the watched attribute changes during a test run, the message "The trigger was fired" is shown, and no Job is started. A test run plays the macro on the computer running the Client; when the Trigger is active, the Server plays it.

### Webmacro: Proxy sub tab

![Add/Edit event window, Webmacro tab, Proxy sub tab with Proxy type, Address, Port, Test url, Authentication, Use credentials, Domain, Username and Password, and the Test button](../../../static/img/Client%20User%20Interface/Main%20Menu/Server/Jobs/Job%20Triggers/Event%20Triggers/Event%20Trigger%20-%20Web%20Macro%20Proxy.png)

The ***Proxy*** sub tab sets the proxy that the browser uses. The fields are the same as on the ***Proxy*** tab of the Web Macro Task; see [Task Net - Web Macro](job-tasks/net-tasks/web-macro#web-macro-proxy-tab). The proxy fields are checked when you save the Trigger.

### Webmacro: Certificates sub tab

![Add/Edit event window, Webmacro tab, Certificates sub tab with the Certificates list, the Manage Certificates button and the Auto-accept all server certificates option](../../../static/img/Client%20User%20Interface/Main%20Menu/Server/Jobs/Job%20Triggers/Event%20Triggers/Event%20Trigger%20-%20Web%20Macro%20Certificates.png)

The browser can present a client certificate when a server asks for one. In the _Certificates_ list, select the certificate to present; one certificate can be used at a time. To open the global list, click _Manage Certificates_; see [Global - Certificates](global-certificates). For _Auto-accept all server certificates_, see the ***Certificates*** tab of [Task Net - Web Macro](job-tasks/net-tasks/web-macro#web-macro-certificates-tab).

### Webmacro: Plugins sub tab

![Add/Edit event window, Webmacro tab, Plugins sub tab with Allow plugins and the Plugin settings group](../../../static/img/Client%20User%20Interface/Main%20Menu/Server/Jobs/Job%20Triggers/Event%20Triggers/Event%20Trigger%20-%20Web%20Macro%20Plugins.png)

The settings are the same as on the ***Plugins*** tab of the Web Macro Task: _Allow plugins_, _Disable built in plugins_ and _Additional plugin folders (separate by semicolon)_; see [Task Net - Web Macro](job-tasks/net-tasks/web-macro#web-macro-plugins-tab).

### Result Variables

In the *Variables* window, the result Variables are under the Job's Trigger, *Webmacro trigger*, *Result*. Click *Variables* at the bottom of the window to open it. See [Variables](global-variables). In a run that this Trigger started, write them in the *Last trigger* form, for example `{TRIGGER(Active|LastTrigger|WebmacroTrigger.Result.NewValue)}`.

When the Trigger fires, it sets these result Variables:

* **Element path** (`WebmacroTrigger.Result.ElementPath`): the path of the element whose attribute changed
* **Tag name** (`WebmacroTrigger.Result.TagName`): the HTML tag of the element
* **Attribute name** (`WebmacroTrigger.Result.AttributeName`): the attribute that changed
* **Old value** (`WebmacroTrigger.Result.OldValue`): the value of the attribute before the change
* **New value** (`WebmacroTrigger.Result.NewValue`): the value of the attribute after the change

### Related topics

* [Event Triggers](event-triggers)
* [Task Net - Web Macro](job-tasks/net-tasks/web-macro)
* [Global - Certificates](global-certificates)
