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

Go to the [TravisCI Website](https://travis-ci.org/).  Note that, since we're building a public fork of a public repository, we got to `travis-ci.ORG`, not `travis-ci.COM` (the latter is for private projects and costs money).  Here's what you should see:

![](images/travis-initial.png)

In the upper-right corner, click "Sign in with GitHub."  If you're already logged into GitHub, you'll be taken directly to the next screenshot below.  If you are not logged in, then you'll be taken to GitHub to log in, and then you'll be taken to the next screenshot.


# Give Travis the GitHub permissions needed to pull code to run builds

When you log into Travis for the first time, you are taken to the following GitHub page:

![](images/travis-github-authorize.png)

The arrow is there to emphasize that this is a GitHub page, not a Travis page.  In going to this page, Travis has asked GitHub for privileges to checkout repositories, set Webhooks for event notifications, and for other permissions.  GitHub, in turn, is asking your permission to grant those privileges in the page above.

You give that permission by clicking "Authorize travis-ci."  As we'll cover in our security discussion, you should not fall into the habit of granting such permissions lightly.  Look at these permissions and make sure you understand them.  Do a little Web searching on Travis to see if they are a legit company.  If you are okay with granting these permissions, go ahead and click the button.  If you don't understand or are _not_ okay with granting these permissions, then talk to an instructor.

If you grant the permissions, you are brought back to your Travis home page:

![](images/travis-profile-link.png)

Along the left will be all the public repositories you have in your account (the user in this case has only two).  

The next step is to enable builds for your Limbo directory.  To do that, you need to go to your profile page, which you can do by clicking your user name (circled in red in the above screen shot).


# Enable builds for your fork of Limbo

Your profile page will look something like this:

![](images/travis-on-switch.png)

For each of your repositories, you'll see a "light switch" indicating whether or not builds are enabled for that repository.  Find the switch for the Limbo repository (circled in red above) and click it to enable builds.  The screen will then look something like this:

![](images/travis-goto-settings.png)

Once builds are enabled, you need to configure the environment for the build.  You do this on the settings page for the Limbo repository, which you can get to by clicking the "gear" circled in red.


# Setup the environment variables needed to run the build

The settings page for your Limbo repository looks something like this:

![](images/travis-settings-page.png)

The red arrow points to where you need to enter the environment variables for your build.  If you followed the instructions in on [this page](How-to-set-up-accounts), then the environment variables you need will be stored in a file named `iap-secrets`.  As you enter these values, ensure that the "Display value in build log" is set to OFF for all of your credentials (OFF is the default). After you enter those variables, your settings page will look something like this:

![](images/travis-settings-set.png)

You are now ready to trigger a build.  To do that, go to the homepage for the Limbo project, which you can do by clicking the link circled in red at the top of the above screen shot.

# Trigger an initial build to make sure everything is working

In the homepage for the Limbo project, you will see there are no builds:

![](images/travis-trigger-build.png)

To test your Limbo configuration, you should launch a build manually.  You can do that by selecting the "Trigger build" item from the "More options" menu on the right side of the page (circled in red in the above screen shot).  When you do that, the following modal dialog will appear:

![](images/travis-trigger-build-modal.png)

You don't need to fill in this dialog, you just need to click the "Trigger custom build" button (circled in red above).  Once you do this, you'll be brought to an in-progress build page, which looks something like this:

![](images/travis-build-started.png)

Over time, the build should finish successfully and turn "green."  At this point, the build page will look something like this:

![](images/travis-success.png)

If the build fails, make sure that you have created the ECR Repository for your Docker image.  Also, make sure that your environment variables were entered correctly.


# Trigger a build by pushing changes

Now that Travis is running, you will trigger a build every time you push a change to GitHub.  You should experiment with this capability.  Also, our build scripts are designed such that, if you push to a branch whose name ends with `-master`, Travis will update the ECS _production_ service for your Chatbot.  If you push to a branch whose name ends with `-wip`, Travis will update the ECS _work-in-progress_ service for your Chatbot.  If you push to branches whose name ends with neither `-master` or `-wip`, then travis will build and test your code, but it will not deploy it.

Look carefully for a line above 5-6 up from the bottom of the build log that says the following:

```
Service not running, so not pushing an update.
```

(An example can be found [here](https://travis-ci.org/tim77code/limbo/builds/324906392).)  Our Travis deployment script will  not _start_ a Limbo chatbot in ECS, it will only _update_ one if it's already running.  If you see the message above on a branch named `-master` or `-wip`, this means your bot was not running when Travis was ready to update it.  To get your bot running, you need to manually type `make ecs_start` from your laptop, from either a branch named *`-master` or *`-wip` depending on whether you want to start the production or work-in-progress instance of your chatbot.