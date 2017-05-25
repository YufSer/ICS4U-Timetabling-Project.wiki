# **High Level Design: Timetabling Software Documentation**
Revision Number: 1.0  
Last date of revision: N/A  
Dr. John M. Denison Secondary School  

## **Change Record:**  
Revision:  
N/A  
Date:  
N/A  
Author:  
N/A  
Changes:  
N/A  

***
## **Contents:**  
**1. Introduction**  
1.1. Purpose of High Level Design Documentation?  
1.2. Scope  
1.3. Technical Terms  
1.4. Overview  
**2. General Description**  
2.1. Product Perspective  
2.2. Tools Used  
2.3. Restrictions  
2.4. Assumptions    
**3. Design Details**  
3.1. Design Process (TEMPORARY)  

***
## **1. Introduction**  
### 1.1. Purpose of High Level Design Documentation?  
Why do we need to create a High Level Design Document? The purpose of this High Level Design (HLD) is to give a general description of the project to represent as a suitable model for coding. This documentation is for the intended purpose of correcting contradictions prior to coding, and can be used as the guideline on how the program interacts on a higher scale.  
### 1.2. Scope  
The HLD documentation will detail about the architecture structures and flow for the project. These structures can arrange from anywhere from database, application and technology architecture. The HLD shall use non-technical to moderately technical terms to explain and give general feedbacks which should be understandable to the administrators of this project.  
### 1.3. Technical Terms  
_**Genetic Algorithm**_ - an algorithm that uses genetic principles. The main purpose for this algorithm is to find an optimal solution(not necessarily the most optimal solution) to a problem involving an unknown set of input. The principle of genetic algorithm is to create a **population** of random **chromosomes** and assign a **fitness score**. Two solutions will be pulled out randomly based on their fitness score(the higher the fitness score is, the more likely it will be chosen). These solutions will be the parents for the next generation, which will be **crossed over** between each other to create new solutions. The new solutions will sometimes be **mutated** to create a variation of solutions. The **elite chromosomes** will be passed down without changes(their number depends on the problem). The process is then repeated until the suitable solution is found.  
_**Chromosome**_ - a possible solution to a problem, which is usually represented as a set of bits.  
_**Population**_ - a set of chromosomes.  
_**Fitness score**_ - a score that is assigned to chromosomes, based on a certain attribute of the data that needs to be optimized. Higher scores means that chromosome is the better solution.  
_**Elite chromosome**_ - the best chromosomes based on their fitness scores, that will not be changed for the next generation.  
_**Crossover**_ - when one side of a chromosome swaps with the other side of a different chromosome.  
_**Mutation**_ - specific bits in the chromosome are changed to potentially reach a better solution.  
_**SQL**_ - structured query language.  
_**Python**_ - the programming language used for this problem.  
### 1.4. Overview
The HLD will:  
Describe tools and algorithms we use to develop the timetable program.  
Provide a broad view of what this program will accomplish and how it will accomplish its task.  
Describe the steps we will take to develop the timetable program.  

***
## **2. General Description**  
### 2.1. Product Perspective  
The timetabling program will be comprised of several different components. All of these components will be programmed using Python and utilizing databases using SQL. Python will use SQL to extract and analyse the data we’re provided with.  
### 2.2. Tools Used
_**Python**_, an object-oriented, open sourced, high-level  all-purpose programming language, it will be used as the main bulk of all our programs, where almost all or most of the program will be located.    
_**SQL database**_, that will interact with both excel and python, to transfer data in between each other to work with for the programs.  
_**Microsoft Excel**_, a spreadsheet program from that will contain all data related to the timetabling project to be transfer through SQL to python.    
_**Github**_, a web-based control repository application program, that will be used to manage all related information pertaining to this project.  
### 2.3. Restrictions  
N/A  
### 2.4. Assumptions  
The main goal of this project is to create an efficient timetabling program that forms a timetable from students course choices. This assumes that we will be provided with the student course data that will cause no errors with the variety of 		course choices. Our final assumption is that we will build the timetabling program by the end of semester or leave something for other students to tackle.  

***
## **3. Design Details**
### 3.1. Design Process (TEMPORARY)  
(Remove this once we start developing the low level design)
Chromosome format  
Format sample data  
Create and decode chromosome  
List constraints and assign weights  
Implement GA  
Additional analysis  
Test and tweak  
Expand data size  
Optimize  
Additional constraints  
Polish  

