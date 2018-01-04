TravisCI is a widely-used, hosted build, test, and deployment automation server that is closely integrated into GitHub.  It is one of many such services (as is CircleCI and CodeShip).

Your code repository has a file named `.travis.yml` that contains the build instructions for the Travis service.  In the Monday on-boarding session, we deferred configuring Travis for your fork of Limbo.  In this lab we will do that configuration.

Here are the steps for this configuration:

1. Log into Travis using your GitHub account
2. Give Travis the GitHub permissions needed to pull code to run builds
3. Enable builds for your fork of Limbo
4. Setup the environment variables needed to run the build
5. Trigger an initial build to make sure everything is working

Let's go through each step in detail.

# Log into Travis using your GitHub account
![](images/travis-initial.png)

# Give Travis the GitHub permissions needed to pull code to run builds
![](images/travis-github-authorize.png)

![](images/travis-profile-link.png)


# Enable builds for your fork of Limbo
![](images/travis-on-switch.png)

![](images/travis-goto-settings.png)

# Setup the environment variables needed to run the build

![](images/travis-settings-page.png)

![](images/travis-settings-set.png)

# Trigger an initial build to make sure everything is working
![](images/travis-trigger-build.png)

![](images/travis-trigger-build-modal.png)

![](images/travis-build-started.png)

![](images/travis-success.png)
