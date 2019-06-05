### The scripts in this repository are run on DLAB-EPFL cluster and are run using `Conda` packaging environment.

- Since, we are using external libraries such as `NLTK` for feature processing we will need to set up a conda environment and install the external packages which we are using in our project.

- The **spark version** used was _1.6_ with **Hadoop version** _2.3_ with **Python** _2.7_

```
$ conda create -n nltk_env --copy -y -q python=2.7.5 nltk pip
```

- Then one can activate the environment using the command below and install the external packages:

```
$ source activate nltk_env
$ pip install <name-of-package>
```

- Then one needs to copy these external libraries into the conda environment so that one can zip these and use them for `spark-submit` in the near future.

```
$ cp -r ~/.local/lib ~/.conda/envs/nltk_env/
```

-Then the user can zip these using the following:

```
$ cd ~/.conda/envs
$ zip -r ../../nltk_env.zip nltk_env
```

- For installing any custom/forked libraries from the [libraries](https://github.com/Harshdeep1996/cite-classifications-wiki/tree/master/libraries) folder - go inside the folder of the specific library and do the following:

```
$ python setup.py install --user
```