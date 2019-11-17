- Once the user has setup the environment as mentioned in **Setting up the environment** document, then you can run the following scripts using the following command:

- Other links for reference are: https://henning.kropponline.de/2016/09/17/running-pyspark-with-virtualenv/

## Run `get_data`, `get_generic_tmpl`

```
PYSPARK_PYTHON=/home/harshdee/.conda/envs/nltk_env/bin/python spark-submit --master yarn --driver-memory 32G --num-executors 20 --executor-memory 16G --executor-cores 6 --conf spark.executorEnv.PYTHON_EGG_CACHE="./.python-eggs/" --conf spark.executorEnv.PYTHON_EGG_DIR="./.python-eggs/" --conf spark.driverEnv.PYTHON_EGG_CACHE="./.python-eggs/" --conf spark.driverEnv.PYTHON_EGG_DIR="./.python-eggs/" --conf spark.yarn.appMasterEnv.NLTK_DATA=./ --conf spark.executorEnv.NLTK_DATA=./ --archives nltk_env.zip#NLTK,tokenizers.zip#tokenizers,taggers.zip#taggers --py-files helpers.py,const.py --packages com.databricks:spark-xml_2.10:0.3.5 get_generic_tmpl.py
```

## Run `get_citation_keys`

```
spark-submit --master yarn --driver-memory 32G --num-executors 20 --executor-memory 16G --executor-cores 6 get_citation_keys.py
```

## Run `get_selected_newspapers`

```
PYSPARK_PYTHON=./ENV_1/env_1/bin/python spark-submit --conf spark.yarn.appMasterEnv.PYSPARK_PYTHON=./ENV_1/env_1/bin/python --master yarn --archives env_1.zip#ENV_1 get_selected_newspapers.py
```


## Run `get_test_data`

```
spark-submit --master yarn --driver-memory 32G --num-executors 20 --executor-memory 16G --executor-cores 6 --packages com.databricks:spark-xml_2.10:0.3.5,com.databricks:spark-csv_2.10:1.5.0 get_test_data.py
```

## Run `features/filter_contents`

```
spark-submit --master yarn --driver-memory 32G --num-executors 40 --executor-memory 32G --executor-cores 2 --packages com.databricks:spark-xml_2.10:0.3.5,com.databricks:spark-csv_2.10:1.5.0 filter_contents.py
```

## Run `features/extract_nlp_features`

```
PYSPARK_DRIVER_PYTHON=`which python` PYSPARK_PYTHON=./NLTK/nltk_env/bin/python spark-submit --master yarn  --driver-memory 32G --num-executors 40 --executor-memory 32G --executor-cores 2 --conf spark.yarn.appMasterEnv.PYSPARK_PYTHON=./NLTK/nltk_env/bin/python --conf spark.executorEnv.PYTHON_EGG_CACHE="/tmp/" --conf spark.executorEnv.PYTHON_EGG_DIR="/tmp/" --conf spark.driverEnv.PYTHON_EGG_CACHE="/tmp/" --conf spark.driverEnv.PYTHON_EGG_DIR="/tmp/" --conf spark.yarn.appMasterEnv.NLTK_DATA=./ --conf spark.executorEnv.NLTK_DATA=./ --archives nltk_env.zip#NLTK,tokenizers.zip#tokenizers,taggers.zip#taggers --py-files helpers.py,const.py --packages com.databricks:spark-xml_2.10:0.3.5,com.databricks:spark-csv_2.10:1.5.0 extract_nlp_features.py
```

## Run `features/get_dataset_features`

```
spark-submit --master yarn  --driver-memory 32G --num-executors 40 --executor-memory 32G --executor-cores 2  --conf spark.executorEnv.PYTHON_EGG_CACHE="/tmp/" --conf spark.executorEnv.PYTHON_EGG_DIR="/tmp/" --conf spark.driverEnv.PYTHON_EGG_CACHE="/tmp/" --conf spark.driverEnv.PYTHON_EGG_DIR="/tmp/"  --packages com.databricks:spark-xml_2.10:0.3.5,com.databricks:spark-csv_2.10:1.5.0 get_dataset_features.py
```