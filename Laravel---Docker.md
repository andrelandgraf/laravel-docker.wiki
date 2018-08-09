## What is Laravel and Docker?
This is a quick explanation of Laravel and Docker, how they work and what features they provide.<br/> 

For more information about Laravel, check out the offical [readme.md](https://github.com/laravel/laravel/blob/master/readme.md) of the Laravel GitHub repository. 

For more information about Docker, check out the [offical homepage](https://www.docker.com/). 

## Laravel

-	Open Source PHP Framework
-	Aims to make dev process pleasing without sacrificing quality
-	Uses the MVC (Model View Controller) Design Pattern 
-	Uses PHP Artisan CLI
        -    Creating database migration files and running migrations
        -    Create providers, events, jobs, form request, etc.
        -    Show routes
        -    Session commands
        -    Run Tinker
        -    Create Costum Commands
        -    Creating controllers and models:
```
    Php artisan make:controller PizzaController
    Php artisan make:model Pizza -m
```

-	Uses Eloquent ORM
        -    Makes querying & working with DB very easy
        -    We can stilll use raw SQL if needed
```
    $pizza = new Pizza;
    $pizza ->name = "Salami";
    //saves new pizza with name "Salami" to DB
    $pizza->save(); 
```
    a
-   Uses Blade Template Engine
    -   Simple & Powerful
    -	Control structures (if else, loops, etc)
    -	Can also use normal php tags (so you still can write php)
    -	Template Inheritance: Extend layouts easily
    -   Create custom components
-	Overall Laravel handles:
        -   Route Handling
        -	Security Handler (Cross Site protection etc.)
        -	Models & DB Migrations
        -	Views/Templates (Blade Template Engine)
        -	Authentication
        -	Sessions
        -	Compile Assets (SASS, etc.)
        -	Storage & File Management 
        -	Error Handling
        -	Unit Testing
        -	Email & Config
        -	Cache Handling

## Docker

See [get-started tutorial](https://docs.docker.com/get-started/) on doc.docker.com

```
## List Docker CLI commands
docker
docker container --help

## Display Docker version and info
docker --version
docker version
docker info

## Execute Docker image
docker run hello-world

## List Docker images
docker image ls

## List Docker containers (running, all, all in quiet mode)
docker container ls
docker container ls --all
docker container ls -aq

```

***Docker File***

For more information to the Docker File see [this dev guide](https://docs.docker.com/develop/develop-images/dockerfile_best-practices/#volume).

Dockerfile defines what goes on in the environment inside your container. Access to resources like networking interfaces and disk drives is virtualized inside this environment, which is isolated from the rest of your system, so you need to map ports to the outside world, and be specific about what files you want to “copy in” to that environment. However, after doing that, you can expect that the build of your app defined in this Dockerfile behaves exactly the same wherever it runs.

```
# Use an official Python runtime as a parent image
FROM python:2.7-slim

# Set the working directory to /app
WORKDIR /app

# Copy the current directory contents into the container at /app
ADD . /app

# Install any needed packages specified in requirements.txt
RUN pip install --trusted-host pypi.python.org -r requirements.txt

# Make port 80 available to the world outside this container
EXPOSE 80

# Define environment variable
ENV NAME World

# Run app.py when the container launches
CMD ["python", "app.py"]

```

##Docker Compose

For more information see [Docker.com/compose](https://docs.docker.com/compose/)

In a distributed application, different pieces of the app are called “services.” For example, if you imagine a video sharing site, it probably includes a service for storing application data in a database, a service for video transcoding in the background after a user uploads something, a service for the front-end, and so on.

Services are really just “containers in production.” A service only runs one image, but it codifies the way that image runs—what ports it should use, how many replicas of the container should run so the service has the capacity it needs, and so on. Scaling a service changes the number of container instances running that piece of software, assigning more computing resources to the service in the process.

Luckily it’s very easy to define, run, and scale services with the Docker platform -- just write a docker-compose.yml file.

A docker-compose.yml file is a YAML file that defines how Docker containers should behave in production.

```
version: '3'
services:
  web:
    build: .
    # maps port 5000 on the host to web's port 5000
    ports:
    - "5000:5000"
    volumes:
    - .:/code
    - logvolume01:/var/log
    links:
    - redis
  redis:
    image: redis
volumes:
  logvolume01: {}
```

##Laradock

A github repo and a supportive [community](http://laradock.io) to get going with a pre-configured docker-laravel environment.