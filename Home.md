In case one has issues working with the repository, please go through the following documents:

1. [Setting up the environment](https://github.com/Harshdeep1996/cite-classifications-wiki/wiki/Setting-up-environment-for-Spark-and-for-local-purposes) - This page lets you go step by step and set up the environment in which one can run this project/repository.

2. [Running the scripts](https://github.com/Harshdeep1996/cite-classifications-wiki/wiki/Running-the-scripts-using-%60spark-submit%60) - This page gives you the configuration and commands to run the required scripts on Spark Cluster. The current scripts have been run on Spark 1.6 with Hadoop 2.3.

3. [Generating the dataset](https://github.com/Harshdeep1996/cite-classifications-wiki/wiki/Generating-the-dataset-of-all-citations) - This page lets you go script by script in ordered sequence as to which script does what which helps you to generate the dataset.

4. [Extracting features of the dataset](https://github.com/Harshdeep1996/cite-classifications-wiki/wiki/Extracting-the-features-for-all-citations) - This page lets you go script by script in ordered sequence as to which script does what which helps you to extract the features.

Once the dataset is generated and features are extracted, you can execute the models such as Random Forest and Neural Networks which are in the [notebooks/models](https://github.com/Harshdeep1996/cite-classifications-wiki/tree/master/notebooks/models) path.

