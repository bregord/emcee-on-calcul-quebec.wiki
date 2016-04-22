Below are some descriptions of the various systems you have access to via your Calcul Quebec account
(Retrieved from: https://wiki.calculquebec.ca/w/Choosing_a_system_and_obtaining_an_account)

For the purposes of Professor Cowan and his associates, it is recommended that the Guillimin system be used. It should be able to satisfy any memory requirement, and has its sw queue uses minimal networking. It also holds regular workshops on campus (schedule found here http://www.hpc.mcgill.ca/index.php/training)


## Systems by Memory Usage Required
### <= 24GB per Node
* Briarée (nodes with 24 GB)
* Colosse (nodes with 24 GB)
* Cottos (16 GB per node)
* Guillimin (nodes with 24 GB)
* Ms2 (nodes with 16 GB) 

###  Between 24GB and 96GB
* Briarée (nodes with 48 GB)
* Colosse (nodes with 48 GB)
* Guillimin (nodes with 48 or 72 GB)
* Mp2
* Ms2 (nodes with 32 Go)
* Psi 

### More than 96GB per Node
* Briarée (nodes with 96 GB)
* Guillimin (ScaleMP node, 1 TB)
* Mp2 (large memory nodes, 256 or 512 GB) 

## Networking Requirements
### Minimal Networking (Recommended)
_These should suffice, since emcee with MPI runs the jobs in paralell and then collects them at the end._
* Guillimin (sw queue)
* Mp2 (qwork queue)
* Ms2
* Psi 

###High Amounts of Networking
* Briarée
* Colosse
* Cottos
* Guillimin (hb and lm queues)
* Mp2 (qfbb queue) 


More information about the specs of each server can be found [here](https://wiki.calculquebec.ca/w/Table_summarizing_properties_of_Calcul_Qu%C3%A9bec_servers)
