### Table of contents

* [Prior to Deployment](Deployment#prior-to-deployment)
* [General](Deployment#general)
* [Default template](Deployment#default-template)
* [Languages](Deployment#languages)
* [Subject Matters](Deployment#subject-matters)
* [Images and maps](Deployment#images-and-maps)
* [Locations](Deployment#locations)
* [Templates](Deployment#templates)
* [Library's search interface](Deployment#librarys-search-interface)
* [Umlauts and special characters](Deployment#umlauts-and-special-characters)
* [Reserved characters](Deployment#reserved-characters)

This document is about deploying the Location Service, and it's targeted for organizations that are both running their own instance and using a hosted service.

### Prior to Deployment

Prior to deployment a new owner and at least one user related to the owner must be added to the Location Service. Only users of type ADMIN are allowed to create, edit and delete owners and users. If you're using a hosted service, the service host must complete this step before proceeding to the next steps.
 
### General

Deployment of Location Service consists of two stages: entering the required information in the service and adding the link to the service in the library's search interface. Information is entered through the web browser-based maintenance interface or through admin module's REST API. The use of maintenance interface does not call for any special technical skills. Except for a few cases, information can be entered in any order, but the order described below is the most convenient.

Deployment concludes with the addition of the Location Service link in the library system’s collection catalogue. This is best done after all the required information has been entered.

### Default template

The best way to begin entering information is to [[create a default template|Templates#11-system-template]] (System template), since it allows for language-specific [[obligatory templates|Templates#1-compulsory-templates]] to be easily created when adding [[languages|Languages]]. Add the basic HTML page structure to the default template so that users need not write it every time they create a new template.

### Languages

[[Languages]] are best added at the very beginning, since many other phases involve language-specific information. [[Languages ]]may be added at a later stage, but this means that information related to the languages must be entered separately for [[subject matters|Subject Matters]], [[locations|Locations]] and [[templates|Templates]]. No restrictions apply to the number of languages used.

It is very easy to add languages: you simply enter the appropriate language code and name. Select the [[Create templates|Languages#create-templates-setting]] option if the obligatory language-specific templates are to be automatically created when adding a language. Examples:

```
Code: fi
Name: Finnish

Code: en
Name: English

Code: it
Name: Italian
```

**The value of the lang parameter passed in the link to Location Service, which is added in the search interface, must be one of the language codes defined in the system.** If you change the language code you must also update it in the search interface link.

It is also possible to edit and delete languages. To delete a language, ensure that no template, subject matter, location description or other similar information has been linked to it in the system.

### Subject Matters

[[Subject matters|Subject Matters]] are used as a means to describe [[collections|Locations#3-collections]] and [[shelves|Locations#4-shelves]], and can be defined in any [[language|Languages]] entered into the system. A [[subject matter|Subject Matters]]  entry includes at least one descriptive word and the language of the subject matter. Subject matters are linked to [[locations|Locations]] when adding or modifying a location. Subject matters included in the service can be freely edited later, and the changes will be automatically displayed for all the locations to which the subject matter has been linked. A subject matter can be deleted if it is not linked to a location.
	
Functionalities related to subject matters can be found through the Subject Matters page in the maintenance application.

###  Images and maps
	
The difference between [[maps|Images-and-Maps#2-maps]] and [[images|Images-and-Maps#1-images]] is that [[maps|Images-and-Maps#2-maps]] are language-specific while [[images|Images-and-Maps#1-images]] are not. When adding maps to the service, a separate map version must be added for each language.

Images and maps are primarily displayed in connection with location information and can be added to all [[locations|Locations]] in the service. However, they must first be added to the service before they can be linked to the locations. Images and maps added to the service can also be handled using normal HTML conventions, that is, by adding to the template an ```<img>``` tag that points to the image or map. Images and maps can be added as links or by uploading the files to the server. The maintenance application verifies that the added links work and displays a notification of any invalid links. Supported file formats include JPG, PNG, GIF and BMP. All image files linked to a particular map must be in the same format.

Maps are language-specific while images are not. When uploading maps to the server, a separate map version must be added for each language. In addition, all files linked to a particular map must be in the same format. Separate maps are required for each language even if the maps do not include language-specific information. If maps are added as links, different language versions cannot be defined. Such maps are instead displayed in the same way for all languages.

Deleting images and maps uploaded to the server removes the files permanently. Only files that are not used for any location can be deleted from the server.

Use the [[Images and Maps]] page in the maintenance application to handle images and maps.

###  Locations

As long as [[languages|Languages]], [[subject matters|Subject Matters]], [[images and maps|Images and Maps]] have been entered into the system before [[locations|Locations]], all the required information can be linked to them at the time of entry. This means that location information does not need to be separately edited after the addition of [[subject matters|Subject Matters].

Location entry starts with information about the [[library|Locations#2-libraries]], followed by the [[collection|Locations#3-collections]] and [[shelf|Locations#4-shelves]]. The details vary slightly depending on the level of information, but some of the basic information is always the same.
	
Use the Locations page in the maintenance application to handle location information.

### Templates

The service needs at least [[five templates|Templates#1-compulsory-templates]] for each of the added languages to display all the location information. [[Compulsory templates|Templates#1-compulsory-templates]] ensure that the service can display the pages under every circumstance. In addition to the compulsory templates, the service may also contain [[other templates|Templates#2-creating-templates]] that are used to override the specifications in the compulsory ones. Templates make it possible to use [[CSS style sheets|Templates#4-style-sheets]], and JavaScript or jQuery [[scripts|Templates#5-scripts]] can be used to create dynamic functions.
	
Use the Templates page to handle page templates.

### Library's search interface

After entering the required location information, you must add a link to the service in the library's search interface. The required service parameters are passed as link parameters and include the call number, user interface language, the organization's owner code, as well as the volume’s status (indicating if the volume is available). A separate [[collection code|Locations#32-collection-code-setting]] may also be used to differentiate between volumes that have the same call number but belong to different collections. [[Collection codes|Locations#32-collection-code-setting]] are not compulsory and are best reserved for cases in which the volume’s collection cannot be identified by the call number alone. If a headword, used to alphabetically shelve the volume, is passed along with the other location information, Location Service is able to separate the headword from the other information and display it to the user separately. The **callno** parameter indicates the volume’s location, the **status** parameter whether the volume is available, and the **lang** parameter the user interface language. Use the **collection** parameter to add the [[collection code|Locations#32-collection-code-setting]]. The following is an example of a link to Location Service.

```
http://localhost:8080/endpoint/LocationHandler?callno=L Col 001 Smith&status=0&lang=en&owner=TEST
```

The service identifies the following information:

* callno
  * L = library's location code
  * Col = collection's location code
  * 001 = shelf code
  * Smith = main word
* status
  * 0 = the volume is available
  * 1 = the volume is on loan
* lang
  * en = the language of the user interface is English
* owner
  * TEST = the owner code of the organization that owns the book

The link added to the search interface must be constructed dynamically when the page containing the link is downloaded, since the information passed as parameters depends on the volume and the user interface language. Links must be constructed and added to the UI in the discovery layer. The procedure may differ greatly depending on the system in use.

The link to Location Service can also be used to pass the parameters displayed in table below, some of which are compulsory.

Parameter  | Description | Required
-----------|-------------|---------
collection | Collection code.  | no
callno     | Complete information on the location sought. | yes
lang       | Language code for the user interface language.  | yes
status     | Status of the volume sought. 0 = The volume is available. 1 = The volume is on loan. The parameter can be left out, in which case it is assumed to have a default value of 0 (available). | no
owner      | The ISIL identifier of the library that owns the book. | yes
output     | Format of the output. html = HTML (default), xml = XML, json = JSON. | no

### Umlauts and special characters

Location Service uses UTF-8 encoding, meaning that the parameters in links to the service must also be UTF-8 encoded. Other encoding will result in problems when using umlauts and other special characters.	

One way to ensure that special characters are displayed correctly is to use URL encoding. Table below lists the URL encoding of special characters when using UTF-8.

Character | URL encoded
----------|-------------
Ä	  | %C3%84
ä         | %C3%A4
Ö         | %C3%96
ö         | %C3%B6
Å         | %C3%85
å         | %C3%A5
	
For example, the Finnish word Työ (“Work”) would take the form “Ty%C3%B6” in the link to Location Service.
	
A full list of character encoding is available at: [http://www.utf8-chartable.de/](http://www.utf8-chartable.de/).

### Reserved characters

Some characters have special significance and uses in the URL address syntax. They are called reserved characters and must be URL encoded when used in a meaning other than that defined for the address syntax. The table below lists the reserved characters.

Character | URL encoded
----------|-------------
$	  | %24
%	  | %25
&	  | %26
+	  | %2B
;	  | %2C
/	  | %2F
:	  | %3A
;	  | %3B
=	  | %3D
?	  | %3F
@	  | %40

If the characters listed in the table above are used in location information, they must be URL encoded in the link to Location Service.
	
For example, shelf “L Col 33+65” must be presented as “L Col 33%2B65” in the Location Service link.