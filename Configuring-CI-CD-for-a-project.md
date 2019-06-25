Setting up a project's CI/CD is easy, you just have to follow these steps:

1. [Create a Dockerfile](https://github.com/ecaresoft/guides/wiki/Configuring-CI-CD-for-a-project/_edit#1-create-a-dockerfile)
2. [Setup docker-compose](https://github.com/ecaresoft/guides/wiki/Configuring-CI-CD-for-a-project/_edit#1-create-a-dockerfile)
3. [Add gitlab-ci configuration](https://github.com/ecaresoft/guides/wiki/Configuring-CI-CD-for-a-project/_edit#1-create-a-dockerfile)
4. [Configure github & gitlab to use the pipeline](https://github.com/ecaresoft/guides/wiki/Configuring-CI-CD-for-a-project/_edit#1-create-a-dockerfile)
5. [Add CD with AWS](https://github.com/ecaresoft/guides/wiki/Configuring-CI-CD-for-a-project/_edit#1-create-a-dockerfile)

## 1. Create a Dockerfile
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

## 2. Setup docker-compose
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
* [Nimbo API](https://github.com/ecaresoft/nimbox-api/blob/develop/docker-compose.yml)

## 3. Add gitlab-ci configuration
After the whole application is ready, you can then add a Pipeline using gitlab.

#### Making the Pipeline
A `.gitlab-ci.yml` file describes how each "stage" of your pipeline will work, generally we have 3 stages:
* build
* test
* deploy


#### Running the Pipeline
To test your pipeline, you have to have your repo on gitlab.  

If your repo is on github, you'll have to mirror it.
1. Go to the [new project page](https://gitlab.com/projects/new) on gitlab
2. Click on "Import project"
3. Click on "Github"
4. List your Github Repositories
5. Find the Repo you want to import from the list
    * Make sure the dropdown has "ecaresoft" instead of your username
6. Click import
7. After the project is imported, go to the Repo page
8. Click on "Settings" > "Repository"
9. Expand the "Mirroring repositories" tab
10. Create a new pull mirror
    * Enter the repo url as: `https://USERNAME@github.com/ecaresoft/REPO.git` replacing `USERNAME` & `REPO` with
      their appropiate values
    * Select "Pull"
    * Select "Password"
    * Enter the password corresponding to the `USERNAME`
    * Set mirror user as your user
    * Check both "Overwrite diverged branches" & "Trigger pipelines for mirror updates" boxes
    * Click mirror repository

After your repo is on Gitlab, you'll have to configure the Runner to run the pipeline.
1. Go to your Repo page
2. Click on "Settings" > "CI/CD"
3. Expand the "Runners" tab
4. Disable "Shared Runners"
5. Enable 1 of our runners on the left.

To trigger the pipeline and see the results of your work, push to the Repo (to a branch that contains a `.gitlab-ci.yml`) and see the Job being run

If you are using a Mirror, Gitlab takes a while to make the Pull of your changes, you can trigger it manually
by clicking on the "Settings" > "Repo" > "Mirroring Repositories" and then click the "Refresh Icon" next to
the pull mirror.

On the next step we'll see how to configure it so pipelines are triggered automatically when a push to github
happens.

## 4. Configure github & gitlab to use the pipeline
TBD

## 5. Add CD with AWS
TBD