#### Owner

Owners represent libraries and organizations that are using the Location Service application. Each library and organization using the Location Service must have its own Owner object in the system. All the other information stored in the system is connected to the Owner object. Adding a new organization to the system is done by creating a new Owner object for the organization.

#### User

There are three types of users in the Location Service: user, local admin and admin. Users are allowed to access the information related to their own organization. The link between users and organizations is built through an Owner object: each user is linked to a single Owner object at the time, and is allowed to access all the information related to the Owner. Users or local admins can't change the Owner object, only admin users can change their own and other user's Owner object. Local admins have the same rights that the users have, but in addition they are allowed to create, edit and delete users that are linked to the same Owner with them. In other words local admins can create new users for their own organizations. Admin users can create, edit and delete Owners and other users.

#### Location

Locations represent libraries, collections and shelves stored in the system. The information is arranged hierarchically, with libraries at the lowest level, collections at the middle level and shelves at the top level. Libraries can have multiple collections, and each collection must belong to one library. Collections can have multiple shelves, and each shelf must belong to one collection.

#### Language

Language objects represent languages supported by the endpoint UI, which enables the service to be implemented in any language. The number of languages is unrestricted. The language of the endpoint UI to be used is passed as URL parameter (_lang_).

#### Image

#### Map

#### Subject Matter

#### Template