Location Service offers Exporter interface, which allows the information stored in the service to be used in other online services or information systems. Information searches are based on the HTTP protocol, and the results are returned in XML format.

Search criteria are defined using parameters in the interface search address. The parameters supported by the interface are listed in Table 1.

<table>
          <tbody>
            <tr>
              <th>
                <p>Parameter</p>
              </th>
              <th>Description</th>
              <th>
                <p>Value</p>
              </th>
            </tr>
            <tr>
              <td>
                <p>search</p>
              </td>
              <td>
                <p>Search word. The service does not distinguish between upper-case and lower-case letters.</p>
              </td>
              <td>
                <p>string</p>
              </td>
            </tr>
            <tr>
              <td>
                <p>type</p>
              </td>
              <td>
                <p>Search type. The field in which the search is performed.</p>
              </td>
              <td>
                <p>callno / code / desc / note / subject / staffNote1 / staffNote2 / id / all</p>
              </td>
            </tr>
            <tr>
              <td>
                <p>position</p>
              </td>
              <td>
                <p>The search word’s position in the field. The word may be located at the beginning or end of the field or in the middle of it. Match means the field only contains the string given as the search word. </p>
              </td>
              <td>
                <p>first / last / any / match</p>
              </td>
            </tr>
            <tr>
              <td>
                <p>children</p>
              </td>
              <td>
                <p>Displays the locations, such as library collections and shelves, in the search results.</p>
              </td>
              <td>
                <p>yes / no</p>
              </td>
            </tr>
            <tr>
              <td>
                <p>owner</p>
              </td>
              <td>
                <p>The owner code of the organization that the search targets.</p>
              </td>
              <td>
                <p>string</p>
              </td>
            </tr>
            <tr>
              <td>
                <p>version</p>
              </td>
              <td>
                <p>The version of the interface that's used in the search. Value 1 equals to version 1, which is a database search. Value 2 equals to version 2, which is a Solr search. The default value is 1. Result set returned by the version 1 can contain the same location multiple times, if it contains multiple matches to the condition. Version 2 returns each location only once.</p>
              </td>
              <td>
                <p>1 / 2</p>
              </td>
            </tr>
          </tbody>
        </table>

_Table 1. Parameters supported by the interface._

The search type parameter determines the field in which the search is performed. Table 2 describes the fields targeted by different types of searches.

<table>
          <tbody>
            <tr>
              <th>
                <p>Search type</p>
              </th>
              <th>
                <p>Target</p>
              </th>
            </tr>
            <tr>
              <td>
                <p>callno</p>
              </td>
              <td>
                <p>Call number</p>
              </td>
            </tr>
            <tr>
              <td>
                <p>code</p>
              </td>
              <td>
                <p>Location code</p>
              </td>
            </tr>
            <tr>
              <td>
                <p>desc</p>
              </td>
              <td>
                <p>Description</p>
              </td>
            </tr>
            <tr>
              <td>
                <p>note</p>
              </td>
              <td>
                <p>Note</p>
              </td>
            </tr>
            <tr>
              <td>
                <p>subject</p>
              </td>
              <td>
                <p>Subject matters</p>
              </td>
            </tr>
            <tr>
              <td>
                <p>staffNote1</p>
              </td>
              <td>
                <p>Staff note 1</p>
              </td>
            </tr>
            <tr>
              <td>
                <p>staffNote2</p>
              </td>
              <td>
                <p>Staff note 2</p>
              </td>
            </tr>
            <tr>
              <td colspan="1">shelf</td>
              <td colspan="1">Shelf (only collections and shelves)</td>
            </tr>
            <tr>
              <td colspan="1">floor</td>
              <td colspan="1">Floor</td>
            </tr>
            <tr>
              <td colspan="1">id</td>
              <td colspan="1">Location id</td>
            </tr>
            <tr>
              <td colspan="1">all</td>
              <td colspan="1">Returns all the locations of the library identified by the owner paramater. Search and type parameters are ignored.</td>
            </tr>
          </tbody>
        </table>

_Table 2. Targets of search._

The following URL address illustrates the use of parameters.

```
http://localhost:8080/endpoint/Exporter?owner=TEST&type=callno&children=no&search=sib course 0.11&position=any&version=2
```