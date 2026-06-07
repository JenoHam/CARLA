# CARLA
Autonomous vehicle simulation experiments using CARLA and Python.

## Research Objectives

This project was developed to explore autonomous vehicle behavior in simulated environments by evaluating interactions between an ego vehicle and surrounding traffic. Testing focused on speed variation, route planning, spawn-point configuration, and collision mitigation across multiple CARLA maps. 

# Autonomous Vehicle Simulation with CARLA
## Overview
This project uses the CARLA autonomous driving simulator and Python to evaluate autonomous vehicle behavior under varying traffic and environmental conditions.

## Features
- Configured and customized CARLA simulation environments
- Controlled ego vehicles using Python
- Integrated CARLA Traffic Manager for NPC vehicle behavior
- Implemented route planning and synchronous simulation execution
- Tested vehicle performance across multiple maps and spawn locations
- Investigated collision scenarios and mitigation strategies
- Experiments Conducted
- Executed 15+ simulation runs
- Varied ego vehicle speeds relative to surrounding traffic
- Tested multiple spawn-point configurations
- Evaluated vehicle behavior across different CARLA towns/maps
- Analyzed collision occurrences and driving performance
  
## Technologies
- Python
- CARLA Simulator
- Unreal Engine
- Traffic Manager
## Autonomous Vehicle Simulation
### Prerequisites
Before running the project, ensure the following are installed:

- CARLA Simulator
- Python 3.x
- Required Python dependencies
- Compatible operating system (Windows, Linux, or WSL)
- Running the Simulation

### Step 1: Launch CARLA
Open a terminal (PowerShell, Bash, or Ubuntu) and navigate to your CARLA installation directory.

PowerShell Example:
- cd C:\CARLA
- .\CarlaUE4.exe
  
Wait for the CARLA simulation environment to fully load.

### Step 2: Run the Python Script
Open a second terminal window and navigate to the directory containing the simulation script.
- cd path\to\project
- python simulation.py

Replace simulation.py with the name of the desired simulation script.

### Step 3: Observe the Simulation
The script will connect to the running CARLA server and execute the configured scenario. Vehicle behavior, traffic interactions, and route execution can be observed directly within the CARLA environment.
### Example Scenario
The ego vehicle navigates a simulated environment while interacting with surrounding traffic. Vehicle speeds, spawn locations, and route assignments can be modified to evaluate autonomous driving performance under different conditions.

## Future Improvements
- Implement advanced collision avoidance strategies
- Add data logging and visualization tools
- Integrate machine learning-based decision-making
- Expand testing across additional traffic and environmental conditions

