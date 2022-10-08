## MySQL Installation
Link: https://dev.mysql.com/downloads/windows/installer/8.0.html

**Steps to install:**
1. Download _mysql-installer-web-community-8.0.30.0.msi_
2. Run the installer
3. Installer > Choosing a Setup Type: choose "Full"
4. ... mostly press next/finish/execute/etc

## Dumps
A dump contains the database structure and data to be imported into a database schema.

**Steps to import:**
1. Download the dump you wish to load into your schema.
2. In MySQL Workbench, go to "Server" > "Data Import".
3. Select "Import from Self-Contained File".
4. Select the schema you want to import the data into or specify a new schema to import into by clicking "New".
5. Go to "Import Progress" tab, click "Start Import" or "Import Again".

**Dump Files:**
|No.|File|Description|Contributor|
|---|---|---|---|
|1.||v1.0.0 no data|Vanerin|
|2.||v1.0.0 with seed data|Vanerin|
|3.||v1.0.1 no data, renamed language table|Vanerin|
|4.||v1.0.1 with seed data, renamed language table|Vanerin|

NOTE:
* v1 = Closed Dictionary (old)
* v3 = Public Dictionary (use this)