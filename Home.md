The WordPress Connections Spoke plugin is designed to work with sites that aggregate content using the WordPress [Connections Hub](https://github.com/clas-web/connections-hub/wiki)) plugin. The Connections Spoke plugin provides contact and synchronization information that the Connections Hub uses to synchronize content from multiple spoke sites into a single hub site. 

The Connections Hub plugin enables a "connection" post type that is designed to connect with sites that have the Connections Spoke plugin enabled and synchronize whatever content the spoke site has specified.

Both the Connections Spoke and Connections Hub plugins requires the WordPress [Admin Page Library](https://github.com/atrus1701/admin-page-library) plugin.

## Installation
1. Download the [Admin Page Library files](https://github.com/atrus1701/admin-page-library/archive/master.zip) 
2. Upload the contents of the "admin-page-library-master" folder (apl.php, apl directory) to the WordPress mu-plugins folder
3. Download the [Connections Spoke files](https://github.com/clas-web/connections-spoke/archive/master.zip) and rename the folder from "connections-spoke-master" to "connections-spoke"
4. Upload the "connections-spoke" folder to the WordPress plugins folder.

### Network Activation
Network activate the Connections Spoke plugin when you have a large number of spoke sites that you want to connect to a hub site.
### Site Activation
Activate the Connections Spoke plugin on the individual spoke sites that you want to connect to a hub site.

## Connections Options
The Connections Spoke plugin sets up a Connections Options admin page.  This page has settings for specifying which post or page to use for hub synchronization and specifying contact information

## Contact Information Widget
The Connections Spoke Contact Information widget uses the contact information specified in the Connections Options admin page.  Changes made to the contact information in the widget are automatically updated in the admin page and vice versa.  The widget can then be added to a widget area on the spoke site.

