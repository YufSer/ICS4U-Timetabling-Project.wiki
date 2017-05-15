# **Timetabling Software Documentation**

##  **High-Level Design**

**Purpose and Goal:** Designing an efficient timetable using the students' subject requests and requirements, accessible  rooms and time slots for specific subjects, and the list of available teachers for those subjects.

**What to Specify:** There is no special requirement for computer equipment, maybe the data will require a more powerful hardware to be done efficiently. The only way the user will interact with the software is by inputing the data through an Excel file and receiving them through an Excel file. The pieces of data that will most likely be exchanged are the files with the data, as well as the data already converted and organized in the database. Also the organized timetable will probably be exchanged, for the conversion into tables for students and teachers. In terms of input or output, both will be Excel files. The input will be converted into a structured database, while the output will be converted from the structured database. As mentioned above, the project will be composed of multiple units that will exchange data among each other. One unit will convert excel file into a text file, another unit will convert the text file in the database, the next unit will process the data from the database and organize it in the timetable, and the last 2 units will process the output data in the same way as the input was processed.

**Data:** The Application Data will be stored in a database, which will be SQLLite3. This way it will much easier to relate the different data between each other, for an easier creation of a timetable. There are no configuration data, the only data that use can change is the input, the further process should be automatic. The said data will flow through the components of the program. First the raw Excel data will be sent to be configured into a text file. The text file will then be sent to the next unit, which will structure it and configure into the database. Then the database is sent to the main unit, which will change the way the data is organized in the database, which will create the timetable. Then the already re-organized database is sent to the unit, which will reconfigure it in the text file, which is then sent to the last unit, which will create 2 excel files, one for teachers and one for students.

##  **Low-Level Design** 



#  **High-Level Design**
##  **Timetabling Software**
 
## Revision Number: 1.0
## Last date of revision: 5/15/17
 
 


