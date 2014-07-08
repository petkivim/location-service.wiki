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
              <td>User group: USER, LOCAL_ADMIN, ADMIN. <b>NB!</b> Access is restricted to ADMIN users only. Users created by local admins belong to the USER group.</td>
              <td>Yes</td>
            </tr>
            <tr>
              <td>Owner</td>
              <td>Owner object that represents the organization of the user. <b>NB!</b> Access is restricted to ADMIN users only. Users created by local admins belong to the same organization with the creator.</td>
              <td>Yes</td>
            </tr>
            <tr>
              <td>First name</td>
              <td>First name of the user.</td>
              <td>Yes</td>
            </tr>
            <tr>
              <td>Last name</td>
              <td>Last name of the user.</td>
              <td>Yes</td>
            </tr>
            <tr>
              <td>Username</td>
              <td>Username for logging into maintenance interface. Username must be unique and it cannot be changed once the user has been created.</td>
              <td>Yes</td>
            </tr>
            <tr>
              <td colspan="1">Password</td>
              <td colspan="1">Password. Minimum length is 5 characters.</td>
              <td colspan="1">Yes</td>
            </tr>
            <tr>
              <td colspan="1">Password again</td>
              <td colspan="1">Password confirmation.</td>
              <td colspan="1">Yes</td>
            </tr>
            <tr>
              <td colspan="1">Organization</td>
              <td colspan="1">Name of the user's organization. This is a string and it's not tied to the Owner object that represents the organization of the user.</td>
              <td colspan="1">Yes</td>
            </tr>
            <tr>
              <td colspan="1">Email</td>
              <td colspan="1">Email address.</td>
              <td colspan="1">Yes</td>
            </tr>
          </tbody>
        </table>
_Table 1. Basic information related to users._

![](https://wiki.helsinki.fi/download/attachments/125052732/users2.png?version=1&modificationDate=1385453398018&api=v2)

_Figure 2. Add new user form from LOCAL_ADMIN's view._

#### Creating a new user

1. Fill all the required fields.
2. Click **Save** button.
3. Inform the user about newly created credentials. Instruct the user to change the password when the user logins into maintenance interface for the first time.

#### Modifying existing user

1. Modify desired fields.
  * **NB!** If you don't want to change the password, leave **Password** and **Password again** fields empty.
    * If you wish to change the password, type the new password into **Password** and **Password again** fields.
2. Click **Save** button.
3. If the password is changed, the user must be informed. Instruct the user to change the password when the user logins into maintenance interface the next time.