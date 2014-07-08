### Table of contents

* 1. [Compulsory templates](Templates#1-compulsory-templates) 
  * 1.1 [System template](Templates#11-system-template)
* 2. [Creating templates](Templates#2-creating-templates)
  * 2.1 [Include collection code setting](Templates#21-include-collection-code-setting)
  * 2.2 [Renaming](Templates#22-renaming)
  * 2.3 [Including a template in another template](Templates#23-including-a-template-in-another-template)
* 3. [Tags](Templates#3-tags)
* 4. [Style sheets](Templates#4-style-sheets)
  * 4.1 [Creating a new style sheet](Templates#41-creating-a-new-style-sheet)
* 5. [Scripts](Templates#5-scripts)
  * 5.1 [Creating a new script](Templates#51-creating-a-new-script)
* 6. [Plugins](Templates#6-plugins)

Use templates to define the layout and content of pages displayed to users at the level of [[library|Locations#2-libraries]], [[collection|Locations#3-collections]] or individual [[shelf|Locations#4-shelves]]. If you define a template for an entire collection – or all of the library’s collections – you need not create a template for each shelf. If required, you may nevertheless create a unique template for a collection or shelf, which is used only for that particular location. If the library has several checkout counters, and each has its own location code, you can also define templates for them – either individually or as a group.

Templates may contain HTML and JavaScript code, as well as Location Service tags, which give access to the information retrieved from the database. Since the layout of templates is defined in CSS style sheets, changes can be made easily and flexibly.

### 1. Compulsory templates

The service needs five templates for each of the added [[languages|Languages]] to display all the location information. Compulsory templates ensure the service can display the pages under every circumstance. If any of the templates are missing, the service returns an empty page for a location that uses the template. Table 1 displays the compulsory templates.

<table>
          <tbody>
            <tr>
              <th style="text-align: left;">
                <p>Template</p>
              </th>
              <th style="text-align: left;">
                <p>Description</p>
              </th>
            </tr>
            <tr>
              <td style="text-align: left;">
                <p>library: all</p>
              </td>
              <td style="text-align: left;">
                <p>Used to display library-level locations.</p>
              </td>
            </tr>
            <tr>
              <td style="text-align: left;">
                <p>collection: all</p>
              </td>
              <td style="text-align: left;">
                <p>Used to display collection-level locations.</p>
              </td>
            </tr>
            <tr>
              <td style="text-align: left;">
                <p>shelf: all</p>
              </td>
              <td style="text-align: left;">
                <p>Used to display shelf-level locations.</p>
              </td>
            </tr>
            <tr>
              <td style="text-align: left;">
                <p>not available</p>
              </td>
              <td style="text-align: left;">
                <p>Used if the publication searched for is not available (status = 1).</p>
              </td>
            </tr>
            <tr>
              <td style="text-align: left;">
                <p>not found</p>
              </td>
              <td style="text-align: left;">
                <p>Used if the location searched for cannot be found.</p>
              </td>
            </tr>
          </tbody>
        </table>
_Table 1. Compulsory templates._

![](https://wiki.helsinki.fi/download/attachments/85502648/templates_1.png?version=2&modificationDate=1332602357944&api=v2)

_Figure 1. Compulsory templates._

Compulsory templates can be created automatically when adding a new language, or individually using the function for creating new templates.

[[Creating compulsory templates|Creating Compulsory Templates]].

#### 1.1 System template

All page templates are based on the default template (System template), which serves as a standard. This means that the common basic information is added automatically to new templates, saving you from having to add it separately each time you create a template. Figure 2 shows the location of the button used to edit the default template on the Templates page.

![](https://wiki.helsinki.fi/download/attachments/85502648/templates_2.png?version=2&modificationDate=1335589307192&api=v2)

_Figure 2. Edit button for the default template._

Add the basic HTML page format to the default template so that users need not write it every time they create a new template.

```
<html>
<head>
<link rel="stylesheet" href="owners/ADMIN/style.css" type="text/css" media="screen" />
<title>Location Service</title>
</head>
<body>
 
</body>
</html>
```

### 2. Creating templates

In addition to the compulsory templates, the service may also contain other templates used to override the specifications in the compulsory ones. Compulsory templates are used if no other templates have been defined for a specific [[location|Locations]]. Templates can be defined for a specific [[library|Locations#2-libraries]], [[collection|Locations#3-collections]] or [[shelf|Locations#4-shelves]]. You can also create templates that are not bound to a specific location and include them in other templates. Table 2 lists the types of templates and their scope. It does not include the compulsory templates, which are listed in Table 1.

<table>
          <tbody>
            <tr>
              <th style="text-align: left;">
                <p>Scope</p>
              </th>
              <th style="text-align: left;">
                <p>Type</p>
              </th>
              <th style="text-align: left;">
                <p>Description</p>
              </th>
            </tr>
            <tr>
              <td style="text-align: left;">
                <p>Library</p>
              </td>
              <td style="text-align: left;">
                <p>Library</p>
              </td>
              <td style="text-align: left;">[[A library-specific template.|Creating a library template]]
              </td>
            </tr>
            <tr>
              <td style="text-align: left;">
                <p>Collection</p>
              </td>
              <td style="text-align: left;">
                <p>Library</p>
              </td>
              <td style="text-align: left;">
[[A template shared by all the collections of a specific library.|Creating a template shared by all the collections of a specific library]]
              </td>
            </tr>
            <tr>
              <td style="text-align: left;">
                <p>Collection</p>
              </td>
              <td style="text-align: left;">
                <p>Library + collection</p>
              </td>
              <td style="text-align: left;">
[[A template for a specific collection in a specific library.|Creating a template for a specific collection]]
              </td>
            </tr>
            <tr>
              <td style="text-align: left;">
                <p>Shelf</p>
              </td>
              <td style="text-align: left;">
                <p>Library</p>
              </td>
              <td style="text-align: left;">
[[A template shared by all the shelves in all the collections of a specific library.|Creating a template shared by all the shelves in a specific library]]
              </td>
            </tr>
            <tr>
              <td style="text-align: left;">
                <p>Shelf</p>
              </td>
              <td style="text-align: left;">
                <p>Library + collection</p>
              </td>
              <td style="text-align: left;">
[[A template shared by all the shelves in a specific collection of a specific library.|Creating a template for all the shelves in a specific collection]]
              </td>
            </tr>
            <tr>
              <td style="text-align: left;">
                <p>Shelf</p>
              </td>
              <td style="text-align: left;">
                <p>Library + collection + shelf</p>
              </td>
              <td style="text-align: left;">
[[A template for a specific shelf in a specific collection of a specific library.|Creating a template for a specific shelf]]
              </td>
            </tr>
            <tr>
              <td style="text-align: left;">
                <p>All</p>
              </td>
              <td style="text-align: left;">
                <p>All</p>
              </td>
              <td style="text-align: left;">
[[A template that is not bound to any location.|Creating a template that is not bound to a location]]
              </td>
            </tr>
          </tbody>
        </table>
_Table 2. Types of templates and their scope._

The system decides which template to use based on the location information found in the Location Service Database and on the templates stored in the service. The procedure is the same as that used to locate publications, that is, it starts with the template that matches the location searched. At the shelf level, the order would be as follows: the system first searches for the publication’s shelf template, then for the template used for all shelves in the collection, then for the template used for all shelves in the library, and finally for the compulsory template used for all shelves in the service. Similarly, at collection level the system first looks for the collection’s own template, then for the template used for all of the library’s collections, and finally for the compulsory template used for all of the collections in the service.

To create a new template, choose the language in the **Languages** menu and click **Add new template**. The button and menu are shown in Figure 3.

![](https://wiki.helsinki.fi/download/attachments/85502648/templates_3.png?version=2&modificationDate=1335589379480&api=v2)

_Figure 3. The Languages menu and Add new template button._

Clicking Add new template opens the Add new template view (Figure 4), which you use to create a new template.

![](https://wiki.helsinki.fi/download/attachments/85502648/templates_4.png?version=1&modificationDate=1354783054914&api=v2)

_Figure 4. Add new template view._

The Libraries column lists all the libraries entered in the service, the Collections column all the collections in the selected library, and the Shelves column all the shelves in the selected collection. The Collections and Shelves columns are empty at first, because neither a library nor a shelf has yet been selected. Use the list at the top of the page to choose the level of the template. The selected level is indicated by a colour different from the others, and it is also displayed in the **Level** field. The **Template** field displays the location that the new template is linked to. Its value is the name of the template, and it is formed by the Location code values of the selected library, collection and shelf. Templates of the type Other are not linked to any location, and their names can be chosen freely.

**NB!** The Collections and Shelves columns are supposed to remain empty if their content is not related to the selected level. If you have selected the Library level, both the Collections and Shelves columns are void of information. At the collection level, only the Shelves column remains empty.

**Example:** In Figure 4, the user is creating a shelf-level template for shelf 004 in the Main Collection of the Main Library. In the list at the top of the page, the user first selects Shelf as the level, and then clicks on Main Collection under Libraries. A list of the selected library’s collections is now displayed under Collections, and the user selects Main collection. After the collection has been selected, a list of its shelves is displayed under Shelves. The user selects shelf 004. The Template field now displays the text ‘L Col 004’, which consists of the selected location codes and indicates the location that the newly created template relates to. The level of the template is determined by the choice made in the list at the top of the page. The Main Library’s location code is ‘L’, the Main Collection’s location code is ‘Col’, and the shelf code is 004. Put together, the codes form the text ‘L Col 004’ displayed in the Template field. To create a template common to all the shelves in the Main Collection, you would proceed as described above, except for selecting the shelf. In this case, the Template field would display the text ‘L Col’. If you wanted to create a template common to all the shelves in all of the Main Library’s collections, you would also leave the collection unselected. The Template field would then simply display the Main Library’s location code, ‘L’.

**NB!** The Template field indicates the name of the template and always consists of location codes. However, some locations may not have a code assigned to them. In such cases, selecting a location does not change the content of the Template field. If, for example, the library and collection in the example above did not have a location code, the Template field would remain empty until the selection of the shelf. The final value of the field would be ‘004’.

Instructions for creating different types of templates:

* [[Creating a library template]]
* [[Creating a template shared by all the collections of a specific library]]
* [[Creating a template for a specific collection]]
* [[Creating a template shared by all the shelves in a specific library]]
* [[Creating a template for all the shelves in a specific collection]]
* [[Creating a template for a specific shelf]]
* [[Creating a template that is not bound to a location]]

#### 2.1 Include collection code setting

The **Include collection code** checkbox at the top of the **Add template** view in Figure 4 is related to the [[Collection code|Locations#32-collection-code-setting]] field in the [[collection|Locations#3-collections]] information. If you select the checkbox, the Collection code defined in collection- and shelf-level templates will be added to the name of the template, allowing for unique templates to be defined for locations with the same signum. The Collection code is displayed after the name of the template, formed by the location codes of the library, collection and shelf selected in the **Template** field. If no Collection code is associated with the selected location, this checkbox has no impact on the name of the template. If the library’s collections have no overlapping signums, there is no need to use the [[Include collection code|Locations#32-collection-code-setting]] setting.

**Example:** Library L has two collections, e.g., a textbook collection and a general collection, which contain overlapping signums, such as L001. However, a shelf-level template needs to be created for each collection so that information specific to either of the two collections can be included in the template. The code of the textbook collection, “texcol”, and that of the general collection, “gencol”, have been entered in the **Collection code** field of each collection. When creating shelf-level templates, you must select the Include collection code checkbox. This will display the code of the selected collection at the end of the template name. The template will now be used only for shelves in the selected collection. If you do not select the **Include collection code** checkbox, the template will be used for shelves in both the textbook and general collections. This is because the signums of the shelves in both collections are identical, as are the names of the templates if they do not contain the collection code. If a library has collections with overlapping signums, some of the collections can be assigned templates with the Include collection code selected, while using a shared template for the other collections.

#### 2.2 Renaming

To rename a template, select it in the **Templates** menu and click the **Rename** button to the right of the menu. This displays the **Rename template** view, which is otherwise identical to that shown in Figure 4 except for the heading. Use this view to rename the template. Renaming is based on the same principles applied in the creation of a new template.

#### 2.3 Including a template in another template

Templates that are not linked to a specific location can be included in other templates. This means that the content of the included template becomes a part of the other template. Templates included in others may contain Location Service tags and HTML or JavaScript code. The template content will be added to the selected place on the page. To include a template, first select it in the left-hand side **Includes** list, which contains all the templates available for inclusion. The system will add a tag that includes the selected template to the other template.

[[Creating a template that is not bound to a location]].

### 3. Tags

Templates are HTML text files to which you can add information from the Location Service database using the service’s own tags. The service includes a set of pre-defined tags, each of which corresponds to specific information in the service. If the location searched for does not contain information corresponding to a particular tag in a template, the tag will not be displayed on the page. You can also add text and conventional HTML tags to Location Service tags. These, too, will be displayed only if the service includes information corresponding to the tag. Consequently, you can safely add tags and related text to templates even if you know that some of the locations that use the templates do not contain all of the information corresponding to the tags. No erroneous information is shown on the page displayed to the user. Instead, the tag and related text are not shown at all. The following examples illustrate Location Service tags and their use.

```
To add the volume’s main word:

<!--$MAIN_WORD-->

A link to the English-language page of a location if the link text is “In English”:

<!--$LINK('en', 'In English')-->

To add the location code of a volume, using both normal text and HTML code:

<!--<br />Hyllynumero: <b>$SHELF_LOCATION_CODE</b>-->

To display a volume on a library map:

<!--$SHELF_MAP-->

To display an image related to the volume:

<!--$SHELF_IMAGE-->

To display an image related to the collection:

<!--$COLLECTION_IMAGE-->

To display an image related to the library:

<!--$LIBRARY_IMAGE-->

To list a shelf’s subject matters, with subject matters separated by a comma and space (‘, ‘) and a full stop (‘.’) added after the last subject matter:

<!--$SHELF_SUBJECTS(', ', '.')-->

A list of all the tags available at the template’s level, as well as their values:

<!--$DEBUG-->

To embed a Google Map of the address Teollisuuskatu 23 Helsinki with a zoom level of 14 (the value must fall between 0 and 21):

<!--$GOOGLE_MAP('Teollisuuskatu 23 Helsinki', '14')-->
```

Some of the Location Service tags can be used only for collections and shelves. Since shelves are the most specific level, all of the tags supported by the system can be used at shelf level. The library level, in turn, supports a smaller number of tags. Table 3 describes Location Service tags and their support at different levels. All tags must be placed within HTML comments in templates.

In some cases, the information related to a tag is placed within an HTML tag in the HTML page generated by Location Service. In addition, a value is specified for the class and/or id attributes of the HTML <a> tag. These values are also described in Table 3. They can be used in template style sheets and scripts.

<table>
          <tbody>
            <tr>
              <th style="text-align: left;">
                <p>Tag</p>
              </th>
              <th style="text-align: left;">
                <p>Library level</p>
              </th>
              <th style="text-align: left;">
                <p>Collection level</p>
              </th>
              <th style="text-align: left;">
                <p>Shelf level</p>
              </th>
              <th style="text-align: left;">
                <p>Description</p>
              </th>
              <th style="text-align: left;">
                <p>HTML tag</p>
              </th>
              <th style="text-align: left;">
                <p>id</p>
              </th>
              <th style="text-align: left;">
                <p>class</p>
              </th>
            </tr>
            <tr>
              <td style="text-align: left;">
                <p>$DEBUG</p>
              </td>
              <td style="text-align: left;">
                <p>X</p>
              </td>
              <td style="text-align: left;">
                <p>X</p>
              </td>
              <td style="text-align: left;">
                <p>X</p>
              </td>
              <td style="text-align: left;">
                <p>Generates a list of all the tags available at the template’s level, as well as their values. FOR TEST USE ONLY.</p>
              </td>
              <td style="text-align: left;">
                <p> </p>
              </td>
              <td style="text-align: left;">
                <p> </p>
              </td>
              <td style="text-align: left;">
                <p> </p>
              </td>
            </tr>
            <tr>
              <td style="text-align: left;">
                <p>$LINK('code', 'label')</p>
              </td>
              <td style="text-align: left;">
                <p>X</p>
              </td>
              <td style="text-align: left;">
                <p>X</p>
              </td>
              <td style="text-align: left;">
                <p>X</p>
              </td>
              <td style="text-align: left;">
                <p>A link to the page in another language; code = target language code, label = link text displayed on the page.</p>
              </td>
              <td style="text-align: left;">
                <p>a</p>
              </td>
              <td style="text-align: left;">
                <p> </p>
              </td>
              <td style="text-align: left;">
                <p> </p>
              </td>
            </tr>
            <tr>
              <td style="text-align: left;">
                <p>$LINK_COLLECTION('label')</p>
              </td>
              <td style="text-align: left;">
                <p> </p>
              </td>
              <td style="text-align: left;">
                <p> </p>
              </td>
              <td style="text-align: left;">
                <p>X</p>
              </td>
              <td style="text-align: left;">
                <p>A link to the page of the collection to which the shelf belongs; link = link text displayed on the page.</p>
              </td>
              <td style="text-align: left;">
                <p>a</p>
              </td>
              <td style="text-align: left;">
                <p> </p>
              </td>
              <td style="text-align: left;">
                <p> </p>
              </td>
            </tr>
            <tr>
              <td style="text-align: left;">
                <p>$LINK_LIBRARY('label')</p>
              </td>
              <td style="text-align: left;">
                <p> </p>
              </td>
              <td style="text-align: left;">
                <p>X</p>
              </td>
              <td style="text-align: left;">
                <p>X</p>
              </td>
              <td style="text-align: left;">
                <p>A link to the page of the library to which the collection/shelf belongs; link = link text displayed on the page.</p>
              </td>
              <td style="text-align: left;">
                <p>a</p>
              </td>
              <td style="text-align: left;">
                <p> </p>
              </td>
              <td style="text-align: left;">
                <p> </p>
              </td>
            </tr>
            <tr>
              <td style="text-align: left;">
                <p>$MAIN_WORD</p>
              </td>
              <td style="text-align: left;">
                <p> </p>
              </td>
              <td style="text-align: left;">
                <p>X</p>
              </td>
              <td style="text-align: left;">
                <p>X </p>
              </td>
              <td style="text-align: left;">
                <p>Main word.</p>
              </td>
              <td style="text-align: left;">
                <p> </p>
              </td>
              <td style="text-align: left;">
                <p> </p>
              </td>
              <td style="text-align: left;">
                <p> </p>
              </td>
            </tr>
            <tr>
              <td style="text-align: left;">
                <p>$CALLNO</p>
              </td>
              <td style="text-align: left;">
                <p>X </p>
              </td>
              <td style="text-align: left;">
                <p>X </p>
              </td>
              <td style="text-align: left;">
                <p>X</p>
              </td>
              <td style="text-align: left;">
                <p>Call number without the main word.</p>
              </td>
              <td style="text-align: left;">
                <p> </p>
              </td>
              <td style="text-align: left;">
                <p> </p>
              </td>
              <td style="text-align: left;">
                <p> </p>
              </td>
            </tr>
            <tr>
              <td style="text-align: left;">
                <p>$LIBRARY_LOCATION_CODE</p>
              </td>
              <td style="text-align: left;">
                <p>X </p>
              </td>
              <td style="text-align: left;">
                <p>X </p>
              </td>
              <td style="text-align: left;">
                <p>X </p>
              </td>
              <td style="text-align: left;">
                <p>Location code of the library.</p>
              </td>
              <td style="text-align: left;">
                <p> </p>
              </td>
              <td style="text-align: left;">
                <p> </p>
              </td>
              <td style="text-align: left;">
                <p> </p>
              </td>
            </tr>
            <tr>
              <td style="text-align: left;">
                <p>$COLLECTION_LOCATION_CODE</p>
              </td>
              <td style="text-align: left;">
                <p> </p>
              </td>
              <td style="text-align: left;">
                <p>X </p>
              </td>
              <td style="text-align: left;">
                <p>X </p>
              </td>
              <td style="text-align: left;">
                <p>Location code of the collection.</p>
              </td>
              <td style="text-align: left;">
                <p> </p>
              </td>
              <td style="text-align: left;">
                <p> </p>
              </td>
              <td style="text-align: left;">
                <p> </p>
              </td>
            </tr>
            <tr>
              <td style="text-align: left;">
                <p>$SHELF_LOCATION_CODE</p>
              </td>
              <td style="text-align: left;">
                <p> </p>
              </td>
              <td style="text-align: left;">
                <p> </p>
              </td>
              <td style="text-align: left;">
                <p>X </p>
              </td>
              <td style="text-align: left;">
                <p>Location code of the shelf.</p>
              </td>
              <td style="text-align: left;">
                <p> </p>
              </td>
              <td style="text-align: left;">
                <p> </p>
              </td>
              <td style="text-align: left;">
                <p> </p>
              </td>
            </tr>
            <tr>
              <td style="text-align: left;">
                <p>$GOOGLE_MAP('a')</p>
              </td>
              <td style="text-align: left;">
                <p>X</p>
              </td>
              <td style="text-align: left;">
                <p>X</p>
              </td>
              <td style="text-align: left;">
                <p>X</p>
              </td>
              <td style="text-align: left;">
                <p>The address on a Google Map; a = address.</p>
              </td>
              <td style="text-align: left;">
                <p>iframe</p>
              </td>
              <td style="text-align: left;">
                <p>map</p>
              </td>
              <td style="text-align: left;">
                <p>google_map</p>
              </td>
            </tr>
            <tr>
              <td style="text-align: left;">
                <p>$GOOGLE_MAP('a','b')</p>
              </td>
              <td style="text-align: left;">
                <p>X</p>
              </td>
              <td style="text-align: left;">
                <p>X</p>
              </td>
              <td style="text-align: left;">
                <p>X</p>
              </td>
              <td style="text-align: left;">
                <p>The address on a Google Map; a = address, b = link text that displays the map in a new window when clicked.</p>
              </td>
              <td style="text-align: left;">
                <p>iframe</p>
              </td>
              <td style="text-align: left;">
                <p>map</p>
              </td>
              <td style="text-align: left;">
                <p>google_map</p>
              </td>
            </tr>
            <tr>
              <td style="text-align: left;">
                <p>$GOOGLE_MAP('a','b')</p>
              </td>
              <td style="text-align: left;">
                <p>X</p>
              </td>
              <td style="text-align: left;">
                <p>X</p>
              </td>
              <td style="text-align: left;">
                <p>X</p>
              </td>
              <td style="text-align: left;">
                <p>The address on a Google Map; a = address, b = zoom level (0–21).</p>
              </td>
              <td style="text-align: left;">
                <p>iframe</p>
              </td>
              <td style="text-align: left;">
                <p>map</p>
              </td>
              <td style="text-align: left;">
                <p>google_map</p>
              </td>
            </tr>
            <tr>
              <td style="text-align: left;">
                <p>$GOOGLE_MAP('a','b')</p>
              </td>
              <td style="text-align: left;">
                <p>X</p>
              </td>
              <td style="text-align: left;">
                <p>X</p>
              </td>
              <td style="text-align: left;">
                <p>X</p>
              </td>
              <td style="text-align: left;">
                <p>The address on a Google Map; a = address, b = language (code) of the Google Maps interface. (<a href="https://spreadsheets.google.com/pub?key=p9pdwsai2hDMsLkXsoM05KQ&amp;gid=1" style="text-decoration: underline;">language codes</a>)</p>
              </td>
              <td style="text-align: left;">
                <p>iframe</p>
              </td>
              <td style="text-align: left;">
                <p>map</p>
              </td>
              <td style="text-align: left;">
                <p>google_map</p>
              </td>
            </tr>
            <tr>
              <td style="text-align: left;">
                <p>$GOOGLE_MAP('a','b','c')</p>
              </td>
              <td style="text-align: left;">
                <p>X</p>
              </td>
              <td style="text-align: left;">
                <p>X</p>
              </td>
              <td style="text-align: left;">
                <p>X</p>
              </td>
              <td style="text-align: left;">
                <p>The address on a Google Map; a = address, b = zoom level (0–21), c = link text that displays the map in a new window when clicked.</p>
              </td>
              <td style="text-align: left;">
                <p>iframe</p>
              </td>
              <td style="text-align: left;">
                <p>map</p>
              </td>
              <td style="text-align: left;">
                <p>google_map</p>
              </td>
            </tr>
            <tr>
              <td style="text-align: left;">
                <p>$GOOGLE_MAP('a','b','c')</p>
              </td>
              <td style="text-align: left;">
                <p>X</p>
              </td>
              <td style="text-align: left;">
                <p>X</p>
              </td>
              <td style="text-align: left;">
                <p>X</p>
              </td>
              <td style="text-align: left;">
                <p>The address on a Google Map; a = address, b = zoom level (0–21), c = language (code) of the Google Maps interface. (<a href="https://spreadsheets.google.com/pub?key=p9pdwsai2hDMsLkXsoM05KQ&amp;gid=1" style="text-decoration: underline;">language codes</a>)</p>
              </td>
              <td style="text-align: left;">
                <p>iframe</p>
              </td>
              <td style="text-align: left;">
                <p>map</p>
              </td>
              <td style="text-align: left;">
                <p>google_map</p>
              </td>
            </tr>
            <tr>
              <td style="text-align: left;">
                <p>$GOOGLE_MAP('a','b','c','d')</p>
              </td>
              <td style="text-align: left;">
                <p>X</p>
              </td>
              <td style="text-align: left;">
                <p>X</p>
              </td>
              <td style="text-align: left;">
                <p>X</p>
              </td>
              <td style="text-align: left;">
                <p>The address on a Google Map; a = address, b = zoom level (0–21), c = link text that displays the map in a new window when clicked, d = language (code) of the Google Maps interface. (<a href="https://spreadsheets.google.com/pub?key=p9pdwsai2hDMsLkXsoM05KQ&amp;gid=1" style="text-decoration: underline;">language codes</a>)</p>
              </td>
              <td style="text-align: left;">
                <p>iframe</p>
              </td>
              <td style="text-align: left;">
                <p>map</p>
              </td>
              <td style="text-align: left;">
                <p>google_map</p>
              </td>
            </tr>
            <tr>
              <td style="text-align: left;">
                <p>$LIBRARY_MAP</p>
              </td>
              <td style="text-align: left;">
                <p>X </p>
              </td>
              <td style="text-align: left;">
                <p>X </p>
              </td>
              <td style="text-align: left;">
                <p>X </p>
              </td>
              <td style="text-align: left;">
                <p>Library on the map.</p>
              </td>
              <td style="text-align: left;">
                <p>img / iframe</p>
              </td>
              <td style="text-align: left;">
                <p>map_library</p>
              </td>
              <td style="text-align: left;">
                <p>map / google_map</p>
              </td>
            </tr>
            <tr>
              <td style="text-align: left;">
                <p>$LIBRARY_MAP('label')</p>
              </td>
              <td style="text-align: left;">
                <p>X </p>
              </td>
              <td style="text-align: left;">
                <p>X </p>
              </td>
              <td style="text-align: left;">
                <p>X </p>
              </td>
              <td style="text-align: left;">
                <p>Library on the map; label = link text that displays the map in a new window when clicked. <strong>NB!</strong> Works only with Google Maps. The link text is not taken into account with other maps. </p>
              </td>
              <td style="text-align: left;">
                <p>img / iframe</p>
              </td>
              <td style="text-align: left;">
                <p>map_library</p>
              </td>
              <td style="text-align: left;">
                <p>map / google_map</p>
              </td>
            </tr>
            <tr>
              <td style="text-align: left;">
                <p>$COLLECTION_MAP</p>
              </td>
              <td style="text-align: left;">
                <p> </p>
              </td>
              <td style="text-align: left;">
                <p>X </p>
              </td>
              <td style="text-align: left;">
                <p>X </p>
              </td>
              <td style="text-align: left;">
                <p>Collection on the map.</p>
              </td>
              <td style="text-align: left;">
                <p>img / iframe</p>
              </td>
              <td style="text-align: left;">
                <p>map_collection</p>
              </td>
              <td style="text-align: left;">
                <p>map / google_map</p>
              </td>
            </tr>
            <tr>
              <td style="text-align: left;">
                <p>$COLLECTION_MAP('label')</p>
              </td>
              <td style="text-align: left;">
                <p> </p>
              </td>
              <td style="text-align: left;">
                <p>X </p>
              </td>
              <td style="text-align: left;">
                <p>X </p>
              </td>
              <td style="text-align: left;">
                <p>Collection on the map; label = link text that displays the map in a new window when clicked. <strong>NB!</strong> Works only with Google Maps. The link text is not taken into account with other maps.</p>
              </td>
              <td style="text-align: left;">
                <p>img / iframe</p>
              </td>
              <td style="text-align: left;">
                <p>map_collection</p>
              </td>
              <td style="text-align: left;">
                <p>map / google_map</p>
              </td>
            </tr>
            <tr>
              <td style="text-align: left;">
                <p>$SHELF_MAP</p>
              </td>
              <td style="text-align: left;">
                <p> </p>
              </td>
              <td style="text-align: left;">
                <p> </p>
              </td>
              <td style="text-align: left;">
                <p>X </p>
              </td>
              <td style="text-align: left;">
                <p>Shelf on the map.</p>
              </td>
              <td style="text-align: left;">
                <p>img / iframe</p>
              </td>
              <td style="text-align: left;">
                <p>map_shelf</p>
              </td>
              <td style="text-align: left;">
                <p>map / google_map</p>
              </td>
            </tr>
            <tr>
              <td style="text-align: left;">
                <p>$SHELF_MAP('label')</p>
              </td>
              <td style="text-align: left;">
                <p> </p>
              </td>
              <td style="text-align: left;">
                <p> </p>
              </td>
              <td style="text-align: left;">
                <p>X </p>
              </td>
              <td style="text-align: left;">
                <p>Shelf on the map; label = link text that displays the map in a new window when clicked. <strong>NB!</strong> Works only with Google Maps. The link text is not taken into account with other maps.</p>
              </td>
              <td style="text-align: left;">
                <p>img / iframe</p>
              </td>
              <td style="text-align: left;">
                <p>map_shelf</p>
              </td>
              <td style="text-align: left;">
                <p>map / google_map</p>
              </td>
            </tr>
            <tr>
              <td style="text-align: left;">
                <p>$LIBRARY_IMAGE</p>
              </td>
              <td style="text-align: left;">
                <p>X </p>
              </td>
              <td style="text-align: left;">
                <p>X </p>
              </td>
              <td style="text-align: left;">
                <p>X </p>
              </td>
              <td style="text-align: left;">
                <p>Image related to the library.</p>
              </td>
              <td style="text-align: left;">
                <p>img</p>
              </td>
              <td style="text-align: left;">
                <p>img_library</p>
              </td>
              <td style="text-align: left;">
                <p>image</p>
              </td>
            </tr>
            <tr>
              <td style="text-align: left;">
                <p>$COLLECTION_IMAGE</p>
              </td>
              <td style="text-align: left;">
                <p> </p>
              </td>
              <td style="text-align: left;">
                <p>X </p>
              </td>
              <td style="text-align: left;">
                <p>X </p>
              </td>
              <td style="text-align: left;">
                <p>Image related to the collection. </p>
              </td>
              <td style="text-align: left;">
                <p>img</p>
              </td>
              <td style="text-align: left;">
                <p>img_collection</p>
              </td>
              <td style="text-align: left;">
                <p>image</p>
              </td>
            </tr>
            <tr>
              <td style="text-align: left;">
                <p>$SHELF_IMAGE</p>
              </td>
              <td style="text-align: left;">
                <p> </p>
              </td>
              <td style="text-align: left;">
                <p> </p>
              </td>
              <td style="text-align: left;">
                <p>X </p>
              </td>
              <td style="text-align: left;">
                <p>Image related to the shelf. </p>
              </td>
              <td style="text-align: left;">
                <p>img</p>
              </td>
              <td style="text-align: left;">
                <p>img_shelf</p>
              </td>
              <td style="text-align: left;">
                <p>image</p>
              </td>
            </tr>
            <tr>
              <td style="text-align: left;">
                <p>$COLLECTION_SUBJECT</p>
              </td>
              <td style="text-align: left;">
                <p> </p>
              </td>
              <td style="text-align: left;">
                <p>X </p>
              </td>
              <td style="text-align: left;">
                <p>X </p>
              </td>
              <td style="text-align: left;">
                <p>Subject matters of the collection.</p>
              </td>
              <td style="text-align: left;">
                <p>span</p>
              </td>
              <td style="text-align: left;">
                <p> </p>
              </td>
              <td style="text-align: left;">
                <p>subject_matter_collection</p>
              </td>
            </tr>
            <tr>
              <td style="text-align: left;">
                <p>$SHELF_SUBJECT</p>
              </td>
              <td style="text-align: left;">
                <p> </p>
              </td>
              <td style="text-align: left;">
                <p> </p>
              </td>
              <td style="text-align: left;">
                <p>X </p>
              </td>
              <td style="text-align: left;">
                <p>Subject matters of the shelf.</p>
              </td>
              <td style="text-align: left;">
                <p>span</p>
              </td>
              <td style="text-align: left;">
                <p> </p>
              </td>
              <td style="text-align: left;">
                <p>subject_matter_shelf</p>
              </td>
            </tr>
            <tr>
              <td style="text-align: left;">
                <p>$COLLECTION_SUBJECT('a', 'b')</p>
              </td>
              <td style="text-align: left;">
                <p> </p>
              </td>
              <td style="text-align: left;">
                <p>X </p>
              </td>
              <td style="text-align: left;">
                <p>X </p>
              </td>
              <td style="text-align: left;">
                <p>Subject matters of the collection; a = the character separating subject matters, b = the last character after subject matters.</p>
              </td>
              <td style="text-align: left;">
                <p>span</p>
              </td>
              <td style="text-align: left;">
                <p> </p>
              </td>
              <td style="text-align: left;">
                <p>subject_matter_collection</p>
              </td>
            </tr>
            <tr>
              <td style="text-align: left;">
                <p>$SHELF_SUBJECT('a', 'b')</p>
              </td>
              <td style="text-align: left;">
                <p> </p>
              </td>
              <td style="text-align: left;">
                <p> </p>
              </td>
              <td style="text-align: left;">
                <p>X </p>
              </td>
              <td style="text-align: left;">
                <p>Subject matters of the shelf; a = the character separating subject matters, b = the last character after subject matters. </p>
              </td>
              <td style="text-align: left;">
                <p>span</p>
              </td>
              <td style="text-align: left;">
                <p> </p>
              </td>
              <td style="text-align: left;">
                <p>subject_matter_shelf</p>
              </td>
            </tr>
            <tr>
              <td style="text-align: left;">
                <p>$COLLECTION_SHELF_NUMBER</p>
              </td>
              <td style="text-align: left;">
                <p> </p>
              </td>
              <td style="text-align: left;">
                <p>X </p>
              </td>
              <td style="text-align: left;">
                <p>X </p>
              </td>
              <td style="text-align: left;">
                <p>The number of the shelf that contains the collection. </p>
              </td>
              <td style="text-align: left;">
                <p> </p>
              </td>
              <td style="text-align: left;">
                <p> </p>
              </td>
              <td style="text-align: left;">
                <p> </p>
              </td>
            </tr>
            <tr>
              <td style="text-align: left;">
                <p>$SHELF_NUMBER</p>
              </td>
              <td style="text-align: left;">
                <p> </p>
              </td>
              <td style="text-align: left;">
                <p> </p>
              </td>
              <td style="text-align: left;">
                <p>X </p>
              </td>
              <td style="text-align: left;">
                <p>The number of the shelf that contains the shelf. </p>
              </td>
              <td style="text-align: left;">
                <p> </p>
              </td>
              <td style="text-align: left;">
                <p> </p>
              </td>
              <td style="text-align: left;">
                <p> </p>
              </td>
            </tr>
            <tr>
              <td style="text-align: left;">
                <p>$LIBRARY_FLOOR</p>
              </td>
              <td style="text-align: left;">
                <p>X </p>
              </td>
              <td style="text-align: left;">
                <p>X </p>
              </td>
              <td style="text-align: left;">
                <p>X </p>
              </td>
              <td style="text-align: left;">
                <p>The library floor. </p>
              </td>
              <td style="text-align: left;">
                <p> </p>
              </td>
              <td style="text-align: left;">
                <p> </p>
              </td>
              <td style="text-align: left;">
                <p> </p>
              </td>
            </tr>
            <tr>
              <td style="text-align: left;">
                <p>$COLLECTION_FLOOR</p>
              </td>
              <td style="text-align: left;">
                <p> </p>
              </td>
              <td style="text-align: left;">
                <p>X </p>
              </td>
              <td style="text-align: left;">
                <p>X </p>
              </td>
              <td style="text-align: left;">
                <p>The collection floor. </p>
              </td>
              <td style="text-align: left;">
                <p> </p>
              </td>
              <td style="text-align: left;">
                <p> </p>
              </td>
              <td style="text-align: left;">
                <p> </p>
              </td>
            </tr>
            <tr>
              <td style="text-align: left;">
                <p>$SHELF_FLOOR</p>
              </td>
              <td style="text-align: left;">
                <p> </p>
              </td>
              <td style="text-align: left;">
                <p> </p>
              </td>
              <td style="text-align: left;">
                <p>X </p>
              </td>
              <td style="text-align: left;">
                <p>The shelf floor. </p>
              </td>
              <td style="text-align: left;">
                <p> </p>
              </td>
              <td style="text-align: left;">
                <p> </p>
              </td>
              <td style="text-align: left;">
                <p> </p>
              </td>
            </tr>
            <tr>
              <td style="text-align: left;">
                <p>$LIBRARY_DESCRIPTION</p>
              </td>
              <td style="text-align: left;">
                <p>X </p>
              </td>
              <td style="text-align: left;">
                <p>X </p>
              </td>
              <td style="text-align: left;">
                <p>X </p>
              </td>
              <td style="text-align: left;">
                <p>A free-form description of the library.</p>
              </td>
              <td style="text-align: left;">
                <p> </p>
              </td>
              <td style="text-align: left;">
                <p> </p>
              </td>
              <td style="text-align: left;">
                <p> </p>
              </td>
            </tr>
            <tr>
              <td style="text-align: left;">
                <p>$COLLECTION_DESCRIPTION</p>
              </td>
              <td style="text-align: left;">
                <p> </p>
              </td>
              <td style="text-align: left;">
                <p>X </p>
              </td>
              <td style="text-align: left;">
                <p>X </p>
              </td>
              <td style="text-align: left;">
                <p>A free-form description of the collection.</p>
              </td>
              <td style="text-align: left;">
                <p> </p>
              </td>
              <td style="text-align: left;">
                <p> </p>
              </td>
              <td style="text-align: left;">
                <p> </p>
              </td>
            </tr>
            <tr>
              <td style="text-align: left;">
                <p>$SHELF_DESCRIPTION</p>
              </td>
              <td style="text-align: left;">
                <p> </p>
              </td>
              <td style="text-align: left;">
                <p> </p>
              </td>
              <td style="text-align: left;">
                <p>X </p>
              </td>
              <td style="text-align: left;">
                <p>A free-form description of the shelf.</p>
              </td>
              <td style="text-align: left;">
                <p> </p>
              </td>
              <td style="text-align: left;">
                <p> </p>
              </td>
              <td style="text-align: left;">
                <p> </p>
              </td>
            </tr>
            <tr>
              <td style="text-align: left;">
                <p>$LIBRARY_NOTE</p>
              </td>
              <td style="text-align: left;">
                <p>X </p>
              </td>
              <td style="text-align: left;">
                <p>X </p>
              </td>
              <td style="text-align: left;">
                <p>X </p>
              </td>
              <td style="text-align: left;">
                <p>Free-form comment regarding the library.</p>
              </td>
              <td style="text-align: left;">
                <p> </p>
              </td>
              <td style="text-align: left;">
                <p> </p>
              </td>
              <td style="text-align: left;">
                <p> </p>
              </td>
            </tr>
            <tr>
              <td style="text-align: left;">
                <p>$COLLECTION_NOTE</p>
              </td>
              <td style="text-align: left;">
                <p> </p>
              </td>
              <td style="text-align: left;">
                <p>X </p>
              </td>
              <td style="text-align: left;">
                <p>X </p>
              </td>
              <td style="text-align: left;">
                <p>Free-form comment regarding the collection.</p>
              </td>
              <td style="text-align: left;">
                <p> </p>
              </td>
              <td style="text-align: left;">
                <p> </p>
              </td>
              <td style="text-align: left;">
                <p> </p>
              </td>
            </tr>
            <tr>
              <td style="text-align: left;">
                <p>$SHELF_NOTE</p>
              </td>
              <td style="text-align: left;">
                <p> </p>
              </td>
              <td style="text-align: left;">
                <p> </p>
              </td>
              <td style="text-align: left;">
                <p>X </p>
              </td>
              <td style="text-align: left;">
                <p>Free-form comment regarding the shelf.</p>
              </td>
              <td style="text-align: left;">
                <p> </p>
              </td>
              <td style="text-align: left;">
                <p> </p>
              </td>
              <td style="text-align: left;">
                <p> </p>
              </td>
            </tr>
          </tbody>
        </table>
_Table 3. Tags supported by Location Service._

The template determines which tags are available. When working with templates, the available tags are displayed in the Available tags menu on the left. To add a tag to the template, simply click on it. Before clicking on a tag, place the cursor where you want to add the tag on the template. Figure 4 illustrates the tags available when working with a library-level template.

![](https://wiki.helsinki.fi/download/attachments/85502648/templates_13.png?version=2&modificationDate=1354782591070&api=v2)

_Figure 4. Tags available for a library-level template._

### 4. Style sheets

The layout of templates is best defined in a separate CSS style sheet to ensure that the layout can be edited as easily and flexibly as possible. If a style sheet is used by several templates, changes made to it immediately show in all of them. The style sheet used in a template is defined in the **head** section.

The service includes one default style sheet, and others can be created freely. This allows for the creation of different style sheets for different types of templates or for templates in different languages. You can freely edit all style sheets, as well as delete style sheets you created. The default style sheet is the only one that cannot be deleted. You may find the colour selector shown in the editor in Figure 5 useful when editing style sheets. The selector displays the hexadecimal value of the chosen colour. Display the colour selector by clicking the colour palette above the **Save** button.

![](https://wiki.helsinki.fi/download/attachments/85502648/templates_12.png?version=1&modificationDate=1332677970619&api=v2)

_Figure 5. Using the colour selector to edit style sheets._

To use a style sheet in a template, add a link to the style sheet to the template’s **head** section. A single template may have several style sheets, in which case a link must be added for each of them. It is very easy to add links, since the system generates links to style sheets on the user’s behalf. Select the style sheet you wish to add from the **Css files** list, which includes all the available style sheets, on the left-hand side of the window. The system then adds a style sheet link to the template. Before adding a link, place the cursor where you want to add the link on the template. The default style sheet is listed as Default, while the others are listed by the name given to them at the time they were created.

![](https://wiki.helsinki.fi/download/attachments/85502648/templates_16.png?version=2&modificationDate=1354782663760&api=v2)

**Figure 6. Css files list.**

The following example shows a link to the default style sheet, with TEST representing the owner code of the organization. **NB! TEST must be replaced with the organization’s own owner code.** 

```
<link rel="stylesheet" href="owners/TEST/style.css" type="text/css" media="screen" />
```

#### 4.1 Creating a new style sheet

![](https://wiki.helsinki.fi/download/attachments/85502648/templates_14.png?version=1&modificationDate=1332685744994&api=v2)

_Figure 7. Creating a new style sheet._

1. Write the name of the new style sheet in the **Add new style sheet** field. **NB!** Do not include the .css extension, since it will be added to the file name automatically.
2. Click the **Add** button.
3. Location Service displays a notification of the success or failure of the operation.
4. A successfully created style sheet is available for selection in the **Style sheets** drop-down menu.

**NB!** The most likely reason for failure is that a style sheet with the same name already exists.

### 5. Scripts

The static layout of pages displayed to users is based on templates and style sheets. Scripts can be used to make pages more dynamic and to change their layout based on users’ actions.

Location Service contains a few pre-defined scripts, or plugins, as well as the functions needed to create and save scripts. You can add scripts directly to templates or create JavaScript files (identified by the .js extension). To include files in templates, add a link to the file containing the script to the template’s head section. Location Service contains a copy of the jQuery library. In addition, the library is offered by numerous public servers that are available online and can be freely linked to.

It is very easy to include the jQuery library and your own scripts in templates: the editor used for templates offers all the functionality required. If, however, the files are not stored in Location Service, you must include them (i.e., add the links to them) manually. You can easily add scripts and the jQuery library to a template by using the menu on the left-hand side. Your own scripts are listed under the Scripts heading and the jQuery library under the jQuery heading. On the template, place the cursor where you want to make the addition, and click the appropriate script in the menu.

![](https://wiki.helsinki.fi/download/attachments/85502648/templates_17.png?version=2&modificationDate=1354782663767&api=v2)

_Figure 8. Adding a link to a script or the jQuery library to a template._

The following example illustrates links to the jQuery library (included in Location Service) and to a user-created script.js file in the template’s head section.

```
<script type="text/javascript" src="scripts/jquery-latest.min.js"></script>
<script type="text/javascript" src="owners/TEST/scripts/script.js"></script>
```

As the jQuery library develops and new versions come out, the number of versions offered by Location Service will also change. Older versions remain in the service, available for use, even if a new version is released. You can also link to a specific library version, as shown below.

```
<script type="text/javascript" src="scripts/jquery-1.7.1.min.js"></script>
```

Another option is to automatically link to the latest version, as shown below.

```
<script type="text/javascript" src="scripts/jquery-latest.min.js"></script>
```

When linking directly to the latest version, keep in mind that some of the techniques in older versions may not work the same way in newer versions. Scripts should therefore be tested in different versions before migrating changes into production.

#### 5.1 Creating a new script

![](https://wiki.helsinki.fi/download/attachments/85502648/templates_15.png?version=1&modificationDate=1332685820248&api=v2)

_Figure 9. Creating a new script._

1. Enter the name of the script in the **Add new script** field. **NB!** Do not include the .js extension, since it will be added to the file name automatically.
2. Click the Add button.
3. Location Service displays a notification of the success or failure of the operation.
4. A successfully created script is available for use in the **Scripts** drop-down menu.

**NB!** The most likely reason for failure is that a script with the same name already exists.

### 6. Plugins

In Location Service, templates can include JavaScript/jQuery plugins available to all users. Plugins are used, among other things, to add dynamic functionality to pages displayed to users. Examples of such functionality include the creation of a list of locations dealing with the same subject matter. A list of plugins offered by the service is displayed under the Plugins heading to the left of the editing view. New plugins are added to the service as requested by users.

![](https://wiki.helsinki.fi/download/attachments/85502648/templates_18.png?version=2&modificationDate=1354782663774&api=v2)

_Figure 10. Plugins menu._

The use of plugins is defined for individual templates, which means that the same plugins do not need to be used in all the templates. To implement a plugin, include the jQuery library and the plugin in the template’s head section in the same way you would with your own scripts. Implementation also calls for plugin-specific measures, which are described in greater detail in connection with each plugin.

Available plugins:

* [[Highlighting map areas]]
* [[Listing locations dealing with the same subject matters]]