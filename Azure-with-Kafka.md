## Creating a Linux Machine in Microsoft Azure

* Go to the Azure Portal
* In the search bar, look for Virtual Machines and click on that
* You got landed on to Virtual Machines Dashboard
* Click on Create -> Virtual Machine
* Under Resource Group, click on Create new
* Define a name and Click on OK
* Define a name for your Virtual Machine
* Choose a location, let it be East US
* Under Image section we need to select OS, choose Ubuntu 18.04 LTS under that.˳
* If Ubuntu 18.04 LTS is not in the dropdown list, click on See All Images below the dropdown
* Search for Ubuntu 18.04 LTS Genand select the version with Canonical as a publisher
* Now, we need to define the size for the Virtual Machine, click on See All Sizes
* Select B2s from the list and click on Select button on bottom left corner
* Choose the authentication type as Password
* Define your username and password for the Virtual Machine
* Click on Review + Create
* Click on Create Button


## In order to log in to the VM
* Open Terminal/CMD/Git Bash and run the below stated command

    ```ssh your_username@public_ip_of_vm```
* If the above is not working, then follow this method to connect using putty.
    * Download Putty from this link https://the.earth.li/~sgtatham/putty/latest/w64/putty.exe
    * Open putty
    * In the hostname text box, put  ```your_username@public_ip_of_vm```
    * Click on Open followed by a click on Accept
    * Now provide the password, and there you go 

## Installing Kafka
- Switch to root user

    ```sudo su```
- Update Repo List
   
    ```apt-get update```
- Install JDK
    
    ```apt-get install default-jdk```
- Verify Java Installation 

    ```java --version```
- Download Kafka Package

    ```wget https://mirrors.estointernet.in/apache/kafka/2.8.0/kafka-2.8.0-src.tgz```

- Extract it

    ```tar -xzf kafka-2.8.0-src.tgz```
- Change Directory
    
    ```cd kafka-2.8.0-src```
- Compile it with Gradle

    ```./gradlew jar```