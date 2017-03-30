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