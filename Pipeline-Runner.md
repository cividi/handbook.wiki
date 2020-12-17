## Epic: As a data engineer I want to run repeatable analysis pipelines on a suitable runner.

Docker image: [https://github.com/puckel/docker-airflow](https://github.com/puckel/docker-airflow)
Airflow official Docker images: [https://github.com/apache/airflow/blob/master/IMAGES.rst#airflow-docker-images](https://github.com/apache/airflow/blob/master/IMAGES.rst#airflow-docker-images)  
Suggestions for pipeline runner:  
* Airflow
* orchest

### Airflow
First article to read: [https://towardsdatascience.com/getting-started-with-airflow-using-docker-cd8b44dbff98](https://towardsdatascience.com/getting-started-with-airflow-using-docker-cd8b44dbff98)  

How to run docker image with local storage/mounted volume:  
docker run -d -e AIRFLOW__CORE__FERNET_KEY='$FERNET_KEY -p 8080:8080 -v airflow-home:/usr/local/airflow/ puckel/docker-airflow webserver  
Use volumes: 
[https://docs.docker.com/storage/volumes/](https://docs.docker.com/storage/volumes/)  
Init db:  
docker exec -ti <coked id> bash  
airflow@573ef8908e96:~$ airflow initdb  


* Operators, Sensors and Hooks can be custom made, airflow documention you can find pre-defined ones. They are all derived from Base{Operator, Sensor, Hook}. 
* option for parametrized notebooks

### Orchest
* grid search
* limited support for types of databases, storage (has PostGRES, S3 bucket)

Proposal for schema/concept of pipelines and how to use pipeline runner for it:
![Concept_proposal](https://photos.google.com/share/AF1QipNjxm7LP4U1jud_3dyJiiqpnedqAWIGQh4Tf7v3xhuO5dMDxcBTVWJk9m2UBjkSRg/photo/AF1QipOatulgVVYRqsV-qcrUh14FM0JZylgIfiLM3fMT?key=LUZ0VG05MnlnbjhBMTQzVW04alExNVl5R3lYVm1B)