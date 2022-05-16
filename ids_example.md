- see file https://github.com/LID-DS/LID-DS/blob/master/algorithms/example_main.py 
- Here we will go through and explain this file.

at first some import we need here:
```python
from pprint import pprint
from datetime import datetime

from algorithms.decision_engines.stide import Stide
from algorithms.features.impl.int_embedding import IntEmbedding
from algorithms.features.impl.ngram import Ngram
from algorithms.ids import IDS
from dataloader.dataloader_factory import dataloader_factory
```

now some code to help us load the CVE-2017-7529 scenario of LID-DS-2021
```python
if __name__ == '__main__':

    # todo: change this to your base path
    lid_ds_base_path = "/home/grimmer/data"
    lid_ds_version = "LID-DS-2021"
    scenario_name = "CVE-2017-7529"
    scenario_path = f"{lid_ds_base_path}/{lid_ds_version}/{scenario_name}"        
    dataloader = dataloader_factory(scenario_path,direction=Direction.CLOSE) # just load < closing system calls for this example
```

now the features and algorithms we want to use:
- we want to build 7-grams of system call names
- then we want to use the STIDE algorithm for intrusion detection
```python
    ### features (for more information see Paper: "Improving Host-based Intrusion Detection Using Thread Information", International Symposium on Emerging Information Security and Applications (EISA), 2021)
    thread_aware = False
    window_length = 100
    ngram_length = 7

    ### building blocks    
    # first: map each systemcall to an integer
    int_embedding = IntEmbedding()
    # now build ngrams from these integers
    ngram = Ngram([int_embedding], thread_aware, ngram_length)
    # finally calculate the STIDE algorithm using these ngrams
    stide = Stide(ngram)
```

now we create an IDS object and tell it to do the intrusion detection
```python
### the IDS    
    ids = IDS(data_loader=dataloader,
            resulting_building_block=stide,
            create_alarms=False,
            plot_switch=True)

    print("at evaluation:")
    # threshold
    ids.determine_threshold()
    # detection
    ids.do_detection()
```

the intrusion detection is done, we can print the results and a plot with the anomaly scores
```python
    ### print results and plot the anomaly scores
    results = ids.performance.get_performance()
    pprint(results)
    now = datetime.now()  # datetime object containing current date and time    
    dt_string = now.strftime("%Y-%m-%d_%H-%M-%S")  # YY-mm-dd_H-M-S    
    ids.draw_plot(f"results/figure_{dt_string}.png")
```

Using the above configuration should lead to the following result. 
(consecutive alarms are also described in the paper "Improving Host-based Intrusion Detection Using Thread Information", International Symposium on Emerging Information Security and Applications (EISA), 2021)
```
{'consecutive_false_positives_exploits': 0,      # number of CFA from files with exploits
 'consecutive_false_positives_normal': 5,        # number of CFA from files without exploits
 'correct_alarm_count': 119,                     # number of files with exploit and marked as intrusion
 'detection_rate': 1.0,                     
 'exploit_count': 119,
 'f1_cfa': 0.9794238683127572,                   # f1 score based of consecutive alarms
 'false_negatives': 13746,                  
 'false_positives': 466,
 'precision_with_cfa': 0.9596774193548387,       # precision using consecutive alarms
 'precision_with_syscalls': 0.20341880341880342, # precision using system calls
 'recall': 1.0,
 'true_negatives': 847527,
 'true_positives': 201535}
```
The corresponding anomaly score plots should look like the following one.
The red areas in the lower part are those where an attack is expected.
![figure_2022-05-16_13-13-34](https://user-images.githubusercontent.com/17045229/168583829-d177e6c8-826d-43d0-a59e-b7c85ef53811.png)

