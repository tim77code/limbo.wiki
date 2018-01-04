This document describes how to work with 6.S188 instructors to set up the accounts that you need to [set up your laptop](https://github.com/tim77code/limbo/wiki/How-to-set-up-a-MacBook) and then [build, test, and deploy](https://github.com/tim77code/limbo/wiki/How-to-build,-test,-and-deploy).

1. We will use your `name@mit.edu` email address to communicate with you, and we will use the `name` part of that address as your username for AWS, Slack, etc.  (If you don't have an `@mit.edu` address, we'll figure out what to do with you live during the class.)

1. Slack
   * An instructor will send you email or a URL that will let you log into two Slack organizations: tim77 (our production account) and tim77wip (our development organization).
   * An instructor will provide you with Slack bot credentials for you to use with the two Slack organizations.
   * Save these credentials in a file called `iap-secrets` on your laptop for subsequent configuration steps.  The file should look something like this:
      ```
      $ cat iap-secrets
      export MASTER_SLACK_TOKEN=xoxb-98861257209-83vaWqDDnVXElHdwPrRLNM
      export WIP_SLACK_TOKEN=xoxb-283347280361-Br9QzxLCm283rWpgARnSYH8 
      ```

1. Github:
    * If do don't have a github account already, create an account for yourself on [github](https://github.com). 
    * Configure an ssh key for your github account if you don't have one already.  Ask for help from an instructor if you're not familiar with the process.
    * Create a fork of the [tim77code/limbo](https://github.com/tim77code/limbo) repository using your github account.  The fork button is in the top-left on the [repo page](https://github.com/tim77code/limbo).


1. AWS account:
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

1. Travis CI
   * (You don't need to sign up for Travis CI until the third day of the class.  On the first day, user your laptop to experiment with your Slack Chatbot.)
   * While you are logged into your GitHub account, go to the [Travis CI](https://travis-ci.org) website.
   * Click on the "Sign Up" button and (if the permission that it is requesting are acceptable to you) hit the "Authorize travis-ci" button to authorize access from Travis CI to your GitHub account.  If the permissions are not acceptable to you, contact an instructor.
   * Click on your username on the [Travis CI](https://travis-ci.org) website to go to your profile page.
   * Enable access from Travis CI to your limbo repo by hitting the switch next to the name of the repo.
   * Click on the name of your repo, which should be: ```<username>/limbo```
   * Click on the "More Options" button on the upper right corner of the Travis CI repo page and then select "Settings."
   * Enter the same environment variables listed in the ```iap-secrets``` file above in the "Environment Variables" section of the page.  For each variable, enter the variable name (the string before the equal sign) in the "Name" box, and enter the secret (the string after the equal sign) in the value box.  Ensure that the "Display value in build log" is set to OFF for all of your credentials.  (OFF is the default.). Then, hit the Add button.
   * A more detailed version of these instructions, with screenshots, [is provided here](Configuring-TravisCI).


 