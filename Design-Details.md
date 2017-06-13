## **3. Design Details**
### 3.1. Design Features  
The  main design features include five major parts: the input, the database, the main program, the interface, and the user. The input is the course choices from the students in csv/xlsx format, the database is all the course data stored in a .db file, the data from the database is then processed through the Python timetabling program, the data outputted is visualized, and the user can use or modify the timetable.
### 3.2. Application Architecture  
![](http://i.imgur.com/MHTwb5E.png)
### 3.3. Standards  
Database - Inputs that start the program.  
Inputs – Entered through excel file and stored in database.  
Security – Typically administrators using the program.   
Quality – by keeping the interface simple and direct, quality should be kept.   
### 3.4. Database Design  
![](http://i.imgur.com/jVSUCy1.png)
### 3.5. Files  
_**PY**_ - **Python**, script file format used by Python.  
_**DB**_ - **SQLite3**, database file.  
_**XLSX**_ - **Microsoft Excel**, saves data in a table structured format.  
_**CSV**_ - **Comma Separated Values**, saves data in a table structured format, does not save cells.