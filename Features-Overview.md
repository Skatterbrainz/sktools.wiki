# Features Overview

## Active Directory Features

  * User Accounts
    * View, Filter, Search
    * Add to groups, Remove from groups
  * Security Groups
    * View, Filter, Search
    * Add/Remove members
  * Computer Accounts
    * View, Filter, Search
    * Remote tools: gpudpate, restart computer, etc.
    * Inventory: machine, os, cpu, memory, disks, software, updates, network, etc.
  * Sites and Site Links
  * Organizational Units (explorer)
  * Custom Reports (see below)

## Configuration Manager Features

### Assets
  * Devices
    * View, Filter, Search
    * Inventory data: machine, os, software, updates, network, disks, etc.
    * Tools: gpupdate, ccm repair, restart computer, etc.
    * Add to / Remove from Collections
  * Users
    * View, Filter, Search
    * Inventory data, AD links
    * Add to / Remove from Collections
  * User Collections
    * View, Filter, Search
    * Add/Remove members
  * Device Collections
    * View, Filter, Search
    * Add/Remove members
### Software
  * Applications
  * Packages
  * Operating System Images
  * Operating System Upgrade Packages
  * Boot Images
  * Task Sequences
  * Scripts
### Inventory
  * Software Inventory (installed software products)
    * Find computers with specific product/version
  * Software Files (inventoried software files)
    * Find computers with specific software file
### Monitoring
  * Site and Component Status dashboards
  * Queries
  * Reports (link to SSRS site)
  * Deployment Status Summary
  * SQL Server status
  * Database Recovery Model
### Site
  * Discovery Methods
  * Maintenance Tasks
  * Accounts / Admins
  * Roles

## More Features

The lower section of the sidebar menu also contains additional features like "Downloads", "Learning" and "Acknowledgements"

## Custom Reports

The "Custom Reports" feature under CM Inventory, is a collection of .sql files stored in the "reports" folder beneath the module "webui" folder.  These files were created in SQL Server Management Studio (SSMS) against the Configuration Manager database and exported.  The web page simply displays the file names found in that folder.  You can add more report files, or modify the existing files.

### Chart Features

Reports that include 'Summary Chart', 'Pie Chart' or 'Bar Chart' in the name, will trigger a function to invoke Google Charts API objects for the appropriate chart types.  These are best-suited for tabular data results which fit chart styles.  The 'Summary Chart' label invokes both pie and bar charts.  In all cases, the chart objects are rendered at the top of the report page.