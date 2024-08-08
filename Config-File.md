# Configuration

## Summa-Actors config file (-c option)
The configuration file for SUMMA-Actors can be generated after compiling Summa-Actors with `summa_actors.exe --gen-config`. Below is the default output that is obtained from running the --gen-config command.


```json
{
  "Distributed_Settings": {
    "distributed_mode": false,
    "port": -9999,
    "total_hru_count": -9999,
    "num_hru_per_batch": -9999,
    "load_balancing": false,
    "num_nodes": -9999,
    "servers_list": [
      {
        "hostname": "host_1"
      },
      {
        "hostname": "host_2"
      },
      {
        "hostname": "host_3"
      }
    ]
  },
  "Summa_Actor": {
    "max_gru_per_job": 250,
    "log_dir": ""
  },
  "File_Access_Actor": {
    "num_partitions_in_output_buffer": 16,
    "num_timesteps_in_output_buffer": 500
  },
  "Job_Actor": {
    "file_manager_path": "/home/username/summa_file_manager",
    "max_run_attempts": 1,
    "data_assimilation_mode": false,
    "batch_size": 10
  },
  "HRU_Actor": {
    "print_output": true,
    "output_frequency": 1000,
  }
}
``` 

### Distributed Settings
- `"distributed_mode": false`: Run Summa-Actors in a client-server model to create an ad-hoc cluster.

- `"port": -9999`: Port number for when Summa-Actors is run in distributed mode.

- `"total_hru_count": -9999`: Total number of HRUs to compute when distributed mode is enabled. The server actor will assemble the batches based of this value.

- `"num_hru_per_batch": -9999`: The number of HRUs to assemble in the batches that will be distributed to clients.

- `"load_balancing": false`: When data assimilation & distributed mode is enabled, the nodes involved can attempt to balance the load of the HRUs to avoid an imbalanced computation 

- `"num_nodes": -9999`: The total number of nodes that are involved when data assimilation mode & distributed mode. If data assimilation mode is not enabled the number of nodes DOES NOT need to be fixed, and nodes can connect and disconnect dynamically.

- `"servers_list": []`: The initial list of servers and backup servers that the client will establish a connection with when distributed mode is enabled.

### Summa Actor Settings
- `"max_gru_per_job": 250`: This option sets how many HRUs can be run at a single time. For example if the user attempts to run 500 HRUs, then  a value of 250 will result in the HRUs being computed in 2 separate batches/jobs.

- `"log_dir": ""`: The location for SUMMA-Actors to write information about successful and failed GRUs. This is a csv file that will contain the tolerances used, and if a failure, the error code and error message.

### File Access Actor Settings
- `"num_partitions_in_output_buffer": 16`: To reduce the straggler effect, the output can be segregated into partitions so that portions of the output stored in RAM can be output to file while other partitions are being simultaneously filled. The purpose of this option is to reduce having all HRUs freeze while file writes are being performed.
  
- `"num_timesteps_in_output_buffer": 500`: This is the number of timesteps that an HRU can store in RAM before needing its data written to file. A value of 500 will generally provide the best performance, while using reasonable amounts of memory. 

### Job Actor Settings
- `"file_manager_path": "/home/username/summa_file_manager"`:
- `"max_run_attempts": 1`:
- `"data_assimilation_mode": false`:
- `"batch_size": 10`:

### HRU Actor Settings
- `"print_output": true`: Setting for each HRU to print which timestep it is currently at
- `"output_frequency": 1000`: The frequency in which HRUs will print what timestep they are currently at



## Local Parameters File (Referred to through the file manager)

### Adjusting sundials tolerance

To adjust the tolerances of sundials add the following to the bottom of the localParamInfo.txt file.
```
relTolTempCas             |       1.0d-4 |       1.0d-3 |       1.0d-3  
relTolTempVeg             |       1.0d-4 |       1.0d-3 |       1.0d-3  
relTolWatVeg              |       1.0d-4 |       1.0d-3 |       1.0d-3  
relTolTempSoilSnow        |       1.0d-4 |       1.0d-3 |       1.0d-3  
relTolWatSnow             |       1.0d-4 |       1.0d-3 |       1.0d-3
relTolMatric              |       1.0d-4 |       1.0d-3 |       1.0d-3  
relTolAquifr              |       1.0d-4 |       1.0d-3 |       1.0d-3
absTolTempCas             |       1.0d-4 |       1.0d-3 |       1.0d-3  
absTolTempVeg             |       1.0d-4 |       1.0d-3 |       1.0d-3  
absTolWatVeg              |       1.0d-4 |       1.0d-3 |       1.0d-3  
absTolTempSoilSnow        |       1.0d-4 |       1.0d-3 |       1.0d-3  
absTolWatSnow             |       1.0d-4 |       1.0d-3 |       1.0d-3
absTolMatric              |       1.0d-4 |       1.0d-3 |       1.0d-3
absTolAquifr              |       1.0d-4 |       1.0d-3 |       1.0d-3
```
The first column with values is the only one that matters, the second and third column are needed for the program to work, however, they are part of a future feature to have a min and max tolerance. 

### Additional IDA settings

```
idaMaxOrder              |        5.0000 |             |
idaMaxInternalSteps      |               |             |
idaInitStepSize          |               |             |
idaMinStepSize           |               |             |
idaMaxStepSize           |               |             | 
idaMaxErrTestFail        |               |             |
```
