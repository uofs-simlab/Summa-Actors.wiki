# CIROH Developers Conference

The workshop on Using Actors for Parallelization in Hydrology will have a mix of interactive use of SUMMA-Actors to allow users to get a feel for how to use the actor model in practice, and for how to get started with the Sundials suite of solvers. One aspect we want to stress is that although this workshop has focus on a specific model, we invite you to think about how the actor model and Sundials solvers can be applied to your individual workflows and the broader nextGEN community. For the interactive part of the workshop we will be setting walking through using SUMMA-Actors early in the workshop, then as users get the opportunity to use and play around with the model, we will cover the high-level aspects of the actor model and sundials. 

## Note For Those Who Attended
The scripts for building Summa-Actors on the CIROH Could Service have been moved to Summa-Actors/utils/ciroh_build_scripts. If you would like to use Summa-Actors on the CIROH cloud, move the ciroh_build_scripts folder to Summa-Actors/build, and follow the instructions below.

## Getting Started with Summa-Actors
For this workshop there are two methods to get up and running with Summa-Actors. The first, is what we will be using for the live demo through  
the [CIROH Cloud Service](https://ciroh.awi.2i2c.cloud/). The second a docker image set up with all the tools to get started.

### CIROH Cloud Service

#### Compiling Summa-Actors
1. Navigate to https://ciroh.awi.2i2c.cloud/
2. Choose server option - small
3. On the image dropdown, select: DevCon24 Workshop: Using Actors for Parallelization in Hydrology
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
A Docker image was created for this workshop with all the packaged software, and can be pulled from: https://hub.docker.com/repository/docker/kklenk/ciroh-workshop/general

#### Obtaining the Docker Image
There are two tagged version that correspond to the two major CPU architectures:

Macs with Apple Silicon (M-Series Processors)
 - docker pull kklenk/ciroh-workshop:arm

Most other machines (Intel/AMD):
 - docker pull kklenk/ciroh-workshop:x86

#### Connecting to the Docker image
1. Obtain the correct image for your machine from the instructions above
2. `docker run -itd (kklenk/ciroh-workshop:x86 or kklenk/ciroh-workshop:arm)`
3. View running docker images with: `docker ps`
 - The output should look like the following, copy the `CONTAINER ID`
```bash
docker ps
CONTAINER ID   IMAGE            COMMAND       CREATED          STATUS          PORTS     NAMES
14e35ab862ea   ciroh-workshop   "/bin/bash"   11 minutes ago   Up 11 minutes             angry_wright
```
4. Attach to the docker image: `docker attach YOUR_CONTAINER_ID` (YOUR_CONTAINER_ID=14e35ab862ea from the example above)

#### Compiling Summa-Actors
Once inside the docker container you should see you are in the `/code` directory

1. `cd Summa-Actors/build/v4_build_scripts`
2. `source ./build_v4_local.sh`
3. This will create a summa_actors.exe executable in `/code/Summa-Actors/bin/`


#### Running the Laugh-Tests
1. `cd /code/laugh_tests`
2. `python3 laugh_tests.py init`
3. `python3 laugh_tests.py run`


## More Information
The purpose of this workshop was to introduce you to a specific application of the Actor Model and the sundials suite of solvers in a hydrological application. We invite you to continue to experiment and ask specific questions in the workshop. The above is meant to get users up to speed quickly and introduce you to the basic workflow for setting up this software for running on larger clusters.

For specific usability instructions please visit the Readme for the most up-to-date information, and this wiki for more specific information as it becomes available.




