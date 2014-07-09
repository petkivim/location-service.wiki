### Table of contents

* 1. [Basic information](Locations#1-basic-information)
* 1.1 [Letter ranges](Locations#11-letter-ranges)
* 2. [Libraries](Locations#2-libraries)
* 3. [Collections](Locations#3-collections)
  * 3.1 [Match beginning setting](Locations#31-match-beginning-setting)
  * 3.2 [Collection code setting](Locations#32-collection-code-setting)
* 4. [Shelves](Locations#4-shelves)
* 5. [Indicating libraries, collections and shelves on the map](Locations#5-indicating-libraries-collections-and-shelves-on-the-map)
  * 5.1 [Angle setting](Locations#51-angle-setting)
  * 5.2 [Google Maps](Locations#52-google-maps)
    * 5.2.1 [Storing](Locations#521-storing)
    * 5.2.2 [Linking](Locations#522-linking)
* 6. [Deleting locations](Locations#6-deleting-locations)
* 7. [Reindexing locations](Locations#7-reindexing-locations)
* 8. [Searching Locations](Locations#8-searching-locations)

The Locations section includes information about all the locations (libraries, collections and shelves) stored in the system. The information is arranged hierarchically, with libraries at the lowest level, collections at the middle level and shelves at the top level. This means you must first enter library-level information before moving on to collections and finally to shelves. However, shelf-level precision may not be needed for all locations; library- and collection-level information may suffice for some locations.

### 1. Basic information

Location details vary slightly depending on the level at which information is entered, but some of the basic information is always the same. Some of the details must be defined for individual [[languages|Languages]], while others remain the same irrespective of the language used. Table 1 describes the basic information common to all levels as well as the [[language|Languages]]-specificity of information.

<table>
          <tbody>
            <tr>
              <th>
                <p>Field</p>
              </th>
              <th>
                <p>Description</p>
              </th>
              <th>
                <p>Language-specific</p>
              </th>
              <th>
                <p>Required</p>
              </th>
            </tr>
            <tr>
              <td>
                <p>Location code</p>
              </td>
              <td>
                <p>The location code used in the library system.</p>
              </td>
              <td>
                <p>No</p>
              </td>
              <td>
                <p>On the shelf-level</p>
              </td>
            </tr>
            <tr>
              <td>
                <p>Name</p>
              </td>
              <td>
                <p>The name of the location. This is only displayed in the menus of the maintenance application.</p>
              </td>
              <td>
                <p>No</p>
              </td>
              <td>
                <p>Yes</p>
              </td>
            </tr>
            <tr>
              <td>
                <p>Description</p>
              </td>
              <td>
                <p>A description of the location or other related information.</p>
              </td>
              <td>
                <p>Yes</p>
              </td>
              <td>
                <p>No</p>
              </td>
            </tr>
            <tr>
              <td>
                <p>Note</p>
              </td>
              <td>
                <p>Free-form comment regarding the location.</p>
              </td>
              <td>
                <p>Yes</p>
              </td>
              <td>
                <p>No</p>
              </td>
            </tr>
            <tr>
              <td>
                <p>Floor</p>
              </td>
              <td>
                <p>The physical floor location.</p>
              </td>
              <td>
                <p>No</p>
              </td>
              <td>
                <p>No</p>
              </td>
            </tr>
            <tr>
              <td>
                <p>Staff note 1</p>
              </td>
              <td>
                <p>A comment intended for staff. It is visible during XML transfers but not on templates. </p>
              </td>
              <td>
                <p>No</p>
              </td>
              <td>
                <p>No</p>
              </td>
            </tr>
            <tr>
              <td>
                <p>Staff note 2</p>
              </td>
              <td>
                <p>A comment intended for staff. It is visible during XML transfers but not on templates.</p>
              </td>
              <td>
                <p>No</p>
              </td>
              <td>
                <p>No</p>
              </td>
            </tr>
            <tr>
              <td>
[[Image|Images and Maps]]
              </td>
              <td>
                <p>A location-related image chosen from the images stored in the system.</p>
              </td>
              <td>
                <p>No</p>
              </td>
              <td>
                <p>No</p>
              </td>
            </tr>
            <tr>
              <td>
              [[Map|Images and Maps]]
              </td>
              <td>
                <p>The map used to display the location. </p>
              </td>
              <td>
                <p>Yes</p>
              </td>
              <td>
                <p>No</p>
              </td>
            </tr>
          </tbody>
        </table>
_Table 1. Basic information common to all levels._

_"The Staff note 1 and 2 fields are used for staff comments. They are not available in [[templates|Templates]]. However, the content of the fields can be displayed by performing a search in the [[Exporter interface|Exporter Interface]], which means the comments are ultimately available to everyone. The search interface also makes it possible for these fields to be searched."_

#### 1.1 Letter ranges

It's possible to use letter ranges in the location code field. This means that a single location object is needed for all the locations which signum is inside the given letter range. For example, all the shelves belonging to the same collection which location code is starting with letter A to D can be stored as a single location.

Letter ranges are defined in the Location code field by placing beginning and ending points inside square brackets separated by a dash.

```
Syntax:
Location code: [begin]-[end]
 
Example 1
Letter range: A-I
Location code: [A]-[I]
 
Example 2
Letter range: Tek-Uus
Location code: [Tek]-[Uus]
 
Example 3
Letter range: 0001-0010
Location code: [0001]-[0010]
```

Beginning and ending points can contain one or more characters, also numbers. However, letter ranges are always compared as strings which means that for example leading zeros effect on the result.

**NB!** Case and accents are ignored, which means that for example a, A, à, â and ã are interpreted as the same character. However, ignoring accents doesn't apply to Nordic characters ä, Ä, ö, Ö, å and Å. 

Custom [[templates|Templates]] can be created for locations based on letter ranges, just as for any other locations.

**NB!** Match beginning setting must not be used together with letter ranges as it will result in erroneous search results.

### 2. Libraries

Library-level information consists of the basic information given in Table 1.

### 3. Collections

Collection-level information consists of the basic information in Table 1 as well as some additional information, given in Table 2.

<table>
          <tbody>
            <tr>
              <th>
                <p>Field</p>
              </th>
              <th>
                <p>Description</p>
              </th>
              <th>
                <p>Language-specific</p>
              </th>
              <th>
                <p>Required</p>
              </th>
            </tr>
            <tr>
              <td>
                <p>Match beginning</p>
              </td>
              <td>
                <p>Select the checkbox if the location of the collection’s shelves is determined by a string at the beginning of the location information. Leave the checkbox unselected if the location information is used in its entirety. <strong>See</strong> 3.1 Match beginning setting.</p>
              </td>
              <td>
                <p>No</p>
              </td>
              <td>
                <p>No</p>
              </td>
            </tr>
            <tr>
              <td>
                <p>Collection code</p>
              </td>
              <td>
                <p>If you wish to enter several collections or shelves with the same signum into Location Service, but still wish to distinguish between them, enter the collection code used in the library system in this field. The signum is usually stored in the 852 $h subfield and the collection code in the 852 $b subfield of the holdings record. <strong>See</strong> 3.2 Collection code setting.</p>
              </td>
              <td>
                <p>No</p>
              </td>
              <td>
                <p>No</p>
              </td>
            </tr>
            <tr>
              <td>
                <p>Shelf number</p>
              </td>
              <td>
                <p>The number of the shelf housing the collection. If the shelf number cannot be found in the Location code field, it can be entered in this field.</p>
              </td>
              <td>
                <p>No</p>
              </td>
              <td>
                <p>No</p>
              </td>
            </tr>
            <tr>
              <td>
[[Subject matters|Subject Matters]]
              </td>
              <td>
                Subject matters related to the shelf. All the available subject matters entered for different languages are grouped by language and displayed in the left-hand list in the subject matters menu. Click on a subject matter to select it. The selected subject matters are displayed on the right-hand side of the menu. Click on a subject matter to remove it from the list. Selecting a subject matter moves it from the left side to the right, and unselecting it moves it in the opposite direction.
              </td>
              <td>
                <p>Yes</p>
              </td>
              <td>
                <p>No</p>
              </td>
            </tr>
          </tbody>
        </table>
_Table 2. Information related to collections._

#### 3.1 Match beginning setting

This setting is only used if the location is determined by the initial letter of the shelf code or a string at the beginning of the code.

**Example:** Library L has a collection called journals in which publications are ordered based on their name. In the collection catalogue, the location of publications belonging to this collection is expressed in the form “L journals Science”, “L journals PC World”, and so on. To avoid having to separately enter each of the publications belonging to the collection, select Match beginning in the collection settings and add each letter in the alphabet as a shelf in the collection. As a result, the collection now includes shelves A, B, C, D ... Ä, Ö. The Match beginning setting means that Location Service only uses the initial letter of publications to locate them.

In this example, it is also possible to enter each letter of the alphabet as an independent shelf in the journals collection, as well as the location of the most popular journals in greater detail. For example, Science magazine could be entered as a shelf of its own, in which case the service would display the exact location of the journal to the user. The locations of all other journals beginning with the letter ‘S’ would instead be displayed at the level of the letter ‘S’. This may also be useful if the locations of several publications begin in the same way but end differently. For example, the journals collection could contain several publications by the City of Helsinki, all of whose locations begin with the string “City of Helsinki”. If a “City of Helsinki” shelf were added to the journals collection, the shelf information would be displayed for all of the collection’s locations beginning with the string. The locations of all other journals beginning with the letter ‘C’ would instead be displayed at the level of the letter ‘C’.

**NB!** This setting should not be used unnecessarily because it may result in unwanted results when searching for locations.

#### 3.2 Collection code setting

Collections and their shelves usually have different signums, enabling Location Service to differentiate between them. Sometimes, however, the signums may be the same, in which case Location Service requires additional information to identify locations. If the same signum is used for more than one library collection, an identifying code can be assigned to a collection and entered in the Collection code field.

**Example:** Library L has a general collection and a collection for reference books, both of which have been assigned the same shelf codes. The signums of the collections’ publications consist of the library ID (‘L’) and the shelf class (e.g., 001, 002, 003). In other words, the signums in both collections follow the format L 001, L 002, L 003, and so on. If the user requests the location of shelf L 001, Location Service has no way of knowing whether the user means shelf 001 in the general collection or the reference book collection.

In such cases, the unique ID assigned to the collection in the library system can be entered in the Collection code field. The collection ID that helps Location Service identify the appropriate collection is passed to it in the link to the service. For example, the collection code of the reference book collection could be “refcol” and that of the general collection “gencol”. The library system’s collection codes usually include a title text, which is displayed instead of the actual collection code in OPAC. The collection code is stored in subfield “b” and the signum in subfield “h” of the holdings record.

```
852 $brefcol $hL 001

852 $bylecol $hL 001
```

**NB!** The Collection code setting should be used only if the same signum has been assigned to more than one library collection.

_"When collections and their shelves have the same signum, certain features must be taken into account regarding templates. Locations with the same signum may use the same templates, or individual templates can be created for them. If you decide to create individual templates, use the Include collection code setting, which adds the appropriate collection code to the name of the template."_

**Example:** Library L has a collection that forms a logical entity but which the library system considers to be made up of two separate collections, each with its own code (e.g., cola and colb). The signums of the collections’ shelves are identical, and the volumes are physically located in the same shelves. The reason for the volumes being placed in different collections in the library system is that they have different loan periods. If the collections are to be handled as a single logical entity featuring the same templates, you must create a single collection in Location Service and link the shelves of both collections to it. Leave the Collection code field empty to ensure the location is determined solely based on the signum.

### 4. Shelves

Shelf-level information includes the basic information in Table 1, as well as the information in Table 2, except for the Match beginning and Collection code settings.

### 5. Indicating libraries, collections and shelves on the map

Begin to map locations by first selecting a map in the **Map** menu. This displays the **Add/edit areas** button under the menu, as shown in the figure. If you select a different map, any areas selected on the previous map will be erased.

![](https://wiki.helsinki.fi/download/attachments/85502515/add_areas_1.png?version=1&modificationDate=1332586294088&api=v2)

_Figure 1. Add/edit areas button._

Areas are selected in a popup window displayed by clicking the **Add/edit areas** button.

<a href="https://wiki.helsinki.fi/download/attachments/85502515/add_areas_2.png?version=1&modificationDate=1332586410770&api=v2"><img src="https://wiki.helsinki.fi/download/attachments/85502515/add_areas_2.png?version=1&modificationDate=1332586410770&api=v2" width="444px" height="332px" /></a>

_Figure 2. Add/edit areas window._

To indicate the map location of the library, collection and shelf, move the cursor over the map and mark the area by left-clicking its upper and lower corner (two clicks per area; the areas are rectangular). This fills the selected area with the colour defined in the settings. The point selected with the first click is marked with a pin icon to make it easier to select the other point on the map. Additional areas are selected by repeating these actions, that is, by left-clicking the upper and lower corner.

The selected area is also displayed in the Areas box on the left side of the window. To remove a selected area from the box, left-click on its name. The active selection is marked on the map with a green arrow to help you match the names in the box with the areas marked on the map.

#### 5.1 Angle setting

The areas marked on the map are either horizontal or vertical by default. They can be rotated using the Angle setting displayed under the area name in the Areas box. Use the Angle setting to define an angle for rotating the area around its centre. This also makes it easy to select shelves that are marked obliquely on the map. The map is automatically updated every time the value of the Angle setting is changed. The default setting is 0, which means the area is drawn exactly as marked on the map. In practice, you first select the area on the map and only then define the angle of rotation.

#### 5.2 Google Maps

Google Maps can be used in Location Service either by storing them in the service or by linking to their address.

##### 5.2.1 Storing

To add a Google Map to Location Service, save the map link in the Images and Maps section. Unlike in other maps stored in Location Service, you cannot add freely selected areas in Location Service to Google Maps. Because of this, the **Add/edit areas** button is not available when working with Google Maps. [[Read more|Google Maps]] about using Google Maps in Location Service.

##### 5.2.2 Linking

Instead of storing the map in Location Service or the Google Maps service, you can also use it by adding a $GOOGLE_MAP tag to [[templates|Templates]]. The address of the map location is passed as a tag parameter, which means the displayed map is not selected on the basis of location information, as usual, but by the $GOOGLE_MAP tag added to the [[template|Templates]] used by the location. A map linked to Location Service in this way can be edited in the same way as any other map stored in the service. You can also use parameters to define a zoom level for the map, the language of the Google Maps user interface and the addition of a link to the Google Maps service.

### 6. Deleting locations

To delete a location, navigate to the Locations page and click the **Delete** button on the right to delete the selected location. Any other locations linked to the deleted location will also be deleted. For example, deleting a library will also delete any collections and shelves linked to it.

**Any other locations linked to the deleted location will also be deleted. For example, deleting a library will also delete any collections and shelves linked to it.**

### 7. Reindexing Locations

Locations index in Solr can be regenerated by adding **index=true** URL parameter to the URL of the Locations section.

```
http://localhost:8080/admin/locations.htm?index=true
```

**NB!** Only users that belong to ADMIN group can regenerate indexes. When regenerating indexes, data of all the organizations will be reindexed, not only the data of the current organization of the admin user who runs the operation.

### 8. Searching Locations

It's possible to search locations using the search form located on top of the Locations page. It's possible to search by the following criterias: name, call number, location code and collection code.

![](https://wiki.helsinki.fi/download/attachments/125051931/search.png?version=1&modificationDate=1385383217891&api=v2)

_Figure 3. Locations search form._

The results list contains always call number and type of the location (library / collection / shelf) despite of the criteria that was used for searching.