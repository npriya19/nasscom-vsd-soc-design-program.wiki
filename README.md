> > # Open-Source RTL to GDSII implementation using OpenLane

## Sky130 Day 1 - Introduction to Open-Source EDA, OpenLANE, and Sky130 PDK

### Lab: SKY130_D1_SK3 - Getting Familiar with Open-Source EDA Tools

**Installation of Ubuntu:**


**Installation of Openlane: Installing the dependencies and packages**

    sudo apt-get update

    sudo apt-get upgrade

    sudo apt install -y build-essential python3 python3-venv python3-pip make git

**Installation of Docker:**

1. Setup Docker's apt repository

Add Docker's official GPG key:

    sudo apt-get update

    sudo apt-get install ca-certificates curl

    sudo install -m 0755 -d /etc/apt/keyrings

    sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc

    sudo chmod a+r /etc/apt/keyrings/docker.asc

Add the repository to Apt sources:

    echo \
      "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/ubuntu \
      $(. /etc/os-release && echo "${UBUNTU_CODENAME:-$VERSION_CODENAME}") stable" | \
      sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

    sudo apt-get update

2. install docker

    sudo apt-get install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin

3.verify the installation by running hello-world program

    sudo docker run hello-world

Steps to install Openlane:

    cd $HOME

    git clone https://github.com/The-OpenROAD-Project/OpenLane --recurse-submodules 

    cd OpenLane

    make

    make test


*Include picorv32a in designs directory once make test is passed.*

Steps to run synthesis in openlane in interactive mode:

    cd ~/OpenLane
    make mount
    ./flow.tcl -interactive
    package require openlane
    prep -design picorv32a
    run_synthesis
