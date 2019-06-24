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
TBD

### Add gitlab-ci configuration
TBD

### Configure github & gitlab to use the pipeline
TBD

### Add CD with AWS
TBD