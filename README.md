# 🚀 SmartBDCUpload

## 📌 Project Description:

The **SAP-BDC-BulkUserUploader** is a custom SAP ABAP mini project designed to automate the mass upload of user master data using **BDC (Batch Data Communication)** programming. This tool allows administrators to create multiple users efficiently in SAP with minimal manual effort by reading data from a formatted input file (such as `.txt` or `.xls`). It simulates user creation via transaction code `SU01`, ensuring proper field population, validations, and error handling.

---

## ⚙️ Key Features:

- 📥 **Bulk Upload**: Accepts multiple user entries including fields like:
  - Plant  
  - User ID  
  - Name  
  - Department  
  - User Type  
  - Password  

- 📋 **Pre-filled Input Template**: Easy-to-use Excel-like structure for maintaining new user records.

- ✅ **Validation Handling**: Ensures correct data entry and provides logs of successfully and unsuccessfully uploaded entries.

- 📧 **Future Enhancement Scope**: Can be extended to trigger email alerts after successful uploads.

---

## 🖥️ Technical Overview:

- **Module**: SAP ABAP – Classical Reports + BDC  
- **Input File Format**: Tab-separated `.txt` file or Excel exported as `.csv`  
- **Upload Method**: Call Transaction / Session Method  
- **Selection Screen**: File path selection with execute button  

---

## 🛠️ Development Steps:

<img width="764" height="621" alt="image" src="https://github.com/user-attachments/assets/fa8bcdd0-015c-415c-ba64-2c8bdf6e86ef" />


### 📁 Input File Preparation:

Create a structured file with bulk user details like this:
PLANT USERID NAME DEPARTMENT TYPEUSER PASSWORD  
1110 USERD KUNAL VEPT D USERD$12345  
1110 USERE SOUMYA ETB E USERE$12345  
1110 USERF ANSH MFG D USERF$12345

<img width="1365" height="666" alt="image" src="https://github.com/user-attachments/assets/e383518b-60f4-4900-8055-a3589501a21f" />



###📜 Program Logic:
Read input file line by line.

Populate BDC data for each user.

Call transaction SU01 in batch mode.

Store success/failure messages.

### SCREENSHOT :
## SCREEN 100
<img width="1918" height="1078" alt="image" src="https://github.com/user-attachments/assets/33e9ad9d-bbd4-496e-a907-7ea349129bb0" />

## PROGRAM OF BDC
<img width="1365" height="629" alt="image" src="https://github.com/user-attachments/assets/b8efae20-0375-47a6-b2b6-42afb0326f2f" />

### 👨‍💻 Author
Trupti kumkar
SAP ABAP Developer 
