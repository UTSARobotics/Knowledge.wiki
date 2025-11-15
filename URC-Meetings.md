# URC General 2025-11-14
## Rover
- no tread design yet. 
- 10" diameter, 4" width
- attach system - design progressing.
	- making guide rails to make it easy
	- bracket thumb screws for circuit boards
	- power distribution boards
	- one for the arm.
	- one for the science module.
- Working on way for arm to not interfere with front wheels - maybe having arm on rail system
	- could use set screw.
- suspension - meeting sometime next week.
- $500 budget - for rover body. Waiting on 3d printers for wheels

## Arm module info
- People busy, end of semesetr.
- j3 joint prototype printing
- shaft guide for new cycloidal gear
- matthew working assisting with the arm. Needs cycloidal gear ratio - found motor specs
- David - testing printing new stuff with print options - less support, easier to modify. working on tuning
- Elijah - new limit switch, testing new brackets 38.5mm w
- Alexandra - learning onshape
- J2 - team working during week, still tuning width tolerance.
- arm task key things: slip fix (high torque belts, - Matthew), need to update documentation
- Thanksgiving poll- see who is here.

## autonomous team
- Prime - Started dockerfile
- Victor - flashed flight control module, developing control system with preston
- preston - working on mini rover, ESP32 driver- comms with rpi to rover.

## Science module
- starting work on sample processing automation
- mini arm for onboard laboratory automation - working on this weekend.
- Onshape- printing over the weekend.

## misc.
- some people need lab access - david working on it.
- printer - filament causing issues.
- should be able to purchase new printers soon, 2-3 printers - share with RAS, pes, pels.
- RAS General meeting on RAS
- Share progress on general meeting on monday; post pics, post updates.

# *(todo insert missing)*

# General Meeting 2025-10-24
## Frame module
- good progress on suspension and wheel
- not much progress on attachment, busy people
- Need to finish cad and put together parts lists

## ARM:
- Elijah - working on T nuts for limit switch mechanism, almost complete and moving to metal
- Concerns on lengths of arm - may increase J3 length, increasing weight, need higher gear ratio.
- Considering adjustable module attachment height.
- Cycloidal gear design - good progress on prototype
- J3 - sean and markus starting to 3D print (2 weeks)
- landon starting to import solidworks files to onshape.
- need to repair wring - move from solid core

## Autonomy
- Smaller rover deisng - making PCB breakout board for 4 motors from ESP32 PWM.
- made PDB for lipo to buck converters.
- Preston: progressing on mini rover during hackathon - making it move
- Flight controller- ardupilot software running on the pi, working on configuration for flight controller.
- Working on dockerfile, making first one work

## Science
- Software prototypes completed for fungi detection, running on Odroid NPU
- Bacteria detection  - opencv demo script
- Need to work on software architecture
- Starting CAD designs for sample manipulation and processing system.

## General
- ROWDYHACKS THIS WEEKEND!! REGISTER NOW
- Targeting end of November for frame
- Working on mini rover this weekend at ROWDYHACLS

# 2025-10-17 URC GENERAL
ROVER:
- Suspension model done - Onshape
- Unknown progres on module connect system
- Friction calculations for wheels done

AUTONOMY:
- Working on Ardurover setup
- Dockerizing robotics dev workflow
- Send docker image to Louis to upload to DockerHub, also save dockerfile to Git

ARM
- Still working on team communication and coordination, logistics
- Working on limit switch design
- Working on cycloidal drives.

SCIENCE
- neural network working on Odroid NPU
- Bacteria detection code works, needs work
- Working on Quicksand
- Starting work on sample processing automation design after next week.

OTHER
- Hackathon next weeked, register!! https://rowdyhacks.org/
- Submodule parts lists - need for each submodule
- Upcoming orders: belts, aluminum extrusion


# 2025-10-10 URC GENERAL
- intro
    - end of october need to register for URC competition
    - need to document the schedule / gantt chart.
- ROVER
    - found attachment system for arm - screw
    - wheel design and frame progress continuing
    - suspension - determining pulley lengths.
    - NEED WEIGHTS OF MODULES (ARM, SCEINCE)
    - Need to know distance off ground for arm module - 1.5m to ground
        - 1.e.i  Equipment requiring interaction will be between 1.5 m height and the ground
    - speeds: 10mph (5m/s), about 1m/s/s accel
- AUTONOMY
    - Speedybee work in-progress.
    - Want to purchase
    - Victor wants to work on uploading the firmware on SpeedyBee
    - Nicolas - new member
    - Need mini rover assembled and roving around to test flight controller
- ARM
    - arm is slow due to midterms but continuing
    - j3 progressing, limit switch updates, j2, cycloidal drive design new member assigned (solidworks->onshape).
    - onshape gear in a few weeks
    - preston re0adjusted and aligned arm extrusions
    - elijah developed T bracked for limit switch
    - j2 - design updated, but needs to be modified and printed for limit switch interaction.
    - two printers online, selling old printers, need to update BOM
- SCIENCE
    - Running microbe detection neural network on low-power embedded computer (odroid m2)
    - Training for machine learning models using PyTorch.
    - Still need ME work for sample processing, drill collection, sample storage
- concerns
    - none


# 2025-10-03 URC GENERAL
- intro
	- one month in
	- 3 months to first draft of rover (January Deadline)
- ROVER
	- rover design
	- sean working on module attachment
	- wheel designs started, need to calculate sizes
	- frame design started
- AUTONOMY
	- rpi 4 acquired
	- speedybee FC
	- four members, 3 tasks set up: firmware, setup, etc.
	- missionplanner, config with speedybee
	- designing autonomy module board to hold computers
	- speedybee breakout board - easy plugin
	- moving to docker. - need to make tutorial; port arm software
	- 2 members in training (1 fresh, 1 jr)
- ARM
	- limit switch updates j1, j2 (new print), ~j3
	- cycloidal gear prototype. Will test next week.
	- servo crimp connector problems in progress
	- 3-4 members in training (3d printing workshop next week)
- SCIENCE
	- odroid m2 - porting neural network
	- todo sample processing and collection
	- gantry robot thing
	- and assemble microscope
- misc
	- 3d printers, working fine, risoto online
	- after tues, david creates ras ebay to create old 3d printers.
	- track attendance numbers to upgrade lab
	- give receipts to david to work with RAS treasurer for reimbursement.
	- need event coordinator to document meetings for URC


# 2025-10-01 Science Module
- Converted fungi biology-detection model to ONNX format for conversion
- Worked on Odroid M2
- Need to make bacteria pytorch
- Need to convert models to Odroid format
- Need to start mechanical layout and design for module

# 2025-09-24 Science Module
- Discussed pytorch (neural network framework)
- homework: install pytorch, run tutorial https://pytorch.org/get-started/locally

# 2025-09-17 Science Module
- Discussed last semester dataset gathering https://git.sr.ht/~alecgraves/sieve
- Discussed goals for the semester: larger dataset through [DINOv3](https://ai.meta.com/dinov3/) and [SAM](https://segment-anything.com/)
- Discussed fungi detection neural network
- Discussed python-opencv non-machine-learning code for bacteria counting 

Homework (Try to type out the code yourself into a text file and run it, try not to copy and paste): 
1. install the torch and torchvision pytorch python libraries on your own computer:
    1. https://pytorch.org/get-started/locally/
2. Then run this tutorial:
    1. https://docs.pytorch.org/tutorials/beginner/blitz/cifar10_tutorial.html

# 2025-09-12 First URC General Meeting
- [see slides](https://github.com/UTSARobotics/Knowledge/blob/main/urc_2024-09-12.pdf)
- Discussed mission notes and module team structure
- Discussed meeting times

# 2025-09-10 Science Module
- Kari, Donny, Alec
- Semester TODO:
    - Embedded ML Project
    - Frame-to-frame bacteria counting
    - Automatic dataset generation - stable diffusion, DINOv3, SAM, VEO
    - Sample collection
    - Sample / slide prep
    - automated microscope stage - openflexure
    - epifluorescense microscope - yellow filter paper, openflexure, blue led ring with diffuser
    - Evolutionary design optimization - isomorphic material topology optimization for 3D printed flexures, minimize creep
- General meeting on Friday to recruit and split new/interested members into modules

# 2025-09-05 Leadership Planning Meeting
- Alec, Preston, David, Sergio, Matthew
- Discussed URC Project tasks and requirements
- Highlighted URC requirements document
- Module Structure:
    - Rover (Frame and drivetrain, Matthew)
    - Autonomy (Control and autonomy software, Preston)
    - Arm (Mechanical design, David)
    - Science (Sampling and laboratory work, Alec)
- Missions:
    - Science (life detection)
    - Delivery (carry objects to astronauts)
    - Equipment servicing (carry objects, type on keyboard)
    - Autonomy (GPS and ArUco, autonomous navigation, object detection)
- Requirements:
    - 5kg payload arm
    - arm types on keyboard
    - arm reaches 1.5m (when mounted)
    - sci module can dig >10cm
    - sci module can identify signs of life
    - sci module can store sample
    - weight < 50kg
    - Range 2 km
    - 30 minute battery, 4x.
