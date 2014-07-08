### Table of contents

* 1. [Images](Images-and-Maps#1-images)
* 2. [Maps](Images-and-Maps#2-maps)
  * 2.1 [Google Maps](Images-and-Maps#21-google-maps)
  * 2.2 [Drawing colour and opacity](Images-and-Maps#22-drawing-colour-and-opacity)
* 3. [Map and image updates](Images-and-Maps#3-map-and-image-updates)
* 4. [Select map/image menu](Images-and-Maps#4-select-mapimage-menu)

Images and maps are primarily displayed in connection with [[location|Locations]] information and they can be linked to all [[locations|Locations]] in the service. However, for linking to be possible, maps and images must first be added to the service. Images and maps added to the service can also be handled using normal HTML conventions, that is, by adding to the template an img tag pointing to the image or map. Maps are [[language|Languages]]-specific while images are not.

**Supported file formats include JPG, PNG, GIF and BMP.**

### 1. Images

Images can be added as links or by uploading the files to Location Service. The service verifies that the added links work, and displays a notification of any invalid links. Supported file formats include JPG, PNG, GIF and BMP. Each image must be supplied with a description, the URL address of the image or its location on the workstation. The text entered in the Description field will only be displayed in the menus of the maintenance interface.

![](https://wiki.helsinki.fi/download/attachments/85502533/images_1.png?version=1&modificationDate=1332595244867&api=v2)

_Figure 1. Adding a new image._

Deleting images uploaded to the server removes the files permanently. Only images that are not used for any location can be deleted from the server.

### 2. Maps

Maps are language-specific while images are not. When adding maps to the service, a separate map version must be added for each language.

Maps can be added as links or by uploading the files to Location Service. The service verifies that the added links work, and displays a notification of any invalid links. Supported file formats include JPG, PNG, GIF and BMP. Each map must be supplied with a description, the URL address of the image or the location of the file on the workstation. The text entered in the Description field will only be displayed in the menus of the maintenance interface.

![](https://wiki.helsinki.fi/download/attachments/85502533/maps_3.png?version=1&modificationDate=1332595811271&api=v2)

_Figure 2. Adding a new map._

The difference between maps and images is that maps are language-specific while images are not. When adding maps to the service, a separate map must be added for each language. In addition, all files linked to a particular map must be in the same format. Separate maps are required for each language even if the maps do not include language-specific information. If maps are added as links, different language versions cannot be defined. Such maps are instead displayed in the same way for all languages.

Deleting maps uploaded to the server removes the files permanently. Only maps that are not used for any location can be deleted from the server.

#### 2.1 Google Maps

It is possible to add links to Google Maps in Location Service. [[Read more|Google Maps]] about using Google Maps in Location Service.
Icon

**NB!** When using a Google Map, the Drawing Colour and Opacity settings have no effect on the map’s layout.

#### 2.2 Drawing colour and opacity

The drawing colour specifies the colour used to indicate the map location of a publication. Opacity, in turn, specifies the transparency of the drawing colour.

Drawing colours and opacity can be specified for the [[entire service|Settings#1-drawing-colour-and-opacity-of-maps]] or for individual maps. [[Service-wide settings|Settings#1-drawing-colour-and-opacity-of-maps]] affect all maps, unless otherwise specified for an individual map. You may use non-default settings for an individual map’s drawing colour, opacity value, or both. If you want to change the drawing colour but keep the default opacity, specify the drawing colour in the map settings and leave the opacity field empty. If instead you want to change the opacity of a map, leave the field for the drawing colour empty, as shown in Figure 3.

![](https://wiki.helsinki.fi/download/attachments/85502533/maps_2.png?version=1&modificationDate=1332594813701&api=v2)

_Figure 3. Modifying the opacity of an individual map while keeping the default drawing colour intact._

The drawing colour and opacity of maps are defined on the Settings and Maps pages. The Settings page is used for default service settings, and the Maps page for settings related to individual maps.

You can use the graphic colour selector in Figure 4, displayed by clicking on the **Drawing color** field, to help you specify colours. The selector automatically enters a hexadecimal character equivalent to the selected colour in the **Drawing color** field.

![](https://wiki.helsinki.fi/download/attachments/85502533/maps_1.png?version=2&modificationDate=1332594525902&api=v2)

_Figure 4. Graphic colour selector._

The drawing colour is indicated as a hexadecimal character and the opacity as an integer between 0 and 255, with 0 standing for full transparency and 255 for full opacity.

### 3. Map and image updates

**NB!** All the image files linked to a particular map must be in the same format.

It is also possible to update image- and map-related files after the images and maps have been linked to locations. File updates have no impact on map-related location information. In other words, you can update a map template without having to re-enter all the related locations.

When uploading maps to the service for the first time, an individual image file must be uploaded for each language created in the service. During updates, you can update all the files or only a few at a time. What this means in practice is that you can update a map template linked to a specific language without having to upload map templates for all the other languages. However, all the image files linked to a particular map must be in the same format. You can easily determine the file format of previously uploaded image files by navigating to the **Map** field in the **Edit Map** view. The field displays the full file name, including the file extension.

### 4. Select map/image menu

The **Select map/image** menu on the page for adding images and maps should normally be empty. The menu lists all the image files that have been transferred by FTP to the server but have not yet been added to the service. To use this feature, an FTP connection, reserved for exceptionally large file transfers, must be set up to the server. Normally, images and maps are uploaded to the service one at a time using the addition page.

To use this feature, contact the system administrator of the service host.