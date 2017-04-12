# Docker
[Get started with Docker](https://docs.docker.com/engine/getstarted/)
[Docker hub](https://hub.docker.com)

## How-to: create a docker file launching a Python script
(parts from [Python docker library readme](https://github.com/docker-library/docs/blob/master/python/README.md))  
In a directory, create files : 
* helloworld.py :  `print "Hello, World!" `

* requirements.txt (left empty)

* Dockerfile
```dockerfile
FROM python:2-onbuild
CMD [ "python", "./your-daemon-or-script.py" ]
```
Then build and run the Docker image:

```dockerfile
$ docker build -t my-python-app .
$ docker run -it --rm --name my-running-app my-python-app
```

## Important command line in the project

### Build and run all services
* In directory Dockers, make this commands in this order:
``` export
$ export TOKEN=yourgithubtoken
```
```docker-compose up
$ docker-compose up
```

### Github retriever
* build
```build docker
$ docker build -t github_retriever_app .
```
* run
```run docker
$ docker run -e token=2je8dje98ekje0ekje0je... github_retriever_app `
```
* run and export file
```run docker get file
$ docker run -e token=... -v `pwd`/../csv_data:/usr/src/app/csv_data github_retriever_app
```
### Jira retriever
* build
``` build docker
$ docker build -t jira_retriever_app .
```
* run
```
$ docker run jira_retriever_app`
```
* run and export file
```run docker get file
$ docker run -v `pwd`/../csv_data:/usr/src/app/csv_data jira_retriever_app
```

### Docker commands
* stop all containers: `$ docker kill $(docker ps -q)`
* remove all containers: `$ docker rm $(docker ps -a -q)`
* remove all docker images : `$ docker rmi $(docker images -q)`

### Change project target
* change github repo : `$ export GITHUB_REPO="spring-projects/spring-amqp"`
* change jira project : `$ export JIRA_PROJECT="AMQP"`
* change jira api server : `$ export JIRA_SERVER="https://jira.spring.io"`
