Use templates to define the layout and content of pages displayed to users at the level of library, collection or individual shelf. If you define a template for an entire collection – or all of the library’s collections – you need not create a template for each shelf. If required, you may nevertheless create a unique template for a collection or shelf, which is used only for that particular location. If the library has several checkout counters, and each has its own location code, you can also define templates for them – either individually or as a group.

Templates may contain HTML and JavaScript code, as well as Location Service tags, which give access to the information retrieved from the database. Since the layout of templates is defined in CSS style sheets, changes can be made easily and flexibly.

### 1. Compulsory templates

The service needs five templates for each of the added languages to display all the location information. Compulsory templates ensure the service can display the pages under every circumstance. If any of the templates are missing, the service returns an empty page for a location that uses the template. Table 1 displays the compulsory templates.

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

In addition to the compulsory templates, the service may also contain other templates used to override the specifications in the compulsory ones. Compulsory templates are used if no other templates have been defined for a specific location. Templates can be defined for a specific library, collection or shelf. You can also create templates that are not bound to a specific location and include them in other templates. Table 2 lists the types of templates and their scope. It does not include the compulsory templates, which are listed in Table 1.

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

The **Include collection code** checkbox at the top of the **Add template** view in Figure 4 is related to the **Collection code** field in the collection information. If you select the checkbox, the Collection code defined in collection- and shelf-level templates will be added to the name of the template, allowing for unique templates to be defined for locations with the same signum. The Collection code is displayed after the name of the template, formed by the location codes of the library, collection and shelf selected in the **Template** field. If no Collection code is associated with the selected location, this checkbox has no impact on the name of the template. If the library’s collections have no overlapping signums, there is no need to use the **Include collection** code setting.

**Example:** Library L has two collections, e.g., a textbook collection and a general collection, which contain overlapping signums, such as L001. However, a shelf-level template needs to be created for each collection so that information specific to either of the two collections can be included in the template. The code of the textbook collection, “texcol”, and that of the general collection, “gencol”, have been entered in the **Collection code** field of each collection. When creating shelf-level templates, you must select the Include collection code checkbox. This will display the code of the selected collection at the end of the template name. The template will now be used only for shelves in the selected collection. If you do not select the **Include collection code** checkbox, the template will be used for shelves in both the textbook and general collections. This is because the signums of the shelves in both collections are identical, as are the names of the templates if they do not contain the collection code. If a library has collections with overlapping signums, some of the collections can be assigned templates with the Include collection code selected, while using a shared template for the other collections.

#### 2.2 Renaming

To rename a template, select it in the **Templates** menu and click the **Rename** button to the right of the menu. This displays the **Rename template** view, which is otherwise identical to that shown in Figure 4 except for the heading. Use this view to rename the template. Renaming is based on the same principles applied in the creation of a new template.

#### 2.3 Including a template in another template

Templates that are not linked to a specific location can be included in other templates. This means that the content of the included template becomes a part of the other template. Templates included in others may contain Location Service tags and HTML or JavaScript code. The template content will be added to the selected place on the page. To include a template, first select it in the left-hand side **Includes** list, which contains all the templates available for inclusion. The system will add a tag that includes the selected template to the other template.

[[Creating a template that is not bound to a location]].