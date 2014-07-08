You can define an unrestricted number of languages in Location Service. This enables the service to be implemented in any language. However, the service contains a great deal of language-specific information, the entry and maintenance of which increase the maintenance workload. Consequently, you should carefully consider the need for adding languages. Languages can also be added after the service has been deployed.

![](¨https://wiki.helsinki.fi/download/attachments/85502535/languages_1.png?version=1&modificationDate=1332599794685&api=v2)

![](https://wiki.helsinki.fi/download/attachments/85502535/languages_1.png?version=1&modificationDate=1332599794685&api=v2)

_Figure 1. Adding a new language._

It is very easy to add languages: you simply enter the appropriate language code and name. Examples:

```
Code: fi

Name: Finnish

Code: en

Name: English

Code: it

Name: Italian
```

#### Create templates setting

When adding languages, the **Create templates** setting is selected by default. This means that the compulsory page templates (5) for languages are created automatically. The page templates are based on the default template (System template), which serves as a standard for all new templates. This means that the common basic information is added automatically to new templates, saving you from having to add it separately each time you create a template. Compulsory templates can also be added later in the Templates section. If you wish to do this, do not select the **Create templates** setting.

In the link to Location Service (added to the discovery layer), the value of the lang parameter must be one of the language codes defined in the system. If you change the language code, you must also update it in the collection catalogue link.

It is also possible to edit and delete languages. Only languages with no [[template|Templates]], [[subject matter|Subject Matters]], [[location|Locations]] description or other similar information linked to them can be deleted. Before you can delete a language you must first delete any information linked to it.