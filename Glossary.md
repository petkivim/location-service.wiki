#### Owners

Owners represent libraries and organizations that are using the Location Service application. Each library and organization using the Location Service must have its own Owner object in the system. All the other information stored in the system is connected to the Owner object. Adding a new organization to the system is done by creating a new Owner object for the organization.

#### Users

There are three types of users in the Location Service: user, local admin and admin. Users are allowed to access the information related to their own organization. The link between users and organizations is built through an Owner object: each user is linked to a single Owner object at the time, and is allowed to access all the information related to the Owner. Users or local admins can't change the Owner object, only admin users can change their own and other user's Owner object. Local admins have the same rights that the users have, but in addition they are allowed to create, edit and delete users that are linked to the same Owner with them. In other words local admins can create new users for their own organizations. Admin users can create, edit and delete Owners and other users.

#### Locations

Locations represent libraries, collections and shelves stored in the system. The information is arranged hierarchically, with libraries at the lowest level, collections at the middle level and shelves at the top level. Libraries can have multiple collections, and each collection must belong to one library. Collections can have multiple shelves, and each shelf must belong to one collection.

#### Languages

Language objects represent languages supported by the endpoint UI, which enables the service to be implemented in any language. The number of languages is unrestricted. The language of the endpoint UI to be used is passed as URL parameter (_lang_).

#### Images and Maps

Images and maps represent image files uploaded to the application or links pointing to images stored in external web servers. Images and maps are primarily displayed in connection with location information and they can be linked to all locations in the application.

#### Subject Matters

Subject matters are used to describe collections and shelves, and can be defined in any language entered in the system. A subject matter entry includes at least one descriptive word and the language of the subject matter.

#### Templates

Templates are used to define the layout and content of pages displayed to users at the level of library, collection or individual shelf. If you define a template for an entire collection – or all of the library’s collections – you need not create a template for each shelf. If required, you may nevertheless create a unique template for a collection or shelf, which is used only for that particular location. If the library has several branches, and each has its own location code, you can also define templates for them – either individually or as a group.

Templates may contain HTML and JavaScript code, as well as application specific tags, which give access to the information retrieved from the database. Since the layout of templates is defined in CSS style sheets, changes can be made easily and flexibly.