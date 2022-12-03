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
|1.|-|v1.0.0 no data|Vanerin|
|2.|-|v1.0.0 with seed data|Vanerin|
|3.|-|v1.0.1 no data <br/> - renamed language table to languages|Vanerin|
|4.|-|v1.0.1 with seed data <br/> - renamed language table to languages|Vanerin|
|5.|-|v3.0.0 no data|Vanerin|
|6.|[RojakJelah-v3.1.0-Empty-20221008](https://kdupg-my.sharepoint.com/:u:/g/personal/0205096_student_kdupg_edu_my/EYr0fgGBhvZLoYsA9IY8nKUBwbixVfWRZ5vYNIJ2D9Rxzw?e=3vapOS)|v3.1.0 no data <br/> - added saved_translation, particle, tone, and particle_combination tables|Vanerin|
|7.|[RojakJelah-v3.1.0-Seeded-20221009](https://kdupg-my.sharepoint.com/:u:/g/personal/0205096_student_kdupg_edu_my/EeM4-KLCUhRNi-dF18IwbGoBvcKj7DYGJh5HECR64VWRLQ?e=9HRHuM)|v3.1.0 with seed data <br/> - added saved_translation, particle, tone, and particle_combination tables <br/> - no more scope creep pls|Vanerin|
|8.|-|v3.1.1 no data|Vanerin|
|9.|-|v3.1.1 with seed data <br/> **users** <br/> - changed password length to CHAR(48) <br/> - changed system account password <br/> **roles** <br/> - removed "Moderator" role|Vanerin|
|10.|[RojakJelah-v3.1.2-Empty-20221031](https://kdupg-my.sharepoint.com/:u:/g/personal/0205096_student_kdupg_edu_my/EXdK_InIe5JFndEcFCQoGikB4aFBGfyFZ5KZ0lpIPyjv3g?e=ASbbnX)|v3.1.2 no data|Vanerin|
|11.|[RojakJelah-v3.1.2-Seeded-20221031](https://kdupg-my.sharepoint.com/:u:/g/personal/0205096_student_kdupg_edu_my/EYSRGBJWrNNJsK82mPieY1kBtZSkEvOCX9v0x-zsUZ1IRQ?e=cvMRVi)|v3.1.2 with seed data <br/> **users** <br/> - changed username collation to utf8_bin to enable case sensitivity <br/> - added an Admin and a User account for testing purposes|Vanerin|
|12.|-|v3.1.3 no data|Vanerin|
|13.|[RojakJelah-v3.1.3-Seeded-20221106](https://kdupg-my.sharepoint.com/:u:/g/personal/0205096_student_kdupg_edu_my/ERzyNKeRozZGoGwzGe8oCP8BdGa_VRpgUBvNi-Etu_aFOA?e=FTRdOG)|v3.1.3 with seed data <br/> **suggestion** <br/> - added `modified_by` and `modification_date` columns <br/> **dictionary_entry** <br/> - added composite unique index for (`slang_id`, `translation_id`)|Vanerin|
|14.|[RojakJelah-v3.1.4-Seeded-20221111](https://drive.google.com/file/d/1a0O9Abmivwe1Jc65sQL4x4m8K0o550jh/view?usp=share_link)|v3.1.4 with seed data <br/> **report** <br/> - modified `dictionary_entry_id` column from required to optional<br/> - added new (`modified_by`, `modification_date`) fields |Oowu|
|15.|[RojakJelah-v3.1.5-Seeded-20221116](https://kdupg-my.sharepoint.com/:u:/g/personal/0205096_student_kdupg_edu_my/EZuK6Jn3X7NCpJ-e-GoIDUgBEWd-396BQK8F_2Z-Apj6ww?e=Laz3XZ)|v3.1.5 with seed data <br/> **report** <br/> - changed `created_by` and `modified_by` columns to be nullable <br/> **suggestion** <br/> - changed `created_by` and `modified_by` columns to be nullable|Vanerin|
|16.|[RojakJelah-v3.1.6-Seeded-20221116](https://drive.google.com/file/d/1fp0E76UAFtEgqGO0q7koBHWWQpFR5XVQ/view?usp=share_link)|v3.1.6 with seed data <br/> **dictionary_entry** <br/> - changed `created_by` and `modified_by` columns to be nullable for suggestion approving process (suggestion creator could be null)|Oowu|
|17.|[RojakJelah-v3.2.0-Seeded-20221128](https://kdupg-my.sharepoint.com/:u:/g/personal/0205096_student_kdupg_edu_my/Ea3sUUP0TUlNm89k8Qrp5pAB6Jgm8yM6s-7dfNFjMbZqmA?e=mPlHOq)|v3.2.0 with seed data <br/> **tone**, **particle**, and **particle_combination** <br/> - dropped tables <br/> **dictionary_entry** <br/> - added more entries|Vanerin|


NOTE:
* File (-) = unavailable or provided upon request
* v1 = Closed Dictionary (old)
* v3 = Public Dictionary (use this)

## SQL Scripts
Most of these files are not necessarily needed as the Dump Files or MWB files are typically all we need.

**Script Files:**
|No.|File|Description|Contributor|
|---|---|---|---|
|1.|-|v1.0.1 Create Tables|Vanerin|
|2.|-|v1.0.1 Seed Data|Vanerin|
|3.|-|v3.0.0 Create Tables|Vanerin|
|4.|[sql_createtables_v3.1.0](https://kdupg-my.sharepoint.com/:u:/g/personal/0205096_student_kdupg_edu_my/EQYv9Ny6IbxJuBuqrz-8jQsBzpOaLYxv9wSxskhG_qVX9w?e=OKx8rq)|v3.1.0 Create Tables <br/> - added saved_translation, particle, tone, and particle_combination tables|Vanerin|
|5.|[sql_seeddata_v3.1.0](https://kdupg-my.sharepoint.com/:u:/g/personal/0205096_student_kdupg_edu_my/Eb0i5j4DbM5Fhz-qGUNCJiIBRkdtkRV8eD1bg2DGdjpDEg?e=k2Uk4E)|v3.1.0 Seed Data <br/> - added saved_translation, particle, tone, and particle_combination tables|Vanerin|
|6.|[sql_show-joined-dictionary_v.3.1.0](https://kdupg-my.sharepoint.com/:u:/g/personal/0205096_student_kdupg_edu_my/EZUnX1Y1bGtGsqka1C6j0RAB77P7zYI2lh-xypIbchf6rQ?e=cgaam8)|v3.1.0 Select all relevant data from dictionary joined with related tables|Vanerin|
|7.|-|v3.1.1 Create Tables <br/> **users** <br/> - changed password length to CHAR(48)|Vanerin|
|8.|-|v3.1.1 Seed Data|Vanerin|
|9.|-|v3.1.2 Create Tables <br/> **users** <br/> - changed username collation to utf8_bin to enable case sensitivity|Vanerin|
|10.|-|v3.1.2 Seed Data <br/> **users** <br/> - added an Admin and a User account for testing purposes|Vanerin|
|11.|-|v3.1.3 Create Tables <br/> **suggestion** <br/> - added `modified_by` and `modification_date` columns <br/> **dictionary_entry** <br/> - added composite unique index for (`slang_id`, `translation_id`)|Vanerin|

NOTE:
* File (-) = unavailable or provided upon request
* v1 = Closed Dictionary (old)
* v3 = Public Dictionary (use this)