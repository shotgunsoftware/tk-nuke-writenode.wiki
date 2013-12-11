Welcome to the release notes for this App. Below you will find an overview of all the 
changes we did for each release. We try to be as detailed as possible and include all 
bugs we have fixed, features we have added and things that may have changed. If you have
questions about a particular release, don't hesitate to contact our support team!

# v0.1.11
Added support for ShotgunWriteNodePlaceholder

*Details:*
Any ShotgunWriteNodePlaceholders will be converted to  Shotgun Write Nodes using the config setting for passed in name and channel name.

# v0.1.10
Channel knob is now hidden if the render template doesn't contain a channel key

# v0.1.9
Spaces in Shotgun Write Node names are now replaced with underscores to conform to the Nuke standard

# v0.1.8
Removed unnecessary template validation from app that was forcing 'name' to be required in the render and publish templates

# v0.1.7
Fixed a bug preventing the jump to file system to work with UNC paths on Windows.

# v0.1.6
Addition of get_node_published_file_type method to app

# v0.1.5
Renames and support for the new name Sgtk.

# v0.1.4
* Tank Write Nodes now use the current render & publish templates specified in the configuration.  Previously they were using the templates specified when the node was first created.
* The local node render resolution is now used when constructing the render path rather than the global resolution.

# v0.1.3
Added interface to app to check if a write node's render path is currently locked

# v0.1.2
First release to the Tank Store.













