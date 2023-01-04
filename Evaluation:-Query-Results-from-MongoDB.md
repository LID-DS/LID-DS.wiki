This Wiki gives a simple overview. See [examples_queries.py](https://github.com/LID-DS/LID-DS/blob/master/algorithms/evaluation/example_queries.py) for more complex queries.

## Prerequisite: Save experiment result to a MongoDB

After running your experiment (see [example_main.py](https://github.com/LID-DS/LID-DS/blob/master/algorithms/example_main.py) for an up-to-date example) you can save the results in a MongoDB.

```python
"""
file: example_main.py
Example execution of LIDS Framework
"""
import datetime
from algorithms.ids import IDS
from algorithms.persistance import save_to_mongo
from algorithms.features.impl.max_score_threshold import MaxScoreThreshold
from algorithms.decision_engines.lstm import LSTM
from algorithms.features.impl.ngram import Ngram
from dataloader.dataloader_factory import dataloader_factory
from algorithms.features.impl.int_embedding import IntEmbedding
from dataloader.direction import Direction

LID_DS_BASE_PATH = "/path/to/Datasets"
LID_DS_VERSION = "LID-DS-2019"
SCENARIO_NAME = "CVE-2017-7529"
scenario_path = f"{LID_DS_BASE_PATH}/{LID_DS_VERSION}/{SCENARIO_NAME}"
dataloader = dataloader_factory(scenario_path, Direction.BOTH)

ngram = Ngram(thread_aware=True, feature_list=[IntEmbedding()], ngram_length=10)
lstm = LSTM(input_vector=ngram, distinct_syscalls=40, input_dim=20, epochs=10, hidden_layers=10)
final_bb = MaxScoreThreshold(feature=lstm)
ids = IDS(
    data_loader=dataloader,
    resulting_building_block=final_bb,
    plot_switch=False
)

results = ids.detect().get_results()

# enrich results with configuration and save to MongoDB
results['config'] = ids.get_config_tree_links()
results['scenario'] = SCENARIO_NAME
results['dataset'] = LID_DS_VERSION
results['algorithm'] = lstm.name
results['direction'] = dataloader.get_direction_string()
results['date'] = str(datetime.datetime.now().date())

save_to_mongo(results)
```

Before you run your experiments, export the environment variables for MongoDB 
```shell
LID_DS_MONGO_IP=127.0.0.1 LID_DS_MONGO_USER=myuser LID_DS_MONGO_PW=secret  python example_main.py
```

The result will have the following format
<details>
  <summary>Show: example result JSON document </summary>

```json
{
  "_id": {
    "$oid": "6383a37bf8bad1f0382ff4bd"
  },
  "false_positives": 49,
  "true_positives": 531,
  "true_negatives": 99029,
  "false_negatives": 1313,
  "correct_alarm_count": 10,
  "exploit_count": 100,
  "detection_rate": 0.10,
  "consecutive_false_positives_normal": 20,
  "consecutive_false_positives_exploits": 15,
  "recall": 0.7702182324648966,
  "precision_with_cfa": 0.9064112678155991,
  "precision_with_syscalls": 0.7668572011881517,
  "f1_cfa": 0.9957673680027453,
  "algorithm": "LSTM",
  "config": {
    "nodes": [
      {
        "name": "MaxScoreThreshold",
        "id": "0x7f1422ba4af0"
      },
      {
        "name": "LSTM",
        "id": "0x7f1422f47850",
        "config": {
          "distinct_syscalls": 40,
          "input_dim": 20,
          "epochs": 10,
          "hidden_layers": 1,
          "hidden_dim": 64,
          "batch_size": 1,
          "model_path": "Models/",
          "force_train": false
        }
      },
      {
        "name": "Ngram",
        "id": "0x7f1422f47fd0",
        "config": {
          "thread_aware": true,
          "ngram_length": 10
        }
      },
      {
        "name": "IntEmbedding",
        "id": "0x7f1422f47d00",
        "config": {
          "building_block": null
        }
      },
      {
        "name": "SyscallName",
        "id": "0x7f1422f478b0"
      }
    ],
    "links": [
      {
        "source": "0x7f1422ba4af0",
        "target": "0x7f1422f47850"
      },
      {
        "source": "0x7f1422f47850",
        "target": "0x7f1422f47fd0"
      },
      {
        "source": "0x7f1422f47fd0",
        "target": "0x7f1422f47d00"
      },
      {
        "source": "0x7f1422f47d00",
        "target": "0x7f1422f478b0"
      }
    ]
  },
  "scenario": "CVE-2017-7529",
  "dataset": "LID-DS-2021",
  "direction": "both"
}
```
</details>

## Query experiment results
[experiment_result_queries.py](https://github.com/LID-DS/LID-DS/blob/master/algorithms/evaluation/experiment_result_queries.py) contains functions to query the results. To get the previous example, you can use:

```python
"""
Find all results matching the specified algorithm, dataset and configurations
"""
from algorithms.evaluation.experiment_result_queries import ResultQuery
from dataloader.direction import Direction
from tabulate import tabulate

lstm_config_aliases = {
    "LSTM": {
        "name": "MaxScoreThreshold",
        "input": [
            {
                "name": "LSTM",
                "hidden_layers": "hidden_layers",
                "input": [
                    {
                        "name": "Ngram",
                        "thread_aware": "thread_aware",
                        "ngram_length": "ngram_length"
                    }
                ],
            },
        ],
    },
}
lstm_features = {
    "LSTM": ["MaxScoreThreshold", "LSTM", "Ngram", "IntEmbedding"],
}
where = {
    "ngram_length": 10,
    "$and": [
        {"false_positives": {"$lt": 50}},
        {"false_positives": {"$gt": 5}}
    ]
}

results = ResultQuery(collection_name="experiments_test").find_results(
    algorithms=["LSTM"],
    scenarios=["CVE-2017-7529", "CVE-2014-0160"],
    directions=[Direction.BOTH],
    features=lstm_features,
    features_exact_match=False,
    config_aliases=lstm_config_aliases,
    where=where
)

print(tabulate(results, headers="keys", tablefmt="github"))
```
| false_positives | true_positives | true_negatives | false_negatives | correct_alarm_count | exploit_count | detection_rate | consecutive_false_positives_normal  | consecutive_false_positives_exploits | recall    | precision_with_cfa | precision_with_syscalls |    f1_cfa | algorithm   | scenario      | dataset     | direction | hidden_layers | thread_aware | ngram_length |
|-----------------|----------------|----------------|-----------------|---------------------|---------------|----------------|-------------------------------------|--------------------------------------|-----------|--------------------|-------------------------|-----------|-------------|---------------|-------------|-----------|---------------|--------------|--------------|
| 49              | 531            | 99029          | 1313            | 10                  | 100           | 0.819418       | 20                                  | 15                                   | 0.770218  | 0.906411           | 0.906411                | 0.99576   | LSTM        | CVE-2017-7529 | LID-DS-2021 | both      | 1             | True         | 10           |
| 16              | 30             | 54124          | 3291            | 10                  | 100           | 0.976607       | 23                                  | 18                                   | 0.614252  | 0.0141245          | 0.722275                | 0.591236  | LSTM        | CVE-2014-0160 | LID-DS-2019 | both      | 1             | True         | 10           |
| 11              | 158            | 48433          | 3226            | 54                  | 100           | 0.739141       | 40                                  | 55                                   | 0.804706  | 0.772021           | 0.335053                | 0.0333462 | LSTM        | CVE-2014-0160 | LID-DS-2019 | both      | 1             | False        | 10           |
