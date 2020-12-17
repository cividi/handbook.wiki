## Epic: As a data engineer I want to run repeatable analysis pipelines on a suitable runner.

Docker image: [https://github.com/puckel/docker-airflow](https://github.com/puckel/docker-airflow)
Airflow official Docker images: [https://github.com/apache/airflow/blob/master/IMAGES.rst#airflow-docker-images](https://github.com/apache/airflow/blob/master/IMAGES.rst#airflow-docker-images)  
Suggestions for pipeline runner:  
* Airflow
* orchest

### Airflow
First article to read: [https://towardsdatascience.com/getting-started-with-airflow-using-docker-cd8b44dbff98](https://towardsdatascience.com/getting-started-with-airflow-using-docker-cd8b44dbff98)  

How to run docker image with local storage/mounted volume:

```sh
docker run -d -e AIRFLOW__CORE__FERNET_KEY='$FERNET_KEY -p 8080:8080 -v airflow-home:/usr/local/airflow/ puckel/docker-airflow webserver  
```

Use volumes: 
[https://docs.docker.com/storage/volumes/](https://docs.docker.com/storage/volumes/)  

Init db:
```sh  
docker exec -ti <coked id> bash
airflow@573ef8908e96:~$ airflow initdb 
```

Test task:
```sh
airflow test Helloworld task_5 2016-04-15
```

* Operators, Sensors and Hooks can be custom made, airflow documention you can find pre-defined ones. They are all derived from Base{Operator, Sensor, Hook}. 
* option for parametrized notebooks

Articles:
* [https://michal.karzynski.pl/blog/2017/03/19/developing-workflows-with-apache-airflow/#:~:text=When%20you%20reload%20the%20Airflow,DAG%20listed%20in%20Airflow%20UI.&text=In%20order%20to%20start%20a,the%20progress%20of%20the%20run.](https://michal.karzynski.pl/blog/2017/03/19/developing-workflows-with-apache-airflow/#:~:text=When%20you%20reload%20the%20Airflow,DAG%20listed%20in%20Airflow%20UI.&text=In%20order%20to%20start%20a,the%20progress%20of%20the%20run.)
* [https://blog.insightdatascience.com/airflow-101-start-automating-your-batch-workflows-with-ease-8e7d35387f94](https://blog.insightdatascience.com/airflow-101-start-automating-your-batch-workflows-with-ease-8e7d35387f94)



### Orchest
* grid search
* limited support for types of databases, storage (has PostGRES, S3 bucket)

Proposal for schema/concept of pipelines and how to use pipeline runner for it:
[concept_proposal](https://photos.app.goo.gl/fSZf6LUtJuzZz5qz5)