**# Step 1 — Login to the Oracle server**
**## From Linux:**
<img width="1328" height="551" alt="image" src="https://github.com/user-attachments/assets/6d975564-af69-4cb5-94e7-fc9cf5a14e5b" />

**# Step 2 — Connect to database**
<img width="1319" height="543" alt="image" src="https://github.com/user-attachments/assets/cc23b510-a61e-4c5e-97a8-c6e351bf81ab" />
**### verifying user and the connected instance:**
<img width="1311" height="271" alt="image" src="https://github.com/user-attachments/assets/1b71eadb-ff11-4810-aa4b-adb131898935" />
<img width="1327" height="543" alt="image" src="https://github.com/user-attachments/assets/49731ba5-a6a9-45c4-af98-953fed2d0f0b" />
<img width="1318" height="323" alt="image" src="https://github.com/user-attachments/assets/05c0aa68-4ee6-4478-835f-3b97c4e46274" />
<img width="1260" height="297" alt="image" src="https://github.com/user-attachments/assets/72a5fea2-7db7-4688-8193-c8f861456bf7" />

**# Step 3 — Check whether old lab tables already exist**
<img width="1274" height="224" alt="image" src="https://github.com/user-attachments/assets/796489e8-3608-4a46-8ece-603e12039712" />

**# Step 4 — Automatically create 50 tables**
**## Run the following PL/SQL block:**
<img width="1300" height="453" alt="image" src="https://github.com/user-attachments/assets/3296ed59-8986-46b0-8b31-f827b33bc675" />
<img width="1300" height="455" alt="image" src="https://github.com/user-attachments/assets/bc406bd1-06f7-44d4-9e4f-d7fb792ad53d" />
<img width="1311" height="542" alt="image" src="https://github.com/user-attachments/assets/95d4a051-f473-463c-ba4b-c4922f45ed33" />
<img width="1314" height="546" alt="image" src="https://github.com/user-attachments/assets/45f87fbc-5713-44f5-95be-bd6bfb8b3aad" />

**# Step 5 — Verify that exactly 50 tables were created**
<img width="1293" height="189" alt="image" src="https://github.com/user-attachments/assets/8e12bdcf-6f74-4299-bcbb-037b8ccce37b" />

**## Displaying them:**
<img width="1317" height="422" alt="image" src="https://github.com/user-attachments/assets/35eb66dc-6303-40a9-8e2c-279d74a77073" />
<img width="1320" height="554" alt="image" src="https://github.com/user-attachments/assets/5acb61b8-4501-40fb-bea7-0af9869a3dd6" />

**# Step 6 — Automatically insert data into all 50 tables:**
**## 10 records into every table will be inserted giving a total of:**
**## 50 × 10 = 500 rows**
**## Running the Pl/SQL command to insert the said datas:**
<img width="1334" height="545" alt="image" src="https://github.com/user-attachments/assets/9999aa36-82e2-4cbf-a685-461c2cd1277c" />
<img width="1293" height="501" alt="image" src="https://github.com/user-attachments/assets/3c3a2326-8de9-476e-b41c-e5341461e39e" />
<img width="1295" height="547" alt="image" src="https://github.com/user-attachments/assets/42cbf8d3-0c7e-4b28-9eb9-74b9ba988af3" />

**# Step 7 — Checking the inserted datas:**
<img width="1328" height="70" alt="image" src="https://github.com/user-attachments/assets/fcd9a0f5-1ce3-408d-9ff3-8d1ff19011ed" />
<img width="1309" height="533" alt="image" src="https://github.com/user-attachments/assets/48f1ce67-a1f9-432c-a3bc-943b68c2bdf6" />
<img width="1301" height="204" alt="image" src="https://github.com/user-attachments/assets/22f827d9-23a6-4982-b39e-859f007bd06c" />
<img width="1309" height="226" alt="image" src="https://github.com/user-attachments/assets/3876d0ad-0c70-46c0-80ab-d70c6910f0de" />
<img width="1252" height="214" alt="image" src="https://github.com/user-attachments/assets/0568ecde-1672-4241-9426-33dd4323798b" />

**# Step 8 — Verifying row counts for all 50 tables automatically by runninng another PL/SQL script:**
<img width="1319" height="519" alt="image" src="https://github.com/user-attachments/assets/4a6518ab-2504-4ed2-9dc4-6f610e72b08b" />
<img width="1297" height="539" alt="image" src="https://github.com/user-attachments/assets/ee52f1f2-ec55-4610-b879-cc0911792a90" />

**# Step 9 — Generating the automated TRUNCATE spool file:**
**## Configuring SQL*Plus output:**
<img width="1283" height="214" alt="image" src="https://github.com/user-attachments/assets/ee75f3dc-3b39-4aca-a1c4-aada1e19c190" />
**## Generating the spool file:**
<img width="1296" height="104" alt="image" src="https://github.com/user-attachments/assets/de2d96fe-69c0-4346-a701-ef643dd3437e" />
**## Running the SQL script for the spool file:**
<img width="1288" height="364" alt="image" src="https://github.com/user-attachments/assets/3a6dce4c-1ae0-40a9-b735-18220d46eb10" />
<img width="1312" height="536" alt="image" src="https://github.com/user-attachments/assets/da22edbf-a780-41ef-86bd-e014b438d46a" />

**# Step 10 — Checking the generated spool file:**
<img width="1308" height="401" alt="image" src="https://github.com/user-attachments/assets/f8eadfd7-ed64-437b-87c3-748b79fb2e4b" />
<img width="1307" height="541" alt="image" src="https://github.com/user-attachments/assets/9e70de9d-e72e-46ad-88cf-9426edaf7b6a" />

**# Step 11 — Executing all 50 TRUNCATE commands at one go:**
<img width="1249" height="157" alt="image" src="https://github.com/user-attachments/assets/a65e3155-265f-467e-af42-e584094cf90e" />
<img width="1310" height="81" alt="image" src="https://github.com/user-attachments/assets/6bb943d3-1986-42e6-b2d4-d93ea6b881e1" />
<img width="1323" height="544" alt="image" src="https://github.com/user-attachments/assets/29850f6f-9b19-4891-9161-5c577d4a1fc8" />
<img width="1317" height="337" alt="image" src="https://github.com/user-attachments/assets/5cc9c916-a5f6-4468-8414-91e61b3e7201" />
<img width="1310" height="534" alt="image" src="https://github.com/user-attachments/assets/1b72e4d8-4d13-4252-b258-bf01711ce416" />
<img width="1297" height="539" alt="image" src="https://github.com/user-attachments/assets/0661ae35-1065-44b1-a200-b904c8454277" />

**# Step 12 — Verifying the truncation**
<img width="1299" height="266" alt="image" src="https://github.com/user-attachments/assets/f9bc1257-ebac-4502-bb55-370c650cb65f" />
**## Verifying everything automatically:**
<img width="1301" height="416" alt="image" src="https://github.com/user-attachments/assets/03211146-1dd1-4914-a874-3f57ffbb4fee" />
<img width="1301" height="543" alt="image" src="https://github.com/user-attachments/assets/c1fc00df-f771-4a5e-a723-3dce1d854a58" />

**# SO WE HAVE SUCCESSFULLY CREATED A AUTOAMTED SPOOL FILE AND EXECUTED IT FOR TRUNCATING 50 TABLES CREATED UNDER SCHEMA SHA_ADMIN:**