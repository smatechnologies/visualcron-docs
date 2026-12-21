---
sidebar_label: 'Event Trigger - Web Service'
hide_title: 'true'
---

## Event Trigger - Web Service

The Web service Trigger calls a method of a SOAP web service or a WCF service at an interval and fires when the value that the method returns meets the condition on the ***Response*** sub tab. Use it to start a Job when a service reports a certain state, for example when a status method returns "Ready". The service is called in the same way as by the [Web Service/WCF Execute Task](job-tasks/net-tasks/web-service-wcf-execute).

**How the Trigger works**

* The Trigger calls the method when it starts and then once every *Polling interval*, which is set on the Trigger's ***Main settings*** tab (default 120 seconds); see [Event Triggers](event-triggers)
* The Trigger fires at every check in which the response meets the condition, not only when the response changes. With the default condition "Don't check", it fires at every check. To limit how often the Job runs, use the settings on the Trigger's ***Expires*** tab; see [Event Triggers](event-triggers)
* When the method returns an array, each item is compared with the condition by itself, and the Trigger fires once for each item that meets it. A fire that does not start the Job is lost; see [Triggers that fire once per item](event-triggers#triggers-that-fire-once-per-item)
* During a time exception of the Job, the service is not called
* The response that fired the Trigger is available as a result Variable; see [Result Variables](#result-variables)

The settings are on the ***Web service*** tab, which has three sub tabs: ***Service***, ***Security*** and ***Response***.

### Web service: Service sub tab

![Add/Edit event window, Web service tab, Service sub tab with the URL, SOAP Header, Discovery mode, Select class and method, and Parameters groups](../../../static/img/Client%20User%20Interface/Main%20Menu/Server/Jobs/Job%20Triggers/Event%20Triggers/Event%20Trigger%20-%20Web%20Service.png)

On this sub tab you select the service and the method to call. The fields are the same as on the ***Service*** tab of the Web Service/WCF Execute Task: _URL_, _Proxy.._, _Timeout in seconds_ (default "3600"), _Custom endpoint_, _SOAP Header (XML) - optional_, _Discovery mode_, _Binding_, _Class_, _Method_, _Show only Public types_, _Show only Public methods_, _Expect 100 Continue_, _Return type_, _Nesting level_ (default "3") and _Parameters (double click to edit)_. For what each field does, see [Task Net - Web Service/WCF Execute](job-tasks/net-tasks/web-service-wcf-execute#service-tab).

To select the method, complete the following steps:

1. In _URL_, enter the address of the service.
2. Select the _Discovery mode_, "Web service" or "WCF".
3. Click the refresh button next to _Proxy.._ to load the classes and methods of the service.
4. Select the class in _Class_.
5. Select the method in _Method_.
6. In _Parameters (double click to edit)_, double-click each parameter and set its value.

The Trigger can be saved only when a method is selected.

### Web service: Security sub tab

![Add/Edit event window, Web service tab, Security sub tab with the Security list, the Certificate and Credential lists, and the Supported security protocols group](../../../static/img/Client%20User%20Interface/Main%20Menu/Server/Jobs/Job%20Triggers/Event%20Triggers/Event%20Trigger%20-%20Web%20Service%20Security.png)

The fields are the same as on the ***Security*** tab of the Web Service/WCF Execute Task; see [Task Net - Web Service/WCF Execute](job-tasks/net-tasks/web-service-wcf-execute#security-tab).

* _Security_: the authentication method: "None" (default), "Basic", "Digest", "Windows", "Certificate" or "Transport"
* _Certificate_: the client certificate to present, from [Global - Certificates](global-certificates); required when a certificate is used to sign in
* _Credential_: the [Credential](global-credentials) to sign in with; required when a user name and password are used to sign in
* _Supported security protocols_: the protocols the Trigger can use with an "https://" URL: _SSL 3_, _TLS 1.0_, _TLS 1.1_, _TLS 1.2_ and _TLS 1.3_. All are selected by default

### Web service: Response sub tab

![Add/Edit event window, Web service tab, Response sub tab with the ToString and XML representation options and the Filter response group](../../../static/img/Client%20User%20Interface/Main%20Menu/Server/Jobs/Job%20Triggers/Event%20Triggers/Event%20Trigger%20-%20Web%20Service%20Response.png)

On this sub tab you choose how the returned value is turned into text, and the condition that the text must meet.

* _ToString representation of response_ (default): the text of the returned value
* _XML representation of response_: the returned value as XML

The condition is checked against this text, and the text is stored in the `Response` result Variable.

**Filter response**

* _Response_: the comparison: "Don't check" (default), "Equal (=)", "Not equal (!=)", "Contains (=%)" or "Not contains (!=%)"
* The field next to the list: the value to compare the response with. It is available when a comparison is selected. You can use Variables

The comparison ignores case. With "Don't check", or when the value is empty, every response meets the condition. A method that returns no value does not fire the Trigger.

### Result Variables

In the *Variables* window, the Variables are under the Job's Trigger, *WebService*. Click *Variables* at the bottom of the window to open it. See [Variables](global-variables). In a run that this Trigger started, write the result Variable in the *Last trigger* form: `{TRIGGER(Active|LastTrigger|WebService.Result.Response)}`.

When the Trigger fires, it sets this result Variable:

* **Response** (`WebService.Result.Response`): the response that met the condition, as text or as XML, depending on the choice on the ***Response*** sub tab. For an array, it is the item that fired the Trigger

These Variables return settings of the Trigger:

* **URL** (`WebService.URL`): the address of the service
* **Class name** (`WebService.ClassName`): the selected class
* **Method name** (`WebService.MethodName`): the selected method

### Related topics

* [Event Triggers](event-triggers)
* [Task Net - Web Service/WCF Execute](job-tasks/net-tasks/web-service-wcf-execute)
* [Global - Credentials](global-credentials)
* [Global - Certificates](global-certificates)
