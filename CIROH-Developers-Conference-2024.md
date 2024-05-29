# CIROH Developers Conference

The workshop on Using Actors for Parallelization in Hydrology will have a mix of interactive use of SUMMA-Actors to allow users to get a feel for how to use the actor model in practice, and for how to get started with the Sundials suite of solvers. One aspect we want to stress is that although this workshop has focus on a specific model, we invite you to think about how the actor model and Sundials solvers can be applied to your individual workflows and the broader nextGEN community. For the interactive part of the workshop we will be setting walking through using SUMMA-Actors early in the workshop, then as users get the opportunity to use and play around with the model, we will cover the high-level aspects of the actor model and sundials. 

## Getting Started with Summa-Actors
For this workshop there are two methods to get up and running with Summa-Actors. The first, is what we will be using for the live demo through  
the [CIROH Cloud Service](https://ciroh.awi.2i2c.cloud/). The second a docker image set up with all the tools to get started.

### CIROH Cloud Service

#### Compiling Summa-Actors
1. Navigate to https://ciroh.awi.2i2c.cloud/
  - Note Sign up may be required
2. Choose server option - small
3. On the image dropdown, select "other"
4. In the custom image box input: quay.io/benlee7411/devcon24:kklenk
5. Click start at the bottom to start the server
6. Now within the "launcher' screen, open a terminal
7. Within the terminal complete the following steps:
  - git clone https://github.com/uofs-simlab/Summa-Actors.git
  - cd Summa-Actors/build
  - git clone -b develop https://github.com/KyleKlenk/summa.git
  - cd ciroh_build_scripts
  - Run: source ./build.sh
8. This will compile Summa-Actors and automatically setup the environment for running the laugh tests. A successful compile should result in a summa_actors.exe binary in the Summa-Actors/bin folder

#### Running Summa-Actors
1. cd ~
2. git clone https://git.cs.usask.ca/numerical_simulations_lab/hydrology/laugh_tests.git
3. cd laugh_tests
4. Edit `test_settings.json` to the following. Ensure that the Executables field points to the summa_actors.exe file in relationship to your environment.
```json
{
    "Test_List": ["all"],

    "Solver": "ida",

    "Executables": ["/home/jovyan/Summa-Actors/bin/summa_actors.exe"]
}
```
5. Run `python3 laugh_tests.py init`
6. Run `python3 laugh_tests.py run`
7. That is it you should now be running Summa-Actors!


### Docker 


