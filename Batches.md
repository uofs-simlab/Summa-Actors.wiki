# Batches

Files:
- batch.hpp
- batch.cpp
- batch_container.hpp
- batch_container.cpp

When running in async_mode, Summa-Actors can separate the HRUs to compute into batches. A batch is implemented as a class and a container class helps manage their completion. In short a batch has the information that is required for a job_actor to carry out that batch