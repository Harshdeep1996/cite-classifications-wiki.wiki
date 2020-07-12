- Once the user has setup the environment as mentioned in **Setting up the environment** document, then you can run the following scripts using the following command:

- Other links for reference are: https://henning.kropponline.de/2016/09/17/running-pyspark-with-virtualenv/

## Run `get_data`, `get_generic_tmpl`
1. The `get_data` script allows the user to get the citations based on the wikipedia dump.
2. The citations which you get from the `get_data.py` script -- need to be uniformed in order to play with them. This script makes them conform to a new template.
```
PYSPARK_PYTHON=<path-to-home-directory>/.conda/envs/nltk_env/bin/python spark-submit --master yarn --driver-memory 32G --num-executors 20 --executor-memory 16G --executor-cores 6 --conf spark.executorEnv.PYTHON_EGG_CACHE="./.python-eggs/" --conf spark.executorEnv.PYTHON_EGG_DIR="./.python-eggs/" --conf spark.driverEnv.PYTHON_EGG_CACHE="./.python-eggs/" --conf spark.driverEnv.PYTHON_EGG_DIR="./.python-eggs/" --conf spark.yarn.appMasterEnv.NLTK_DATA=./ --conf spark.executorEnv.NLTK_DATA=./ --archives nltk_env.zip#NLTK,tokenizers.zip#tokenizers,taggers.zip#taggers --py-files helpers.py,const.py --packages com.databricks:spark-xml_2.10:0.3.5 get_generic_tmpl.py
```

## Run `get_citation_keys`
1. The `get_citation_keys` script breaks the citations down into a dictionary and forms a DataFrame for easier access.
```
spark-submit --master yarn --driver-memory 32G --num-executors 20 --executor-memory 16G --executor-cores 6 get_citation_keys.py
```

## Run `get_content`
1. This scripts allows you to get content for each page.
```
spark-submit --master yarn --driver-memory 32G --num-executors 20 --executor-memory 16G --executor-cores 6 --packages com.databricks:spark-xml_2.11:0.8.0 get_content.py
```

## Run `features/extract_nlp_features`
1. This script allows for a citation to generate features by taking into account the corresponding content based from the Wikipedia dump.
```
PYSPARK_DRIVER_PYTHON=`which python` PYSPARK_PYTHON=<path-to-python-in-environment> spark-submit --master yarn  --driver-memory 32G --num-executors 40 --executor-memory 32G --executor-cores 2 --conf spark.yarn.appMasterEnv.PYSPARK_PYTHON=<path-to-python-in-environment>--conf spark.executorEnv.PYTHON_EGG_CACHE="/tmp/" --conf spark.executorEnv.PYTHON_EGG_DIR="/tmp/" --conf spark.driverEnv.PYTHON_EGG_CACHE="/tmp/" --conf spark.driverEnv.PYTHON_EGG_DIR="/tmp/" --conf spark.yarn.appMasterEnv.NLTK_DATA=./ --conf spark.executorEnv.NLTK_DATA=./ --archives nltk_env.zip#NLTK,tokenizers.zip#tokenizers,taggers.zip#taggers --py-files helpers.py,const.py --packages com.databricks:spark-xml_2.10:0.3.5,com.databricks:spark-csv_2.10:1.5.0 extract_nlp_features.py
```

## Run `features/get_dataset_features`
1. This script allows you to join the features you generated from the script above with any table which contains the ids and citations. This is also useful to make it more accessible by breaking down the features into separate columns.
```
spark-submit --master yarn  --driver-memory 32G --num-executors 40 --executor-memory 32G --executor-cores 2  --conf spark.executorEnv.PYTHON_EGG_CACHE="/tmp/" --conf spark.executorEnv.PYTHON_EGG_DIR="/tmp/" --conf spark.driverEnv.PYTHON_EGG_CACHE="/tmp/" --conf spark.driverEnv.PYTHON_EGG_DIR="/tmp/"  --packages com.databricks:spark-xml_2.10:0.3.5,com.databricks:spark-csv_2.10:1.5.0 get_dataset_features.py
```

## Run `get_selected_newspapers`
1. This scripts allows you to get citations based on the top level domain (TLD) of the URL feature derived from `get_citation_keys.py` script and labels them as `newspaper` citations.
```
PYSPARK_PYTHON=<path-to-python-in-environment> spark-submit --master yarn --archives env_1.zip#ENV_1 get_selected_newspapers.py
```

## Run `get_test_data`
1. This script allows you to get a small random set of citations for testing.
```
spark-submit --master yarn --driver-memory 32G --num-executors 20 --executor-memory 16G --executor-cores 6 --packages com.databricks:spark-xml_2.10:0.3.5,com.databricks:spark-csv_2.10:1.5.0 get_test_data.py
```

## Run `features/filter_contents`
1. This script allows you to filter contents from a Wikipedia dump based on a file which should have the ids and citations which act as filter.
```
spark-submit --master yarn --driver-memory 32G --num-executors 40 --executor-memory 32G --executor-cores 2 --packages com.databricks:spark-xml_2.10:0.3.5,com.databricks:spark-csv_2.10:1.5.0 filter_contents.py
```