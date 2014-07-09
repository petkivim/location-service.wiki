### Maintenance Interface

The information in Location Service is kept up to date with the maintenance interface, which offers all the functionality required for these tasks. The maintenance interface consists of the following sections: Locations, Images and Maps, Languages, Templates, Subject Matters, Settings and Account. The functions of each section are briefly described in Table 1.

<table>
          <tbody>
            <tr>
              <th>
                <p>Section</p>
              </th>
              <th>
                <p>Functions</p>
              </th>
            </tr>
            <tr>
              <td>
[[Locations]]
              </td>
              <td>
                <p>Add, edit and delete information related to libraries, collections and shelves.</p>
              </td>
            </tr>
            <tr>
              <td>
 [[Images and Maps]]
              </td>
              <td>
                <p>Add, edit and delete information related to images and maps.</p>
              </td>
            </tr>
            <tr>
              <td>
[[Languages]]
              </td>
              <td>
                <p>Add, edit and delete information related to languages.</p>
              </td>
            </tr>
            <tr>
              <td>
[[Templates]]
              </td>
              <td>
                <p>Add, edit and delete templates, style sheets and scripts.</p>
              </td>
            </tr>
            <tr>
              <td>
[[Subject Matters]]
              </td>
              <td>
                <p>Add, edit and delete information related to subject matters.</p>
              </td>
            </tr>
            <tr>
              <td>
[[Statistics]]
              </td>
              <td>
                <p>Usage statistics.</p>
              </td>
            </tr>
            <tr>
              <td>[[Settings]]
              </td>
              <td>
                <p>Edit service settings.</p>
              </td>
            </tr>
            <tr>
              <td>
[[Account]]
              </td>
              <td>
                <p>View and update user ID information, such as passwords.</p>
              </td>
            </tr>
            <tr>
              <td>
[[Users]]
              </td>
              <td>
                <p>Add, edit and delete information related to users. <b>NB!</b> Restricted to ADMIN and LOCAL_ADMIN users.</p>
              </td>
            </tr>
            <tr>
              <td>
[[Owners]]
              </td>
              <td>
                <p>Add, edit and delete information related to owners. <b>NB!</b> Restricted to ADMIN users.</p>
              </td>
            </tr>
          </tbody>
        </table>
_Table 1. Functions in the sections of the maintenance interface._

### Solr Index

The Solr index stores information about [[locations|Locations]], [[languages|Languages]] and [[owners|Owners]]. The index is updated automatically when new data is entered or existing data is modified through the maintenance interface or the admin module's REST API. The index can also be regenerated which means that all the existing information is deleted and all the data is reindexed. The regeneration can be done by document type (maintenance interface, REST API) or by regenerating the whole index at once (REST API).

* [[Locations|Locations#7-reindexing-locations]]
* [[Languages|Languages#reindexing-languages]]

Only users that belong to ADMIN group can regenerate indexes. When regenerating indexes, data of all the organizations will be reindexed, not only the data of the current organization of the admin user who runs the operation. Regenerating the indexes of a single organization is not currently supported.