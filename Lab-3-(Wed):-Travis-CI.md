In this lab we will configure TravisCI and watch it do builds and deploys.

1. Configure Travis as [described in this document](Configureing-TravisCI).

1. In your git fork of Limbo, make a branch off of `master` called `lab3`.  Push this branch to GitHub and check that TravisCI can successfully build and test it.  As this build illustrates, our Travis configuration will ordinarily only build and test Limbo, it will not deploy it.  However, when Travis detects a change to a branch whose name ends with `master`, then it will build, test, _and deploy_ that branch.  Let's see that in action:

1. Make another Git branch off of `master` called `lab3-master`.  Checkout that branch.  Type `make ecs_start` to ensure that your chatbot is running in ECS.  Then push `lab3-master` to GitHub and check that TravisCI has successfully built, tested, and deployed it.

To determine if a build successfully deployed your bot, go to about the 6th line from the bottom of the build's log, and look for a line that reads `ECS Service has reached a stable state.`  See, for example, [this build](https://travis-ci.org/tim77code/limbo/builds/322460850#L2010)), which did succeed in its deployment.  If, instead, you see the message `Service not running, so not pushing an update`, this means the service wasn't already running when Travis tried to do a push (our Travis deployment script will  not _start_ a Limbo chatbot in ECS, it will only _update_ one if it's already running).  To get your bot running, you need to manually type `make ecs_start` from your laptop.

To reduce clutter, you'll want to delete these branches from both your local and GitHub repositories after you've been successful.

Now that you have a continuous integration and deployment system in place, you can continue working on your Hackday project with even more ease.
