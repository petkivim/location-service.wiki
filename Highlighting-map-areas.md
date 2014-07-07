**Plugin use is at your own risk. The plugin creators are not responsible for plugin operations in different web browsers and browser versions.**

### 1. Basic information

The plugin highlights map locations by displaying the icon specified in the settings over the locations. Icons can be defined to blink X times over the location and then to either disappear or remain in place. You can define the number of blinks, the blink speed, the icon used, the minimum and maximum sizes of the highlighted areas, as well as the icon’s permanent display.

Table 1 presents the basic plugin information.

 <table>
          <tbody>
            <tr>
              <td>
                <p>
                  <strong>Name</strong>
                </p>
              </td>
              <td>
                <p>animate-areas.js</p>
              </td>
            </tr>
            <tr>
              <td>
                <p>
                  <strong>Version</strong>
                </p>
              </td>
              <td>
                <p>1.0</p>
              </td>
            </tr>
            <tr>
              <td>
                <p>
                  <strong>Date</strong>
                </p>
              </td>
              <td>
                <p>4.11.2012</p>
              </td>
            </tr>
            <tr>
              <td>
                <p>
                  <strong>Description</strong>
                </p>
              </td>
              <td>
                <p>Highlights map locations by displaying the icon specified in the settings over the locations.</p>
              </td>
            </tr>
            <tr>
              <td>
                <p>
                  <strong>Note</strong>
                </p>
              </td>
              <td>
                <p> </p>
              </td>
            </tr>
            <tr>
              <td>
                <p>
                  <strong>Author</strong>
                </p>
              </td>
              <td>
                <p>Petteri Kivimäki (The National Library of Finland)</p>
              </td>
            </tr>
          </tbody>
        </table>
_Table 1. Basic plugin information._

Table 2 presents the plugin settings that can be edited during initialisation.

<table>
          <tbody>
            <tr>
              <th>
                <p>Setting</p>
              </th>
              <th>
                <p>Description</p>
              </th>
              <th>
                <p>Default</p>
              </th>
              <th>
                <p>Type</p>
              </th>
              <th>
                <p>Required</p>
              </th>
            </tr>
            <tr>
              <td>
                <p>level</p>
              </td>
              <td>
                <p>Indicates whether the highlighting applies to maps of libraries, collections or shelves (no value = all). The plugin has no impact on Google Maps.</p>
              </td>
              <td>
                <p>all</p>
              </td>
              <td>
                <p>string</p>
              </td>
              <td>
                <p>no</p>
              </td>
            </tr>
            <tr>
              <td>
                <p>animate</p>
              </td>
              <td>
                <p>Indicates whether icons blink over the areas.</p>
              </td>
              <td>
                <p>true</p>
              </td>
              <td>
                <p>boolean</p>
              </td>
              <td>
                <p>no</p>
              </td>
            </tr>
            <tr>
              <td>
                <p>delay</p>
              </td>
              <td>
                <p>The time between blinks (in milliseconds) when the value of <em>animate</em> is <em>true</em>.</p>
              </td>
              <td>
                <p>200</p>
              </td>
              <td>
                <p>integer</p>
              </td>
              <td>
                <p>no</p>
              </td>
            </tr>
            <tr>
              <td>
                <p>repeatCount</p>
              </td>
              <td>Indicates the number of blinks when the value of <em>animate</em> is <em>true</em>.</td>
              <td>
                <p>2</p>
              </td>
              <td>
                <p>integer</p>
              </td>
              <td>
                <p>no</p>
              </td>
            </tr>
            <tr>
              <td>
                <p>leaveIconVisible</p>
              </td>
              <td>Indicates whether the icon remains visible on the map after the number of blinks defined in <em>repeatCount</em>.</td>
              <td>
                <p>false</p>
              </td>
              <td>
                <p>boolean</p>
              </td>
              <td>
                <p>no</p>
              </td>
            </tr>
            <tr>
              <td>
                <p>icon</p>
              </td>
              <td>
                <p>Location Services offers five icons to choose from: <a href="https://raw.githubusercontent.com/petkivim/location-service/master/src/endpoint/src/main/webapp/icons/arrow_red.png">arrow_red</a>, <a href="https://raw.githubusercontent.com/petkivim/location-service/master/src/endpoint/src/main/webapp/icons/arrow_yellow.png">arrow_yellow</a>, <a href="https://raw.githubusercontent.com/petkivim/location-service/master/src/endpoint/src/main/webapp/icons/arrow_orange.png">arrow_orange</a>, <a href="https://raw.githubusercontent.com/petkivim/location-service/master/src/endpoint/src/main/webapp/icons/arrow_green.png">arrow_green</a>, <a href="https://raw.githubusercontent.com/petkivim/location-service/master/src/endpoint/src/main/webapp/icons/marker.png">marker</a>. These are displayed in Table 3.</p>
              </td>
              <td>
                <p>marker</p>
              </td>
              <td>
                <p>string</p>
              </td>
              <td>
                <p>no</p>
              </td>
            </tr>
            <tr>
              <td>
                <p>iconPath</p>
              </td>
              <td>
                <p>You may also use an image file uploaded to Location Service. Images are loaded through the [[Images and Maps]] section. If you use an uploaded image, enter its location in the following format: owners/FI-TEST/images/icon.png, and replace FI-TEST with the ISIL identifier of your library. Do not specify the <em>icon</em> setting when using an uploaded icon.</p>
              </td>
              <td>
                <p> </p>
              </td>
              <td>
                <p>string</p>
              </td>
              <td>
                <p>no</p>
              </td>
            </tr>
            <tr>
              <td>
                <p>iconWidth</p>
              </td>
              <td>
                <p>The width of the icon in pixels. You need this setting only if you use an uploaded icon that is not 32 pixels wide or if you want to change the size of an icon provided with the plugin.</p>
              </td>
              <td>
                <p>32</p>
              </td>
              <td>
                <p>integer</p>
              </td>
              <td>
                <p>no</p>
              </td>
            </tr>
            <tr>
              <td>
                <p>iconHeight</p>
              </td>
              <td>
                <p>The height of the icon in pixels. You need this setting only if you use an uploaded icon that is not 32 pixels high or if you want to change the size of an icon provided with the plugin.</p>
              </td>
              <td>
                <p>32</p>
              </td>
              <td>
                <p>integer</p>
              </td>
              <td>
                <p>no</p>
              </td>
            </tr>
            <tr>
              <td>
                <p>maxArea</p>
              </td>
              <td>
                <p>The maximum size of highlighted areas. If the area is larger than the value defined in this setting, no icon will be displayed over the area. A value of 0 means that no maximum size has been defined. The size of the area is calculated by multiplying width by height.</p>
              </td>
              <td>
                <p>0</p>
              </td>
              <td>
                <p>integer</p>
              </td>
              <td>
                <p>no</p>
              </td>
            </tr>
            <tr>
              <td>
                <p>minArea</p>
              </td>
              <td>
                <p>The minimum size of highlighted areas. If the area is smaller than the value defined in this setting, no icon will be displayed over the area. A value of 0 means that no minimum size has been defined. The size of the area is calculated by multiplying width by height.</p>
              </td>
              <td>
                <p>0</p>
              </td>
              <td>
                <p>integer</p>
              </td>
              <td>
                <p>no</p>
              </td>
            </tr>
          </tbody>
        </table>
_Table 2. Plugin settings._

 <table>
          <tbody>
            <tr>
              <th>
                <p>Code</p>
              </th>
              <th>
                <p>Icon</p>
              </th>
              <th>
                <p>Size in pixels</p>
              </th>
            </tr>
            <tr>
              <td>
                <p>arrow_red</p>
              </td>
              <td>
<img src="https://raw.githubusercontent.com/petkivim/location-service/master/src/endpoint/src/main/webapp/icons/arrow_red.png" />
              </td>
              <td>
                <p>32x32</p>
              </td>
            </tr>
            <tr>
              <td>
                <p>arrow_yellow</p>
              </td>
              <td>
<img src="https://raw.githubusercontent.com/petkivim/location-service/master/src/endpoint/src/main/webapp/icons/arrow_yellow.png" />
              </td>
              <td>
                <p>32x32</p>
              </td>
            </tr>
            <tr>
              <td>
                <p>arrow_orange</p>
              </td>
              <td>
<img src="https://raw.githubusercontent.com/petkivim/location-service/master/src/endpoint/src/main/webapp/icons/arrow_orange.png" />
              </td>
              <td>
                <p>32x32</p>
              </td>
            </tr>
            <tr>
              <td>
                <p>arrow_green</p>
              </td>
              <td>
<img src="https://raw.githubusercontent.com/petkivim/location-service/master/src/endpoint/src/main/webapp/icons/arrow_green.png" />
              </td>
              <td>
                <p>32x32</p>
              </td>
            </tr>
            <tr>
              <td>
                <p>marker</p>
              </td>
              <td>
<img src="https://raw.githubusercontent.com/petkivim/location-service/master/src/endpoint/src/main/webapp/icons/marker.png" />
              </td>
              <td>
                <p>32x32</p>
              </td>
            </tr>
          </tbody>
        </table>
_Table 3. Icons provided with the plugin._

#### 1.1 Initialisation

Initialisation of plugin with default settings:

```
$(window).load( function() {
  $.AnimateAreas();
});
```

Example of plugin initialisation with modified settings:

```
$(window).load( function() {
  $.AnimateAreas({
    'repeatCount' : 3,
    'leaveIconVisible': true,
    'level' : 'shelf'
  });
});
```

Example of plugin initialisation with modified settings when using an uploaded icon of 24x24 pixels in size:

```
$(window).load( function() {
  $.AnimateAreas({
    'repeatCount' : 5,
    'leaveIconVisible' : true,
    'iconPath' : 'owners/FI-TEST/images/icon.png',
    'iconWidth': 24,
    'iconHeight':24
  });
});
```

### 2. Deployment

Plugin use is page-specific, meaning that deployment measures must be repeated in all the templates in which the plugin is to be used.

To deploy a plugin, you must include in the template the jQuery library, the plugin and the plugin initialisation script.

1. Navigate to the **Templates** section in the maintenance interface.
2. Create the initialisation script by entering its name in the **Add new script** field and click **Add**.
  * **NB!** The initialisation script needs to be created only once, if the same plugin settings will be used in all the different templates. In other words, the script can be included in several templates; separate initialisation scripts are not needed for different templates. If you want to use an existing initialisation script, move to step 6.
3. Open the script in the editing view.
4. Copy the following code to the script.

  ```
  $(window).load( function() {
    $.AnimateAreas();
  });
  ```

5. Click **Save & Close**.
6. Choose the language in the **Languages** menu.
7. Open the template in the editing view.
8. In the template’s **head** section, add links to the jQuery library, the plugin and the script you created or edited. **NB! Follow this exact order!**
  * You can easily add links by using the jQuery, Plugins and Scripts sections in the left-hand side menu.
  ```
  <head>
  <script type="text/javascript" src="scripts/jquery-1.7.1.min.js"></script>
  <script type="text/javascript" src="scripts/plugins/animate-areas.js"></script>
  <script type="text/javascript" src="owners/FI-TEST/scripts/areas.js"></script>
  </head>
  ```
9. Click **Save** to save the changes.
10. The plugin has now been added to the template, and it can be tested by searching for a location that uses the template.

### 3. Layout

The layout details of icons used by the plugin can be edited by referencing the values of class attributes in the CSS style sheet. Table 4 describes the values of the icons’ class attributes at different levels. **NB! To change the size of the icon, do not use the CSS style sheet, but the iconWidth and iconHeight plugin settings.**

<table>
          <tbody>
            <tr>
              <th>
                <p>Level</p>
              </th>
              <th>
                <p>Class attribute</p>
              </th>
            </tr>
            <tr>
              <td>
                <p>library</p>
              </td>
              <td>
                <p>marker_library</p>
              </td>
            </tr>
            <tr>
              <td>
                <p>collection</p>
              </td>
              <td>
                <p>marker_collection</p>
              </td>
            </tr>
            <tr>
              <td>
                <p>shelf</p>
              </td>
              <td>
                <p>marker_shelf</p>
              </td>
            </tr>
          </tbody>
        </table>
_Table 4. The values of the icons’ class attributes at different levels._