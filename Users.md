The Location Service has three user groups:
* USER
* LOCAL_ADMIN
* ADMIN.

The Users section is restricted to ADMIN and LOCAL_ADMIN users only. ADMIN users can add, edit and delete information related to all the users in the system. LOCAL_ADMIN users can add, edit and delete information related to users of their own organization. 

![](https://wiki.helsinki.fi/download/attachments/125052732/users1.png?version=2&modificationDate=1385453398007&api=v2)

_Figure 1. Users section._

Table 1 describes the basic information related to users.

<table>
          <tbody>
            <tr>
              <th>Field</th>
              <th>Description</th>
              <th>Required</th>
            </tr>
            <tr>
              <td>User group</td>
              <td>User group. NB!</td>
              <td>Yes</td>
            </tr>
            <tr>
              <td>Owner</td>
              <td>Owner object that represents the organization of the user.</td>
              <td>Kyllä</td>
            </tr>
            <tr>
              <td>First name</td>
              <td>Etunimi</td>
              <td>Kyllä</td>
            </tr>
            <tr>
              <td>Last name</td>
              <td>Sukunimi</td>
              <td>Kyllä</td>
            </tr>
            <tr>
              <td>Username</td>
              <td>Käyttäjätunnus palveluun kirjautumista varten. Tunnuksen on oltava uniikki, eikä sitä voi vaihtaa enää luonnin jälkeen.</td>
              <td>Kyllä</td>
            </tr>
            <tr>
              <td colspan="1">Password</td>
              <td colspan="1">Salasana. Vähimmäispituus 5 merkkiä.</td>
              <td colspan="1">Kyllä</td>
            </tr>
            <tr>
              <td colspan="1">Password again</td>
              <td colspan="1">Salasana toistamiseen.</td>
              <td colspan="1">Kyllä</td>
            </tr>
            <tr>
              <td colspan="1">Organization</td>
              <td colspan="1">Organisaation nimi</td>
              <td colspan="1">Kyllä</td>
            </tr>
            <tr>
              <td colspan="1">Email</td>
              <td colspan="1">Sähköpostiosoite</td>
              <td colspan="1">Kyllä</td>
            </tr>
          </tbody>
        </table>
_Table 1. Basic information related to users._