# FAQ

### What resources are available through the Microsoft Graph API?
The [MS Graph documentation](https://graph.microsoft.io/en-us/docs) contains a Table of Contents listing all the available resources in both v1 and beta branches

### My access token is invalid
Read over the [guide to app authentication](https://graph.microsoft.io/en-us/docs/authorization/auth_overview) with Graph. Azure has also published [several articles](https://azure.microsoft.com/en-us/documentation/articles/?product=active-directory&term=v2.0+endpoint) on authenticating using several different application types and endpoints.

### My access token is valid, but I receive an error that I do not have sufficient privileges to access a resource
When you authenticate against Graph, you will have to specify which scopes you want. Some of these scopes require admin consent. Consult the [Permission scopes](https://graph.microsoft.io/en-us/docs/authorization/permission_scopes) documentation as well as the prerequisite scope of the resource you are trying to access. For example,

```One of the following scopes is required to execute this API: Calendars.ReadWrite```


### I cannot add query parameters to my request
Make sure that you either use single quotes around your endpoint or escape your "$"
```php 
$graph->createCollectionRequest("GET", "/me/messages?\$filter=from/emailAddress/address eq 'email@dot.com'");
```
or
```php 
$graph->createCollectionRequest("GET", '/me/messages?$select=subject');
```

### I'm having issues with ____. Is this a known issue?
Check the [Known issues](https://graph.microsoft.io/en-us/docs/overview/release_notes) page first if you are getting request errors. If you are still looking for troubleshooting, try asking your question on [StackOverflow](https://stackoverflow.com/questions/tagged/microsoftgraph?sort=newest)