### QED Kube deploy and dev setup
#### Updated: 07/05/2019
------------------------------------------------------------------------------------------------

##### QED_Kube Dev Setup:
The qed_kube repo is setup to run Django and Flask through an IDE, in a very similar manner to the docker_compose qed repo. All the examples described below were run through PyCharm, if a different IDE is being used some of the details will be a little different.

###### Django:
In qed, we would run Django using the settings_local Django settings module. In qed_kube, django is run with settings_kube Django settings module. In PyCharm:
1) Open Run/Debug Configurations
2) Add new Python configuration
3) Set the config to the following, where ROOT is the absolute path to the root directory of qed_kube (ex: C:\git\qed_kube).
```
Script Path: ROOT\qed_django\manage.py
Parameters: runserver 8000
Environment variables: DJANGO_SETTINGS_MODULE=settings_kube
Working directory: ROOT\qed_django
```

###### Flask:
Flask is run the same way in qed_kube as it is run from qed. In PyCharm:
1) Open Run/Debug Configurations
2) Add new Python configuration
3) Set the config to the following, where ROOT is the absolute path to the root directory of qed_kube (ex: C:\git\qed_kube).
```
Script Path: ROOT\flask_qed\flask_cgi.py
Working directory: ROOT\flask_qed
```

###### External Tools (Celery, Redis, MongoDB):
Under File > Settings > Tools > External Tools, click the + icon. Fill in name and description, use the following (WINDOWS example):

| tool | program | arguments | working directory | 
| ---- | ---- | ---------- | --------------- | 
| Celery |C:\Users\\%USERNAME%\\.conda\envs\qed-dev_3.7\Libs\Scripts\celery.exe|worker -A celery_cgi -Q qed --loglevel=DEBUG --pool=solo -n qed_worker | C:\git\qed_kube\flask_qed |
| Redis | C:\Program Files\Redis\redis-server.exe |  | C:\Program Files\Redis |
| MongoDB | C:\Program Files\MongoDB\Server\3.4\bin\mongod.exe |  | C:\Program Files\MongoDB\Server\3.4\bin |

Now, under Tools > External Tools, each of your added external tools will be listed. Clicking on them will execute the tool and provide the output to the run console. Multiple tools can be run in parallel, along with python run/debug configurations.

###### Summary
With this setup, most of the qed_kube stack can be run locally (with the exception of dask, dotnetcore, and some other app specific services).

##### QED_Kube Deploy Setup:
Deployment scripts have been created to aid in standing up the qed_kube stack to a kubernetes cluster, single or multiple node. Depending on the deployment environment some aspects may require alterations to the directions provided here, but a qed_kube deploy to a single node kubernetes cluster (such as Minikube or Minishift) should work without alteration.

After successfully completing the setup of a single node cluster, which will update the kubectl configuration file to utilize the single node cluster, the deployment scripts can be run as follows:
```shell
sh qed-start.sh
```
qed-start.sh takes one argument which can be "local", "aws", or "azure" ("azure" has not yet been implemented). This shell script will complete all necessary commands to stand up the qed_kube stack. Each command grouping is executed through separate scripts, allowing for running a partial setup.

The argument to qed-start.sh is applied to the python qed_kube_setup.py script. The qed_kube.py script can be run by itself as:
```shell
python qed_kube_setup.py -d local
```
where the -d argument tag options are the same as listed above. This python script copies the yml configuration files from the backups directory into the root, and updates all volumes for the specified deployment environment. For a local deployment, this entails updating all relative hostPaths to absolute paths from the qed_kube repos root directory. This method also handles differences in path structure for different OS types.

For an aws deploy, the deployment hostPaths are replaced with AWSElasticBlockStore and a corresponding volumeID. To properly utilize this feature, the AWS EBS volumes must already exist prior to attempting to deploy the kubernetes volume. The volume will be given a volumeID upon creation, this ID needs to be added to aws_ebs_volumes.json, located in the qed_kube root, for the volume name assocated with that volume.

The remaining shell scripts all run kubectl commands for creating kubernetes resources by group. 
* qed-volume-start.sh - creates the persistentVolumes and persistentVolumeClaims used by redis, mongoDB and postgres.
* qed-service-start.sh - creates all the deployment services, specifying which ports are used to access the deployment.
* qed-deploy-start.sh - creates all the statefulsets and deployments for qed_kube.

If the kubectl command are run manually, the order for the volumes and services is not important. Some of the deployments do require certain kubernetes resources to have already been created. For example, qed_nginx deployment requires that the services for qed_django and qed_flask already exist, as those services configuration details are used by the qed_nginx deploy on startup. There are other deployment dependencies that must be addressed if manually creating the deployment resources.

###### Additional Requirements
SSL Certs - To properly stand up the qed_nginx deployment, and be able to access the qed_kube stack, certs will need to exist in the mounted volume path in the qed_nginx deployment yml. Attempting to create the resource will succeed, but the logs will show that startup failed due to missing certs that are required in the nginx.config.

Django-Secrets - Django is started the same way as a production deploy, so requires the django secrets files that are not included in the github repo.

