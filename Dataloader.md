# the Dataloader

here is a simple example how to use the LID-DS dataloader with LID-DS-2019 or LID-DS-2021

```python
# import
from dataloader.dataloader_factory import dataloader_factory

# iterate the data
dataloader = dataloader_factory(path_to_scenario)

for recording in dataloader.training_data():
  for syscall in recording.syscalls():
    print(syscall.process_name() + " called " + syscall.name())
```