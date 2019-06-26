## Overview

PacBot uses JSON data for managing the configuration of various system components, such as API modules, batch processing, and policies & rules.  This data is maintained in a database, using a simple hierarchical structure. 

The Configuration Management UI is visible to PacBot administrators:  Navigate to Admin → Configuration Management.  The UI provides a simple mechanism for maintaining the configuration parameters, so that administrators don't have to modify JSON data in SQL tables directly.  The management UI reflects the logical hierarchy of the corresponding configuration data as follows:

* Batch (Processing)
** Data Shipper
** Inventory
* Rule
** Rule Engine
* API
** Statistics Service
** Compliance Service
** Notification Service
** Authentication Service
** Asset Service
** Administration Service

Each logic group of related parameters is edited together. For example, if you select Application → Api → Asset Service and then click Edit, the Asset Service configuration parameters appear in editable text boxes, such as the Spring Datasource URL, Spring Datasource Name, etc.   

The grey bar in the right-most column shows which logical group is selected, and the 'Edit' button in this grey bar activates the Editor interface.  In the Editor, fields can be changed or removed entirely.  When editing is complete, the administrator can Preview the changes made, if any, and then apply the changes or discard them.