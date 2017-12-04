# Audience

This page describes how we intend students to build, test and deploy Limbo in the context of 6.S188, our IAP workshop on Site Reliability Engineering.  These instructions are specific to that class because our deployment scripts (in the `bin` directory) are hard-wired to the AWS account we've created to support the class.  If you are not in the workshop, you might be interested in how we've organized the build, test, and deploy procedures, but you will not be able to use them without modification.


# System requirements

To build, test, and deploy Limbo as documented on this Wiki page, you will need the following on your development machine:

* Gnumake
* Docker version 17.09

In addition, you'll need to set the following environment variables:

* `AWS_ACCESS_KEY_ID` and `AWS_SECRET_ACCESS_KEY`: AWS credentials for the 6.S188 account (HOW TO OBTAIN?)
* `MASTER_SLACK_TOKEN`: Slack API token for your Slack Chatbot for the "production" Slack team ([`tim77`](https://tim77.slack.com/))
* `WIP_SLACK_TOKEN`: Slack API token for your Slack Chatbot for the "dev and test" Slack team ([`tim77wip`](https://tim77wip.slack.com/))

(TODO: point to forthcoming document on how to obtain these things.)


# Build and test on your dev machine

All build and test (and deploy) operations are performed by running `make` against the targets defined herein.  These targets, in turn, use Docker to perform all actions.  By performing all actions in Docker, we minimize the system requirements on your dev machine (all you need is Make and Docker), and also we ensure that the build and test environment on your development machine agrees with the build and test environment in our continuous integration and deployment system.

(Note that our `Makefile` defines many more targets than the few listed below.  These were inherited from the upstream [llimllib](https://github.com/llimllib/limbo) project.  We decided to add and fix the upstream file rather than completely change it.)

## Build

To build Limbo, you simply run

```
make docker_build
```

This builds two Docker images - `tim77/limbo-test` and `tim77/limbo`.  This command doesn't publish the images - they remain local for now.  The first run of `make docker_build` will take several minutes, because Docker will have to download and build a number of basic layers.  Fortunately, Docker caches these layers, so subsequent builds go much faster.

## Test

To test the local build, run

```
make docker_test
```

## Run locally

You can run your Limbo chatbot locally, which facilitates _ad hoc_ testing.  To do so, you'll have to define the environment variables listed above.  Once you've done that, to run your chatbot in the production Slack team, type:

```
export SLACK_TOKEN=$MASTER_SLACK_TOKEN make docker_run
```

To run in the dev and test team, type:

```
export SLACK_TOKEN=$WIP_SLACK_TOKEN make docker_run
```

If your 'bot appears in your Slack client, it's running successfully.  (If you don't see it, make sure you're in the right team before concluding something went wrong.)  If your 'bot doesn't start correctly, type `docker ps -l` to get the name Docker assigned to it, and type `docker logs NAME` to see diagnostic output.  (The command `docker export -o FILE NAME` is also sometimes helpful for debugging.)

`make docker_run` does not detach the container from your shell process, so the shell will wait for the process to end.  You can hit control-C to kill the container when you're done with your _ad hoc_ testing.  If you detach the process into the background, you can kill it by typing `make docker_stop` (but look at the logic of that command closely if you have multiple Docker containers running at the same time to make sure it doesn't kill a container you don't want killed).


# Continuous Integration and Deployment

6.S188 uses [Travis CI](https://travis-ci.org/) for Continuous Integration and Deployment.  You'll need to give configure Github and Travis so that Travis starts building your 'bot (TODO: create instructions and insert pointer.  Be sure to add explanation about .org vs .com).

Once Travis is configured, every time you push code to your repo or issue a pull request, Travis will checkout the impacted branch and do `make docker_build` followed by `make docker_test`.

Everytime you push code into a branch that ends with `master`, Travis will not only build and test the Docker image, it will also push that image to the classes Docker registry ([AWS Elastic Container Registry](https://aws.amazon.com/ecr/)), and will (re)deploy your chatbot at Amazon configured to talk with the production Slack team.  The Docker image will be tagged as `tim77/YOURBOTNAME:master` in ECR.  Your service will be named `YOURBOTNAME-master` in ECS.

For branches that end with `wip`, a similar push and deploy is done, except for the dev and test team rather than the production team.  The `wip` feature allows you to test your code in a very production-like environment before pushing it to production.  The `wip` feature is particular valuable for testing any changes to the deployment automation.

## Killing your AWS Slackbot instance

Our Slackbots are intended to be running 24x7.  Therefore, once Travis deploys your Slackbot, nothing is done automatically to kill it.  (If you push a change to a `wip` or `master` branch and the corresponding chatbot is still running, our deployment automation will update the service while it's running.)  If you'd like to kill your Slackbot, from your development machine, type

```
make ecs_stop
```
