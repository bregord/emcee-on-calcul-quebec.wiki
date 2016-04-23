[Relevant Calcul Quebec wiki page](https://wiki.calculquebec.ca/w/Running_jobs)

##Job Submission and Scheduling

In order to ensure a fair and efficient utilization of resources, all Calcul Qubec systems resource management system Torque with either the Moab or Maui job schedulers. 

The basic workflow is as follows:

Jobs, in the form of submission files, will be submitted to Moab or Maui via the "msub" or "qsub" commands. Those schedulers will then place the job in a queue of other jobs, according to an allocation algorithm that priortizes users who have used less of their allocated time than others first. When a user's submission reaches the top of the queue, and resources are available, the submission file will be given to torque which will then allocate resources for it and run it.

Other commands for interacting with Torque, Maui and Moab (to see available resources, or your job's status in the queue) can be found below.

[Torque commands](https://wiki.calculquebec.ca/w/Torque/en)  


[Maui commands](https://wiki.calculquebec.ca/w/Maui/en) (For Guillimin and Colosse only)  


[Moab commands](https://wiki.calculquebec.ca/w/Moab/en#tab=tab1)  


##Modules


More information regarding installing software not found in the modules, or making your own can be found [here](https://wiki.calculquebec.ca/w/Your_code_on_the_compute_servers#tab=tab2)

[List of modules available on Colosse](https://wiki.calculquebec.ca/w/Modules_available_on_Colosse)  

[List of modules available on Guillimin](https://wiki.calculquebec.ca/w/Modules_available_on_Guillimin)  

[List of modules available on Hades and Briaree](https://wiki.calculquebec.ca/w/Modules_available_on_Briar  
%C3%A9e)  

[List of modules available on MP2](https://wiki.calculquebec.ca/w/Modules_available_on_MP2)  

[List of modules available on MS2](https://wiki.calculquebec.ca/w/Modules_disponibles_sur_MS2)  

Note: Psi doesn't use a module system

##Submission Files



##Actual submission
All of Calcul Quebec's systems vary slighly in their particular configurations. More information about specific queues that can be used, how memory allocation is handled, and other information can be found on this wiki under the "Guide To Briaree/Colosse/Guillimin" pages on this wiki, or on the calcul quebec wiki [here](https://wiki.calculquebec.ca/w/Running_jobs#Additional_server-specific_documentation)

##Example of a working submission file on Guillimin:

##Example of a working submission file on Briaree:
