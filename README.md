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

*There will be reports, results,logs created for each run in the runs folder of picorv32a created by the flow. It also has a config.tcl for each run which indicates the default parameters being taken by the run.*

Synthesis Report:

    cd ~/OpenLane/designs/picorv32a/runs/RUN_2025.04.04_06.37.30/reports/synthesis
    vim 1-synthesis.AREA_0.stat.rpt

    63. Printing statistics.

    === picorv32a ===

     Number of wires:              16278
     Number of wire bits:          16660
     Number of public wires:        1475
     Number of public wire bits:    1857
     Number of memories:               0
     Number of memory bits:            0
     Number of processes:              0
     Number of cells:              16558
     sky130_fd_sc_hd__a2111o_2      22
     sky130_fd_sc_hd__a211o_2      256
     sky130_fd_sc_hd__a211oi_2     138
     sky130_fd_sc_hd__a21bo_2      134
     sky130_fd_sc_hd__a21boi_2      39
     sky130_fd_sc_hd__a21o_2       445
     sky130_fd_sc_hd__a21oi_2      550
     sky130_fd_sc_hd__a221o_2      183
     sky130_fd_sc_hd__a221oi_2       7
     sky130_fd_sc_hd__a22o_2       388
     sky130_fd_sc_hd__a22oi_2      221
     sky130_fd_sc_hd__a2bb2o_2      27
     sky130_fd_sc_hd__a311o_2       15
     sky130_fd_sc_hd__a311oi_2       1
     sky130_fd_sc_hd__a31o_2       223
     sky130_fd_sc_hd__a31oi_2        4
     sky130_fd_sc_hd__a32o_2        57
     sky130_fd_sc_hd__a32oi_2        1
     sky130_fd_sc_hd__a41o_2         1
     sky130_fd_sc_hd__and2_2       361
     sky130_fd_sc_hd__and2b_2      288
     sky130_fd_sc_hd__and3_2       340
     sky130_fd_sc_hd__and3b_2       57
     sky130_fd_sc_hd__and4_2       296
     sky130_fd_sc_hd__and4b_2        7
     sky130_fd_sc_hd__and4bb_2      26
     sky130_fd_sc_hd__buf_1       2996
     sky130_fd_sc_hd__buf_2          8
     sky130_fd_sc_hd__conb_1        41
     sky130_fd_sc_hd__dfxtp_2     1613
     sky130_fd_sc_hd__inv_2        187
     sky130_fd_sc_hd__mux2_2      1479
     sky130_fd_sc_hd__mux4_2        33
     sky130_fd_sc_hd__nand2_2      946
     sky130_fd_sc_hd__nand2b_2       3
     sky130_fd_sc_hd__nand3_2      175
     sky130_fd_sc_hd__nand3b_2      27
     sky130_fd_sc_hd__nand4_2       88
     sky130_fd_sc_hd__nand4b_2       1
     sky130_fd_sc_hd__nor2_2       853
     sky130_fd_sc_hd__nor3_2        80
     sky130_fd_sc_hd__nor3b_2        7
     sky130_fd_sc_hd__nor4_2        24
     sky130_fd_sc_hd__o2111a_2       3
     sky130_fd_sc_hd__o2111ai_2      2
     sky130_fd_sc_hd__o211a_2      328
     sky130_fd_sc_hd__o211ai_2      73
     sky130_fd_sc_hd__o21a_2       273
     sky130_fd_sc_hd__o21ai_2      280
     sky130_fd_sc_hd__o21ba_2      168
     sky130_fd_sc_hd__o21bai_2      44
     sky130_fd_sc_hd__o221a_2       40
     sky130_fd_sc_hd__o221ai_2       2
     sky130_fd_sc_hd__o22a_2        96
     sky130_fd_sc_hd__o22ai_2        5
     sky130_fd_sc_hd__o2bb2a_2      28
     sky130_fd_sc_hd__o2bb2ai_2      2
     sky130_fd_sc_hd__o311a_2       38
     sky130_fd_sc_hd__o311ai_2       2
     sky130_fd_sc_hd__o31a_2        15
     sky130_fd_sc_hd__o31ai_2        7
     sky130_fd_sc_hd__o32a_2        15
     sky130_fd_sc_hd__o32ai_2        1
     sky130_fd_sc_hd__o41a_2         2
     sky130_fd_sc_hd__o41ai_2        1
     sky130_fd_sc_hd__or2_2        587
     sky130_fd_sc_hd__or2b_2       200
     sky130_fd_sc_hd__or3_2        194
     sky130_fd_sc_hd__or3b_2        38
     sky130_fd_sc_hd__or4_2         72
     sky130_fd_sc_hd__or4b_2        17
     sky130_fd_sc_hd__or4bb_2       15
     sky130_fd_sc_hd__xnor2_2     1055
     sky130_fd_sc_hd__xor2_2       307

     Chip area for module '\picorv32a': 162661.004800


     Flop ratio = number of D flip flops/ total number of cells
                = 1613/16558
                = 0.0974 =9.74%





