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
   * An instructor will provide you with Slackbot credentials which will allow your Limbo-based Slackbot to use the Slackbot API to interact with this Slack organization.
   * Save these credentials in a file called `iap-secrets` on your laptop for subsequent configuration steps.  The file should look something like this:
      ```
      $ cat iap-secrets
      export MASTER_SLACK_TOKEN=xoxb-98861257209-83vaWqDDnVXElHdwPrRLNM
      ```

# GitHub

Each student should have a GitHub account.  If you don't have a GitHub account and are not familiar with Git, let an instructor know and we'll get you up to speed.

You'll need to fork the [tim77code/limbo](https://github.com/tim77code/limbo) repository.  The fork button is in the top-left on the [repo page](https://github.com/tim77code/limbo), circled in red in the following screenshot:

![](images/github-fork-limbo.png)


# Laptop configuration

At this point you'll need to configure your laptop with the development tools needed to build, test, run, and deploy your Slackbot.  For Mac laptops, we see [these instructions](How-to-set-up-a-MacBook).  TODO: instructions for Windows.


# Clone `tim77code/limbo`

The next step is to create a local clone of the fork of Limbo you made earlier.  To do this, you will need the address of your fork.  The following screenshot indicates where you can find that address:

![](images/github-clone-limbo.png)

Note we suggest using SSH rather than HTTPS addresses, but that's your call.  Use that address to create a clone using the Git command line tool:

```
git clone git@github.com:rstata-verticloud/limbo.git
```

where the address given above should be replaced with the address of your fork.

Once you create this local clone, change your working directory to be the root of the resulting directory.  The rest of these instructions assume that this is your working directory.


# Build and test Limbo

# Run Limbo locally

# AWS account

   * Your instructor will create an Amazon Web Services (AWS) Identity and Access Management (IAM) account for you.  When the account is created, you will receive an email telling you how to log into your account.  Separately, your instructor will give you a password to use to [log into AWS](https://tim77-dev.signin.aws.amazon.com/console).
   * After you log into AWS for the first time, click on "Services" and then "IAM."  You might need to enter "IAM" into the search box to find the service.
   * Search IAM for your username, either by using the IAM search box or by clicking on Users and finding your username.
   * Click on "Security Credentials" and "Create access key."  Add the credentials to the same file `iap-secrets` file you used for your AWS credentials.  It should now look something like this:
      ```
      $ cat iap-secrets
      export MASTER_SLACK_TOKEN=xoxb-98861257209-83vaWqDDnVXElHdwPrRLNM
      export WIP_SLACK_TOKEN=xoxb-283347280361-Br9QzxLCm283rWpgARnSYH8 
      export AWS_ACCESS_KEY_ID=AKIAJWEHIFHQHE76OCFA
      export AWS_SECRET_ACCESS_KEY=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
      ```

# Deploy Limbo to the cloud
