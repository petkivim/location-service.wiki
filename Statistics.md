### Table of contents

* 1. [Search form](Statistics#1-search-form)
* 2. [Search results](Statistics#2-search-results)

The Statistics section offers simple statistical data about the number of individual users and searches carried out in the service within a specified period. The results can be grouped at a daily, monthly or yearly level. If you need more detailed statistics about Location Service and its use, you may find  [Google Analytics](http://www.google.com/analytics/) a useful service.

### 1. Search form

![](https://wiki.helsinki.fi/download/attachments/94571990/statistics_1.png?version=1&modificationDate=1350130118269&api=v2)

_Figure 1. Statistics search form._

Use the fields listed in Table 1 to restrict searches on the statistics search form.

<table>
          <tbody>
            <tr>
              <th>
                <p>Field</p>
              </th>
              <th>
                <p>Description</p>
              </th>
            </tr>
            <tr>
              <td>
                <p>Interface</p>
              </td>
              <td>
                <p>The interface accepted for searches. UI = user interface only, Exporter = Exporter interface only, Both = UI + Exporter.
              </td>
            </tr>
            <tr>
              <td>
                <p>Period</p>
              </td>
              <td>
                <p>The period for which statistical data are sought. If both the start and end date fields are empty, the service goes through all the statistics. If only the start date is empty, the service goes through all the statistics up to the end date. If the end date is empty, the service goes through all statistics after the start date. Events occurring on the start and end date are included in the statistics. In other words, when searching for statistics for October 2012, choose 1 October 2012 and 31 October 2012 as the start and end dates.</p>
              </td>
            </tr>
            <tr>
              <td>
                <p>Group by</p>
              </td>
              <td>
                <p>The level used for grouping results: Day, Month, Year.</p>
              </td>
            </tr>
            <tr>
              <td>
                <p>Order</p>
              </td>
              <td>
                <p>Indicates whether the results are displayed in ascending or descending order in the Day/Month/Year column. Ascending = oldest first, Descending = newest first.</p>
              </td>
            </tr>
            <tr>
              <td>
                <p>Output</p>
              </td>
              <td>
                <p>Indicates whether the search results are displayed on screen or written in a text file. The text file can be saved on the workstation’s hard drive and opened in Excel for further editing or processing.</p>
              </td>
            </tr>
          </tbody>
        </table>
_Table 1. Fields in the search form._

### 2. Search results

Irrespective of the restrictions defined, the search results are always displayed in three columns.

<table>
          <tbody>
            <tr>
              <th>
                <p>Column</p>
              </th>
              <th>
                <p>Description</p>
              </th>
            </tr>
            <tr>
              <td>
                <p>Day/Month/Year</p>
              </td>
              <td>
                <p>Displays the date, month or year that the figures in the row relate to.</p>
              </td>
            </tr>
            <tr>
              <td>
                <p>Searches</p>
              </td>
              <td>
                <p>The number of searches, that is, the number of times the interface indicated by the Interface parameter was called in the period defined.</p>
              </td>
            </tr>
            <tr>
              <td>
                <p>Users</p>
              </td>
              <td>
                <p>The number of IP addresses which called the interface indicated by the Interface parameter in the period defined.</p>
              </td>
            </tr>
          </tbody>
        </table>
_Table 2. Columns for search results._