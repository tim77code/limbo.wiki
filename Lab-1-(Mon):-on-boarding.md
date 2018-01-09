# Introduction

By the end of this lab, everybody should be able to build, test, and run their Limbo Slackbots from their laptops.  They should also have experience launching their Slackbots to our Amazon Elastic Container Service cluster, so the bots can run 24x7 in the cloud.

We will use your name@mit.edu email address to communicate with you, and we will use the name part of that address as your username for AWS, Slack, etc. (If you don't have an @mit.edu address, we'll figure out what to do with you live during the class.)

The following diagram illustrates the on-boarding steps:

![](images/on-boarding.png)

Note that this diagram includes configuration of Travis CI, which we will not be doing until Wednesday.

Let's walk through the above diagram by swimlane.

# Slack

We have written an [introduction to Slack](https://github.com/tim77code/limbo/wiki/Introduction-to-Slack-and-Limbo), which provides some background information on Slack and what we will be using it for in this class.  We encourage you to take a minute to read it.

Our first order of on-boarding business is to get everyone started with Slack, so we can use Slack to help each other throughout the day and the course.  (Post requests for help into the `#help` channel.)

   * An instructor will send you email or a URL that will let you log into tim77, the Slack organization we created for this course.
   * You can create credentials for your Slackbot by going to [this page](https://tim77.slack.com/apps/new/A0F7YS25R-bots).
   * Save these credentials in a file called `iap-secrets` on your laptop for subsequent configuration steps.  The file should look something like this (the `export` part is important):
      ```
      $ cat <some_path>/iap-secrets
      export MASTER_SLACK_TOKEN=xoxb-98861257209-83vaWqDDnVXElHdwPrRLNM
      ```

# GitHub

Each student should have a GitHub account.  If you don't have a GitHub account and are not familiar with Git, let an instructor know and we'll get you up to speed.

You'll need to fork the [tim77code/limbo](https://github.com/tim77code/limbo) repository.  The fork button is in the top-left on the [repo page](https://github.com/tim77code/limbo), circled in red in the following screenshot:

![](images/github-fork-limbo.png)


# Laptop configuration

At this point you'll need to configure your laptop with the development tools needed to build, test, run, and deploy your Slackbot.  For Mac laptops, we see [these instructions](How-to-set-up-a-MacBook).  TODO: instructions for Windows.


# Clone `tim77code/limbo`

The next step is to create a local clone of the fork of Limbo you made earlier.  First, make a directory for the source code if you don't have one.  For example:

    mkdir ~/src ; cd ~/src

Next, you need to find the address of your fork.  The following screenshot indicates where you can find that address:

![](images/github-clone-limbo.png)

(Make sure the repository indicated by the red arrow above is _your_ fork of `tim77code/limbo`.)  We suggest using SSH rather than HTTPS addresses, but that's your call.  Use the address indicated by the pull-down to create a clone using the Git command line tool:

    git clone git@github.com:<git-username>/limbo.git limbo-personal

Once you create this local clone, change your working directory to be the root of the resulting directory:

    cd limbo-personal

The rest of these instructions assume that this directory is your working directory.

Finally, we suggest that you add the class repo as the "upstream" of your local copy:

    git remote add upstream https://github.com/tim77code/limbo.git


# Build and test Limbo

At this point you're ready to locally build and test your fork of Limbo.  We've created a number of `make` targets to simplify the procedure for you.  All build and test (and deploy) operations are performed by running `make` against the targets defined herein.  These targets, in turn, use Docker to perform all actions.  By performing all actions in Docker, we minimize the system requirements on your dev machine (all you need is Make and Docker), and also we ensure that the build and test environment on your development machine agrees with the build and test environment in our continuous integration and deployment system.

Note that our `Makefile` defines many more targets than the few listed below.  These were inherited from the upstream [llimllib](https://github.com/llimllib/limbo) project.  We decided to add to the upstream file rather than completely change it.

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

This command generates progress output about the test files and test cases it's running.  When testing is done, it prints a test-coverage reports and then a concluding line that looks like this:

```
========================== 67 passed in 18.03 seconds ==========================
```


# Run Limbo locally

You can run your Limbo Slackbot locally on your laptop, which facilitates _ad hoc_ testing.  To do so, you have to set the `SLACK_TOKEN` environment variable.  If you created the `iap_secrets` file mentioned above, then you can do this as follows:

```
source <path>/iap_file
export SLACK_TOKEN=$MASTER_SLACK_TOKEN
```
With the `SLACK_TOKEN` set, you can start your Slackbot using `make`:

```
make docker_run
```

When you type the above command, your version of Limbo is started in a process local to your laptop.  It uses your `SLACK_TOKEN` to log into Slack's API and starts to listen for messages.  In the Slack UI, make sure you are looking at the `tim77` team:

![](images/slack-main.png)

you may see the name of your Slackbot appear in the "Apps" section, with a green circle next to it (e.g., the way `limbo-travisci` appears in this screenshot).  Be warned, however, that it doesn't _always_ show up, so looking for it to appear here is not a reliable way of determining if it's running.

Instead, press the `+` sign that appears next to "Direct Messages" (circled in red above).  This will bring you to the following modal dialog:

![](images/slack-direct.png)

Type the name of your Slackbot here, and then hit the "Go" button, and then start interacting with your Slackbot.  As a start, you might type `!help` to see what you can do with your Slackbot.  As a slightly more elaborate smoke test, you might type '!calc 2+2` and make sure you get a proper response.

If your 'bot doesn't start correctly, type `docker ps -l` to get the name Docker assigned to it, and type `docker logs NAME` to see diagnostic output.  (The command `docker export -o FILE NAME` is also sometimes helpful for debugging.)

`make docker_run` does not detach the container from your shell process, so the shell will wait for the process to end.  You can hit control-C to kill the container when you're done with your _ad hoc_ testing.  If you detach the process into the background, you can kill it by typing `make docker_stop` (but look at the logic of that command closely if you have multiple Docker containers running at the same time to make sure it doesn't kill a container you don't want killed).


# AWS account

Ultimately, we want your Slackbot to run in the cloud, not on your laptop.  To do that, you will need AWS credentials:

   * Your instructor will create an Amazon Web Services (AWS) Identity and Access Management (IAM) account for you.  When the account is created, you will receive an email telling you your username and password for the [IAM console](https://tim77-dev.signin.aws.amazon.com/console).
   * You'll need to change your password when you first sigh in.
   * After you sign into AWS for the first time, click on "Services" and then "IAM."  You might need to enter "IAM" into the search box to find the service.
   * Search IAM for your username, either by using the IAM search box or by clicking on Users and finding your username.
   * Click on the "Security Credentials" tab.  You will see that an AWS Access Key has already been created for you.  However, you won't be able to recover the secret part of that key, so just delete it.  To get an access key you can actually use, click the "Create access key" button.  Follow the directions for obtaining the key and add the credentials to the same file `iap-secrets` file you used for your AWS credentials.  It should now look something like this:

      $ cat <some_path>/iap-secrets
      export MASTER_SLACK_TOKEN=xoxb-98861257209-83vaWqDDnVXElHdwPrRLNM
      export AWS_ACCESS_KEY_ID=AKIAJWEHIFHQHE76OCFA
      export AWS_SECRET_ACCESS_KEY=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

# Deploy Limbo to the cloud

Our Chatbots are intended to be reliable, always-on services.  As such, while it's convenient to test them from our local machines, they need to be pushed to the cloud to be available 24x7.

For 6.S188, we're using [AWS Elastic Container Service](https://aws.amazon.com/ecs/) (ECS) to host our Chatbots.  Our `Makefile` contains targets you can use to start, update, and stop your Chatbot in ECS.  These targets require that the environment variables `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, and `MASTER_SLACK_TOKEN` are defined in your environment.  At this point you should be able to define those variables by typing `source iap-secrets`.

As a pre-condition to running your 'bot in ECS, you need to create a repository in our AWS Elastic Docker Registry (ECR) to hold your 'bot's images.  You do this by running:

```
make ecr_repo
```

This uses your GitHub account name as the name of your ECR repository.  Once that repository has been created, you can run

```
make ecs_start
```

to start your 'bot.  This target does nothing unless your current git branch whose name ends with `master`.  If you run `make ecs_start` on a branch that ends with `master`, it will publish your local `tim77/limbo:latest` image as `tim77/<GITHUBNAME>:master` in ECR.  It will then start your Chatbot in ECS (under the service name `<GITHUBNAME>-master`), using `MASTER_SLACK_TOKEN`.  Because `MASTER_SLACK_TOKEN` is used, the 'bot should appear in the `tim77` Slack team (i.e., the production team).

Finally, run

```
make ecs_stop
```

to update and stop your 'bot, respectively.  As with `ecs_start`, these commands only interact with ECS when they are executed from a Git branch whose name ense with `master` and do nothing on other branches.
