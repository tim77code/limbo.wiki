# Audience

This page describes how we intend students to build, test and deploy Limbo in the context of 6.S188, our IAP workshop on Site Reliability Engineering.  These instructions are specific to that class because our deployment scripts (in the `bin` directory) are hard-wired to the AWS account we've created to support the class.  If you are not in the workshop, you might be interested in how we've organized the build, test, and deploy procedures, but you will not be able to use them without modification.

# Prerequisites

1. Follow the generic [account set-up instructions](https://github.com/tim77code/limbo/wiki/How-to-set-up-accounts).
1. Follow the [system-specific instructions for Macbooks](https://github.com/tim77code/limbo/wiki/How-to-set-up-a-MacBook).  If you have a Windows laptop, please work with an instructor to create installation instructions similar to the MacBook instructions.

# System requirements

To build, test, and deploy Limbo as documented on this Wiki page, you will need the following on your development machine:

* Git
* Gnumake
* Docker version 17.09

You'll also need to set the following environment variables:

* `AWS_ACCESS_KEY_ID` and `AWS_SECRET_ACCESS_KEY`: your AWS credentials for the 6.S188 account.  
* `MASTER_SLACK_TOKEN`: Slack API token for your Slack Chatbot for the "production" Slack team ([`tim77`](https://tim77.slack.com/))
* `WIP_SLACK_TOKEN`: Slack API token for your Slack Chatbot for the "dev and test" Slack team ([`tim77wip`](https://tim77wip.slack.com/))
* `BOTNAME`: the name of your Chatbot, which by convention is `limbo-<your username>` (e.g., `limbo-rstata`).

Finally, you should have forked the Github `tim77code/limbo` repo and update the `BOTNAME` definition in `Makefile`, and configured Travis CI to build this fork.  (Travis will also need `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `MASTER_SLACK_TOKEN`, and `WIP_SLACK_TOKEN` all set as [repository variables](https://docs.travis-ci.com/user/environment-variables/#Defining-Variables-in-Repository-Settings).)

See the [account set-up instructions](https://github.com/tim77code/limbo/wiki/How-to-set-up-accounts) for instructions on how to obtain these credentials.  Run the command ```source iap-secrets``` to set the appropriate variables in your shell environment.  We strongly advise that you do not cut-and-paste the lines verbatim into your shell, because the secrets may then be stored in your shell history file.

# Downloading the source code using git

* Follow the [directions for setting up your github account](https://github.com/tim77code/limbo/wiki/How-to-set-up-accounts), if you haven't done so already.
* Make a directory for the source code.  For example:

    ```mkdir ~/src ; cd ~/src```

* Get a local copy of your limbo repo:

    ```git clone git@github.com:<git username>/limbo.git limbo-personal```

* Switch into the repo directory:

    ```cd limbo-personal```

* Add the class repo as the "upstream" of your local copy:

    ```git remote add upstream https://github.com/tim77code/limbo.git```


# Build and test on your dev machine

All build and test (and deploy) operations are performed by running `make` against the targets defined herein.  These targets, in turn, use Docker to perform all actions.  By performing all actions in Docker, we minimize the system requirements on your dev machine (all you need is Make and Docker), and also we ensure that the build and test environment on your development machine agrees with the build and test environment in our continuous integration and deployment system.

Note that our `Makefile` defines many more targets than the few listed below.  These were inherited from the upstream [llimllib](https://github.com/llimllib/limbo) project.  We decided to add to the upstream file rather than completely change it.

Before running the targets below, make sure to set the environment variables mentioned above.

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

This command generates progress about the test files and test cases it's running.  When testing is done, it prints a test-coverage reports and then a concluding line that looks like this:

```
========================== 67 passed in 18.03 seconds ==========================
```


## Run locally

You can run your Limbo chatbot locally, which facilitates _ad hoc_ testing.  To do so, you'll have to define the environment variables listed above.  Once you've done that, to run your chatbot in the production Slack team, type:

```
SLACK_TOKEN=$MASTER_SLACK_TOKEN make docker_run
```

To run in the dev and test team, type:

```
SLACK_TOKEN=$WIP_SLACK_TOKEN make docker_run
```

If your 'bot appears in your Slack client, it's running successfully.  (If you don't see it, make sure you're in the right team before concluding something went wrong.)  If your 'bot doesn't start correctly, type `docker ps -l` to get the name Docker assigned to it, and type `docker logs NAME` to see diagnostic output.  (The command `docker export -o FILE NAME` is also sometimes helpful for debugging.)

`make docker_run` does not detach the container from your shell process, so the shell will wait for the process to end.  You can hit control-C to kill the container when you're done with your _ad hoc_ testing.  If you detach the process into the background, you can kill it by typing `make docker_stop` (but look at the logic of that command closely if you have multiple Docker containers running at the same time to make sure it doesn't kill a container you don't want killed).

## Run in ECS

Our Chatbots are intended to be reliable, always-on services.  As such, while it's convenient to test them from our local machines, they need to be pushed to the cloud to be available 24x7.

For 6.S188, we're using [AWS Elastic Container Service](https://aws.amazon.com/ecs/) (ECS) to host our Chatbots.  Our `Makefile` contains targets you can use to start, update, and stop your Chatbot in ECS.  These targets require that the environment variables `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `BOTNAME`, `MASTER_SLACK_TOKEN`, and `WIP_SLACK_TOKEN` are defined in your environment.

As a pre-condition to running your 'bot in ECS, you need to create a repository in our Docker Registry to hold your 'bot's images.  You do this by running:

```
make ecr_repo
```

Once that repository has been created, you can run

```
make ecs_start
```

to start your 'bot.  This target does nothing unless your current git branch ends with either `master` or `wip` (this target does nothing on other branches).  If you run `make ecs_start` on a branch that ends with `master`, it will publish your local `tim77/limbo:latest` image as `tim77/<BOTNAME>:master` in ECR.  It will then start your Chatbot in ECS (under the service name `<BOTNAME>-master`), using `MASTER_SLACK_TOKEN`.  Because `MASTER_SLACK_TOKEN` is used, the 'bot should appear in the `tim77` Slack team (i.e., the production team).

For branches that end with `wip`, `make ecs_start` performs a similar push and deploy, except the Docker image is published as `tim77/<BOTNAME>:wip` in ECR, the service is named `<BOTNAME>-wip` in ECS, and the `WIP_SLACK_TOKEN` is used, meaning the 'bot should appear in the `tim77wip` team (i.e., the dev and test team).  The `wip` feature allows you to test your code in a very production-like environment before pushing it to production.  (The `wip` feature is particular valuable for testing any changes to the deployment automation.)

Finally, run

```
make ecs_update
make ecs_stop
```

to update and stop your 'bot, respectively.  Note that the same branch-based logic applies: these commands will update or stop the "master"/production 'bot when performed on a branch whose name ends with `master`, will update or stop the "wip"/dev-and-test 'bot on a branch ending with `wip`, and do nothing on other branches.


# Continuous Integration and Deployment

6.S188 uses [Travis CI](https://travis-ci.org/) for Continuous Integration and Deployment.  You'll need to give configure Github and Travis so that Travis starts building your 'bot (see [How to set up accounts](https://github.com/tim77code/limbo/wiki/How-to-set-up-accounts)).

*Continuous integration:* Once Travis is configured, every time you push code to your repo or issue a pull request, Travis will checkout the impacted branch and do `make docker_build` followed by `make docker_test`.

*Continuous deployment:* When you push code into a branch that ends with `master`, Travis will not only build and test the Docker image, it will also (assuming the image passed its tests) perform a `make ecs_update` to push that image to production and upgrade the running 'bot.  This push to production only happens if the 'bot is already running; if the bot is not running, then the image is built and tested but not pushed.  Similar for `wip` branches: if the wip 'bot is running, Travis updates it when it sees a (successful) change to a branch named `wip`.