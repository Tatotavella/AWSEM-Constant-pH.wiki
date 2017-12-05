## Example for a Monte Carlo, constant pH, charge sampling

First you have to create a LAMMPS run in the same way that is done for a regular AWSEM simulation.
Then you have to follow these steps:
* Create a folder called "**MC_params**". It's going to contain the input parameter files for the Monte Carlo scheme. Three files will be needed: "**PKA_SELF.data**", "**MC.data**" and "**CHARGE.data**". These files are in the repository folder called **input_files_example**
  * _File PKA_SELF.data_:  
  This file contains information about reference pKas of residues, i.e. "water pKa" and also the value of local neighbour penalty per type of residue. The first line should state how many references are given. One letter code for aminoacids is extended using "X" for N-terminal and "Z" for C-terminal.
  * _File MC.data_:  
  This file is used to set up general features of the scheme and also global parameters of the local neighbour penalty. **The number of charged residues is an important parameter** that is linked to the file CHARGE.data. Monte Carlo frequency is set in terms of molecular dynamics steps. Total runtime steps is needed and should be the same number as the one in the LAMMPS input script. Monte Carlo temperature is set and linear ramps are allowed. Each term of the Monte Carlo energy difference has a flag and can be turned on or off. **The pH of the simulation is set in this file**.
  * _File CHARGE.data_:  
  This file sets which residues are going to be considered titratable. **Four values** are needed. **Position in sequence**, starting from 1. **Residue letter** using one letter code. **Acid or base behaviour** in the format 1 for base and -1 for acid. **Initial charge** in a discrete value, bases 1.0 or 0.0, acids 1.0 or 0.0. Also **terminals can be added**. If the sequence has N residues, the position N+1 and letter "X" is used for N-terminal. For the C-terminal the position N+2 and letter "Z" is used. **The number of titratable residues must be the same as the value in MC.data file**.
* Then you have to create another folder called "**MC_result**". Here two files are going to be created when the simulation finishes "**MC.log**" and "**MC.state**".
  * _File MC.log_:  
  This file contains the information about Monte Carlo trials. Data from the chosen residue is written such as neighbour number and delta energies values for each contribution. Also the temperature and the result of the trial is written. Polar and Non Polar Neighbour number is contained and also the total electrostatic energy.
  * _File MC.state_:  
  This file contains the charge state of titratable residues and the total chage of the protein.
* Because this implementation is based on the Debye-Huckel term of AWSEM, **that contribution must be turned on**. To do that you have to add the **[DebyeHuckel]** term into the "**fix_backbone_coeff.data**" file. Also you have to create a "**charge_on_residues.dat**" file. Inside this file you have to write dummy data because the proper data initialization is done by the Monte Carlo files. So if you write 1 in the first line and 1 0 in the second, it is going to work. **DO NOT** write charges different from 0 in this file because it is going to remain in the simulation.
* Then you have to **compile LAMMPS with the code in this repository**. The modified files are **fix_backbone.cpp** and **fix_backbone.h**. Copy them into LAMMPS /src folder and **make** in the same way as you did for AWSEM. All the amylometer files must be there too.
* Once the code has compiled you have to copy the binary file into the simulation folder.
* **Now you can start your simulation**. A few lines are written at the beginning of the run containing the Monte Carlo input information. You can use them to check if every input has been properly assigned.
 

