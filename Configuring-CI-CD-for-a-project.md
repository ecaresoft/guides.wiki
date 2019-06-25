Setting up a project's CI/CD is easy, you just have to follow these steps:

1. Create a Dockerfile
2. Setup docker-compose
3. Add gitlab-ci configuration
4. Configure github & gitlab to use the pipeline
5. Add CD with AWS

### Create a Dockerfile
[Docker](https://www.docker.com/) is a container system used by many, and is needed to simplify our test environment. 

Creating a `Dockerfile` consist on detailing the steps needed to build our application and end up with a working environment. So setting up 

Some general guidelines:
* General structure:
  * Base image
  * Environment variables
  * Dependencies
  * Source
  * Start the application
* Order is important! Each line has a cache, so only when a file changes the next steps are rerun, the rest use the cache. So put the most likely to change files last.

Some examples of `Dockerfile`s:
* [Taxi Driver](https://github.com/ecaresoft/taxi-driver/blob/develop/Dockerfile) [Javascript/Node(Micro)]
* [Polaris](https://github.com/ecaresoft/polaris/blob/master/Dockerfile) [Elixir/Phoenix/ElasticSearch]
* [Apollo API](https://github.com/ecaresoft/apollo-api/blob/master/Dockerfile) [Elixir/Phoenix]
* [Apollo Front](https://github.com/ecaresoft/apollo/blob/master/Dockerfile) [Javascript/Node(Ember)]
* [Hermes](https://github.com/ecaresoft/hermes/blob/develop/Dockerfile) [Ruby/Rails]
* [Nimbo API](https://github.com/ecaresoft/nimbox-api/blob/develop/Dockerfile) [Ruby/Rails]
* [Ditto](https://github.com/ecaresoft/ditto/blob/develop/Dockerfile.build) [Java]

### Setup docker-compose
Once the core of the application is dockerized, you also need to add the different services that the
application needs to be able to function, such as the Database. For that, we use docker-compose to start
all of the services and link them together.

Some examples of `docker-compose.yml` files:
* [Taxi Driver](https://github.com/ecaresoft/taxi-driver/blob/develop/docker-compose.yml)
* [Hermes](https://github.com/ecaresoft/hermes/blob/develop/docker-compose.yml)
* [Ditto](https://github.com/ecaresoft/ditto/blob/develop/docker-compose.yml)
* [Polaris](https://github.com/ecaresoft/polaris/blob/master/docker-compose.yml)
* [Apollo API](https://github.com/ecaresoft/apollo-api/blob/master/docker-compose.yml)
* [Apollo Front](https://github.com/ecaresoft/apollo/blob/master/docker-compose.yml)

### Add gitlab-ci configuration
After the whole application is ready, you can then add a Pipeline using gitlab.

A `gitlab-ci.yml` file describes how each "stage" of your pipeline will work, generally we have 3 stages:
* build
* test
* deploy

To test your pipeline, you have to have your repo on gitlab. If your repo is on github, you'll have to 
mirror it.

### Configure github & gitlab to use the pipeline
TBD

### Add CD with AWS
TBD