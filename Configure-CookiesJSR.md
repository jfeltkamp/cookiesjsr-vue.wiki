# Add your config

The configuration is passed to the application in Drupal style (but Drupal is not required). The app expects a JSON script tag in the body of each page (alternatively pass configuration in the global window object `window.drupalSettings.cookiesjsr`).

(Inspect the file `/public/index.html` if you are looking for an example.)

````
  <script type="application/json" data-drupal-selector="drupal-settings-json">
  {
    "cookiesjsr": {
        "config": {...},
        "services": {...},
        "translation": {...},
    }
  }
  </script>
</body>
````
**IMPORTANT:** It is no longer supported, to load configuration and translation async due to performance reasons.


### <a name="docs-config"></a> Documentation 

In the config file are two objects expected: ```config```, ```services``` and ```translation```.

#### The config object
In ```config``` you define some options about the
1. ```interface```: Some common option about
   - where to find the translation,
   - how to display the cookie consent widget.
   - ... and more
2. ```cookie```: The users decisions what cookies will be allowed or not, are saved in another 'required' cookie. Here
   you define the properties for this single cookie.
3. ```callback```: Each time the user saves changes of his cookie settings, a callback can be invoked, sending these
   data to the backend.

| Parent      | Children     | Type                                                    |
|-------------|--------------|---------------------------------------------------------|
| config      |              | object                                                  |
|             | cookie       | object \(keys: name, expires, sameSite, secure\)        |
|             | callback     | object \(keys: method, url, headers\)                   |
|             | interface    | object \(keys: openSettingsHash, \.\.\.\)               |
| services    |              | object ([see docs here](#services-object))              |
| translation |              | object, optional ([see docs here](#translation-object)) |

##### Details
| Parent       | Children         | Type: Description                                |
|--------------|------------------|--------------------------------------------------|
| cookie       |                  |                                                  |
|              | name             | string: the cookie name                          |
|              | expires          | integer: (optional) time (ms) cookie is valid.   |
|              | domain           | string: (optional) domain cookie is valid for.   |
|              | path             | string: (optional) path cookie is valid for.     |
|              | secure           | boolean: (optional, default: false)              |
|              | sameSite         | string: (optional, None/Lax/Strict, default: Lax)|
| callback     |                  | ```docs see section "Callback" below```          |
|              | url              | string: (optional) the callback url              |
|              | method           | string: (optional, get/post, default: get)       |
|              | headers          | object: (optional), key-value pairs              |
| interface    |                  |                                                  |
|              | openSettingsHash | string: (optional, default: cookiesjsr) The location.hash value to open the cookie settings dialog. |
|              | showDenyAll      | boolean (optional, default: true) Add "deny all" button to dialog that makes all cookies forbidden. |
|              | translationQuery | string (optional, path/url) the absolute path or url where translation data can be load. ("%lang_id" is placeholder for language ID ISO 639-1 e.g. "en". This option you can use, when you use static translation files. You can also [add the translation to your config-file](#translation-config). |
|              | availableLangs   | array(string(2)): language IDs ISO 639-1 e.g. ["en", "de"] |
|              | defaultLang      | string(2): (optional, default: en) Fallback language, if requested language not available |
|              | groupConsent     | boolean: (optional, default: false) The user can only en-/disable entire groups not individual services. Services are not shown in detail. |
|              | cookieDocs       | boolean: (optional, default: false) Display links to cookie documentation where explicitly is described what 3rd-party services and cookies are used. This is required, if you use groupConsent. Link and link text are provided by translation. |


#### <a name="services-object"></a> The services object

The ```services``` object is a simple homogeneous structure of multiple service groups containing the services that users have to accept or deny. The groups contains three properties: id (string), services (array of objects) and weight (integer).

```json
{
   "services": {
      "group_1": {
         "id": "group_1",
         "services": [{"service_1": ...}, {...}, {...} ],
         "weight": 1,
      },
      "group_2": {...}
   }
}
```
Each contained service in a group has 5 properties:

| Property     | Type         | Description                                      |
|--------------|--------------|--------------------------------------------------|
| key          | string (uid) | The unique Id of the service. e.g. "gtag"        |
| type         | string       | Group the service belongs to.                    |
| name         | string       | Display name shown in the dialog widget          |
| uri          | string       | URL for the ext. documentation of the resource.  |
| needConsent  | string       | If service needs users consent or not (required cookies) |


#### <a name="translation-object"></a> The ```translation``` object

<a name="translation-config"></a>The translation from a CMS or similar is also included in the config. The async loading of config and translation is no longer supported due to increase the page speed.

The following keys are expected in the translation object:

| Key                | example value                 |
|--------------------|-------------------------------|
|langcode            | en                            |
|default_langcode    | en                            |
|bannerText          | We use a selection of our ... |
|privacyPolicy       | Privacy policy                |
|privacyUri          | /data-privacy                 |
|imprint             | Imprint                       |
|imprintUri          | /imprint                      |
|cookieDocs          | Cookie documentation          |
|cookieDocsUri       | /cookies/documentation        |
|denyAll             | Deny all                      |
|settings            | Cookie settings               |
|acceptAll           | Accept all                    |
|allowAll            | Accept all                    |
|cookieSettings      | Cookie settings               |
|close               | Close                         |
|officialWebsite     | View official website         |
|requiredCookies     | Required cookies              |
|readMore            | Read more                     |
|allowed             | allowed                       |
|denied              | denied                        |
|alwaysActive        | Always active                 |
|settingsAllServices | Settings for all services     |
|saveSettings        | Save                          |
|credit              |                               |
|default             | <object>                      |
|  - title           | What are Cookies?             |
|  - details         | Cookies are small ...         |
|tracking            | <object>                      |
|  - title           | Tracking cookies              |
|  - details         | Marketing cookies ...         |
|social              | <object>                      |
|  - title           | Social Plugins                |
|  - details         | Comments managers ...         |
|video               | <object>                      |
|  - title           | Video                         |
|  - details         | Video sharing services ...    |

Add also a title and details description for each group you have defined in your services object.  