## **5. Object Oriented Design**
### 5.1. Classes  
See [Technical Terms](https://github.com/YufSer/ICS4U-Timetabling-Project/wiki/Introduction#13-technical-terms) for definitions.  

_**Chromosome**_  
**decode:** Returns a list of integers from 0-7, representing the timeslots of each section.  
**update_fitness:** Updates the total fitness score based on the fitness score of the chromosomes.  
**crossover:** Swaps the head of a chromosome with the tail of another.  
**mutate:** Iterates through the bits of chromosome, and flip certain bits.  
**randomize_students:** Selects a random student using random.choice.  

_**Population**_  
**update_fitness:** See above.  
**choose_chromosome:** Selects a chromosome if it is greater than a random threshold from 0.0 to 1.0.  
**get_elites:** Selects the best chromosomes based on fitness score.  
**run_generation:** Mutates and crossover elite chromosomes and keeps them for the next generation.  
### 5.2. Variables  
**CROSSOVER_CHANCE:** Determines chance of a crossover when a generation is run.  
**MUTATION CHANCE:** Determines chance of a mutation when a generation is run.  
**SWAP_CHANCE:** Determines chance of a swap when a generation is run.  
**POPULATION_SIZE:** Determines size of list for the chromosomes.  
**NUM_ELITES:** Determines the total number of elite chromosomes.  
**NUM_COPIES:** Determines the total number of copied chromosomes.  

### 5.3. Visualization
![](http://www.nesterenkosoftware.com/Pics/MasterScheduleReport_2017Feb20.jpg)