These scripts have currently run been on the DLAB-EPFL cluster:

### Run `get_data`

`spark-submit --master yarn --driver-memory 32G --num-executors 20 --executor-memory 16G --executor-cores 6 --conf spark.executorEnv.PYTHON_EGG_CACHE="./.python-eggs/" --conf spark.executorEnv.PYTHON_EGG_DIR="./.python-eggs/" --conf spark.driverEnv.PYTHON_EGG_CACHE="./.python-eggs/" --conf spark.driverEnv.PYTHON_EGG_DIR="./.python-eggs/" --archives lupa.zip,wikiciteparser.zip --py-files regex-2019.03.09/dist/regex-2019.03.09-py2.7-linux-x86_64.egg,mwparserfromhell-0.5.2/dist/mwparserfromhell-0.5.2-py2.7-linux-x86_64.egg,const.py,helpers.py --packages com.databricks:spark-xml_2.10:0.3.5 get_data.py`

### Run `get_generic_tmpl`
- PYSPARK_PYTHON=/home/harshdee/sem-env/bin/python spark-submit --conf spark.yarn.appMasterEnv.PYSPARK_PYTHON=/home/harshdee/sem-env/bin/python --master yarn --driver-memory 32G --num-executors 20 --executor-memory 16G --executor-cores 6 --py-files helpers.py,const.py --archives sem-env.zip get_generic_tmpl.py

### Run `get_citation_keys`
- spark-submit --master yarn --driver-memory 32G --num-executors 20 --executor-memory 16G --executor-cores 6 get_citation_keys.py
