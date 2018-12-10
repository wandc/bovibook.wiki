# Welcome to the BoviBook wiki!


## [Video Overview](https://youtu.be/7570VuwyQ5A)


### Overview

This software has been used at our farm for the last 10 years. It is quite stable, in the respect that data is never lost or corrupted. One Stop Managment of the whole farm from cows to crops to machinery. The software is multi-user, all employees on-farm use this software at different access levels. It is currently only available in English (but more languages are possible). Web based; working on smart phones, tablets, and desktops. Can run from the cloud or on a local computer. Information overload is solved by having all the data for the farm feed into this one piece of software and then distributed to all who need it.

### Features

- HR time tracking for payroll.
- Nutrition Module (NRC 2001).
- Silage Bag management.
- TMR rebalancing based on the number of cows in a group.
- Heats/Breedings/Embryos.
- Animal movement (birth, change groups, culls).
- Animal Treatment and health.
- Machinery asset and maintenance tracking.
- Crop input and yield tracking (soil,lime, manure, fertilizer, seeding, tillage, mapping) 
- Google Calendar integration for medical treatments and reproduction protocols.
- Many, many more things.


### Included Data Feeds

- DeLaval parlour integration through ISO protocol and MDB access. 
- DHI (Valacta) integration through XML.
- CCIA integration through web service.
- Holstein Canada integration through web page query/scrape.
- CDN integration through web page query/scrape.
- Ontario Crop report integration through email scrape.
- Quebec Beef Report integration through web page query/scrape.
- Maritime Quality Milk integration through web page query/scrape.
- Milk2020 Foot Health App integration through JSON data feed.
- Trouw Nutrition integration through XLS reading.
- Cumberland labs feed analysis through JSON data feed.
- Shur-Gain labs feed analysis though PDF reading.
- Control-By-Web integration for building automation.
- Analog input integration for things such as feed bin weights.
- Trimble GPS data download and integration. 
- Urban Calf feeder integration though DB feed.


## Installation

**Currently this software is only useable for someone with PHP and SQL (Postgresql) experience. **

Download the software to a web accesible directory on your linux sever. Run the DB script and install on a postgresql server. Edit the config.ini file to point to the database with proper credtials. Connect using a web browser.

# Developers
This software does many many things, but to be really useful to others it needs data intgration with other data sources. For instance, supporting Lely robots or a GEA parlor. This would not be hard to do. 



