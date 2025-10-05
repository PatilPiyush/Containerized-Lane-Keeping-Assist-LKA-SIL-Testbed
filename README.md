# Containerized-Lane-Keeping-Assist-LKA-SIL-Testbed
## Detailed Goal of the Project
The goal is to establish a reproducible, self-contained Software-in-the-Loop (SIL) development environment using Docker Compose. This environment will simulate a simplified autonomous driving system and its dependencies, specifically an LKA function, allowing a developer to:

    Containerize Core Components: Package the simulated vehicle environment, the control algorithm, and a visualization/logging tool into separate Docker containers.

    Define System Architecture: Use Docker Compose to define the entire system topology, including network communication between the "Vehicle Model" (simulator) and the "LKA ECU" (control algorithm).

    Perform End-to-End Simulation: Run a complete, closed-loop simulation on a standard Windows laptop (via WSL 2) without any physical hardware.

This mirrors real-world "Shift-Left" development, where testing and integration are done early in the development cycle using virtualization.

## Step-by-Step Project Details

Step 1: Set up Your Windows Environment

You'll need a stable Linux environment on your Windows machine to run the key open-source automotive tools.

    Install Docker Desktop: Download and install Docker Desktop for Windows.

    Enable WSL 2: Ensure Docker Desktop is configured to use the WSL 2 backend. This is essential for running Linux containers efficiently and is the industry-standard approach for Windows-based developers working with Linux-native tools.

    Install a Linux Distribution: Install a distribution like Ubuntu from the Microsoft Store to act as your WSL 2 base.

Step 2: Select and Prepare the Open-Source Components

You will be creating three main containers to represent the overall system:
Component	Role in Project	Tool / Technology
Simulator	Provides the virtual world, vehicle dynamics, and sensor data (vision).	CARLA Simulator (often requires specific setup for Docker/GPU, but a Python client can run a simpler scenario) or a simple Python-based vehicle model.
LKA ECU	Runs the control algorithm logic (Lane Keeping Assist).	Python/C++ (Your core application code).
Visualization/Logging	Monitors vehicle state and sensor data in real-time.	ROS 2 (specifically Rviz for visualization and internal message bus) or MQTT Broker with a simple web dashboard.

For a hands-on learning experience focused on Docker, we'll favor a simpler Python-based approach for the LKA component and use ROS 2/MQTT for the critical communication/logging layer, as CARLA can be GPU-intensive and complex to set up with display forwarding on Windows.

Step 3: Develop the Dockerfiles

You will create a Dockerfile for each component.

    Dockerfile.lka_ecu:

        Goal: Create a container with all dependencies to compile and run your LKA control algorithm.

        Contents: Start with a base Linux image (e.g., ubuntu:22.04), install necessary compilers (GCC/G++) and libraries (e.g., Python, a basic control library). Copy your LKA source code and set the entrypoint to run the compiled application or Python script.

    Dockerfile.vehicle_sim:

        Goal: Create a container that generates simulated vehicle data (speed, lane offset, steering command input).

        Contents: Start with a Python base image (e.g., python:3.10-slim). Install a Python library for basic vehicle modeling. Define logic to send vehicle data (e.g., over a local MQTT broker or ROS 2 network).

    Dockerfile.data_monitor:

        Goal: Create a container to listen to the network, log data, and provide a simple visualization (e.g., a web dashboard using a framework like Flask/Dash).

        Contents: Start with a Python base image. Install a logging tool (e.g., a Python script writing to a file) and a simple web framework.

Step 4: Define the Multi-Container Architecture with Docker Compose

Create a docker-compose.yml file to stitch the system together.

    Services: Define the three services (LKA ECU, Vehicle Sim, Data Monitor) and also include a network intermediary like a public MQTT Broker (Eclipse Mosquitto) to handle all inter-container communication.

    Networking: Ensure all services are on the same virtual network defined in the Compose file so they can talk to each other by name (e.g., lka_ecu communicates with vehicle_sim).

    Volume Mapping: Map a volume for the data_monitor to save its log file to your host Windows machine (via WSL 2).

Step 5: Run and Test the System

    Build the Images: Run docker-compose build in your project directory.

    Start the System: Run docker-compose up -d to start all services in detached mode.

    Validate Communication: Log into one container (docker exec -it <container_name> bash) and ping the others to confirm network connectivity.

    Observe Results: Check the log file on your Windows host to verify that the LKA ECU is correctly receiving vehicle state data, calculating a steering command, and that the Vehicle Simulator is reacting to that command (closing the loop).

    Shutdown: Run docker-compose down to stop and remove all containers and the network.