Location Service
================

The Location Service is a wayfinding application for libraries. It provides additional information and map-based guidance to books and collections by showing their location on a map, and it can be integrated with any library management system or discovery tool, as the integration is done by adding a link to the Location Service in a library's search interface. The Location Service is a multi-tenant application and it's designed for hosting multiple organizations in a single instance.

The main purpose of the application is to help library users to locate publications in a library by showing their location on a map. In addition to the map-based guidance, the Location Service also provides other information about the location, which should help the user to navigate through stacks of books. Elaborate collection and classification codes often used in the call number are presented in a form which is understandable to any library user. Displaying subject matters or images related to the location are also possible, and the use of images is recommended as it creates a link between the virtual and real word.

The Location Service has two user interfaces: One for customers (endpoint) and one for library staff (admin) for managing the information related to the locations of publications. The UI for customers is fully customizable by libraries, and the customization is done via template files by using the following techniques: HTML, CSS, and Javascript/jQuery. In addition to HTML also XML and JSON output formats are supported. The application supports multiple languages, and libraries have a full control of the languages which they want to support in their environment. All the information related to the locations can be managed via the administrator’s interface, which does not require any technical skills to use.

### Principle of Operation

Location Service is based on the SaaS (Software as a Service) approach. The Location Service is a multi-tenant application and it's designed for hosting multiple organizations in a single instance. Its operation can be adapted to the libraries’ needs through user-specific settings without the changes affecting other users.

Location Service is accessed through a link added to the library’s search interface. Some of the location-related information needed by the service is passed to it as link parameters. The service searches its own database for locations corresponding to the data provided and returns the matching location to the user. Except for the link, the service is fully independent of the library system and the search interface, and is thus compatible with any system or interface.

### Features

Location Service offers two separate interfaces: a user interface for library customers and a service content maintenance interface for library staff. Libraries can freely design the layout of the user interface. In addition to HTML also XML and JSON output formats are supported. Moreover, the number of languages available has not been predefined or restricted so as to allow for multilingual implementation of the interface. 

The maintenance interface, in turn, can be used to maintain all information contained in the service. Its use does not require special technical skills, except for the ability to specify the layout of the customer user interface, which is based on the HTML, CSS and JavaScript languages. All the functions of the maintenance interface can also be accessed through a REST API.

In addition to the interfaces for customers and staff, Location Service offers a separate search interface, which allows the information stored in the service to be used in other online services or information systems. The interface returns XML-formatted information about the locations that match the search criteria passed as parameters. Libraries themselves decide whether the information they store in the service can be freely sought by anyone through the interface or whether interface use is restricted to specific IP addresses.

Location Service allows for location information to be displayed at the level of library, collection and shelf, and each library can decide the level it wishes to use. The same level need not be used for the entire library, but may vary within individual libraries, collections and shelves. This level-based philosophy is also used when designing the user interface, which can be customized down to the level of individual locations.
