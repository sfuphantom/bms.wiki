# BMS Analog Front End (AFE) Project Description
### Responsible Engineers
Jarod Krane 
### High Level Project Objective
To develop a BMS that can monitor and passively balance lithium ion cells.
### Purpose of the Project
The BMS is the heart of an electric vehicle, and is critical to the safety of the driver when using a lithium ion battery pack.
### Deliverables
* High level system block diagram of BMS AFE boards (connections with each other, with battery pack, and with BMS master)
* BOM for all components needed to use BQ76PL455A IC
* Schematic for balancing/sensing section of AFE
* Schematic for IC peripherals (decoupling capacitors, power transistors…)
* Schematic for connections to battery cells
* Schematic for UART connection to BMS master
* Schematic for isolated differential communication to other AFEs
* PCB for entire AFE (2 layers within 100mmx100mm)
* Documentation on functionality and features
* This is a High Voltage PCB, a document must be created with screenshots demonstrating all the HV isolation rules followed

### Steps to convert boards to top UART board
* Depopulate R10, R11, R20, R30
### Steps to convert boards to downstream daisy-chained AFEs
* Populate R10, R11, R20, R30 
(connecting RX, TX, VP, to VIO and wakeup to ground)
* Depopulate J1
* For unused cells on the final daisy chained board depopulate all components of the Vsense_EQ schematic of the corresponding unused cells. Short across all zener diode pads from top line to the highest used cell 

### REV 2 Schematics 
![BMS1](https://user-images.githubusercontent.com/43099057/89719228-fce00a00-d97a-11ea-85d1-2899157bbfbc.PNG)
![BMS2](https://user-images.githubusercontent.com/43099057/89719233-08333580-d97b-11ea-8e1d-6e429b5a87d9.PNG)
![BMS3](https://user-images.githubusercontent.com/43099057/89719236-0bc6bc80-d97b-11ea-9c4c-0c08715c1958.PNG)
![BMS4](https://user-images.githubusercontent.com/43099057/89719237-0bc6bc80-d97b-11ea-8a28-f90fd6d2d4f2.PNG)
![BMS5](https://user-images.githubusercontent.com/43099057/89719238-0c5f5300-d97b-11ea-9e45-d5d14d5fcc7a.PNG)
![BMS6](https://user-images.githubusercontent.com/43099057/89719239-0c5f5300-d97b-11ea-8983-74a683643c1e.PNG)
![BMS7](https://user-images.githubusercontent.com/43099057/89719240-0c5f5300-d97b-11ea-8d18-95997264cd35.PNG)
![BMS8](https://user-images.githubusercontent.com/43099057/89719241-0cf7e980-d97b-11ea-8b54-fe448d0a8110.PNG)