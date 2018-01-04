In this lab we will configure TravisCI and watch it do builds and deploys.

1. Configure Travis as [described in this document](Configureing-TravisCI).

1. In your git fork of Limbo, make a branch off of master called `lab3`.

1. Push this branch to GitHub and check that TravisCI can successfully build and test it.

1. Make another branch off of master called `lab3-wip`.  Checkout that branch and type `make ecs_start` to ensure that the work-in-progress instance of your chatbot is running in ecs.  The push this branch to GitHub and check that TravisCI has successfully built, tested, and deployed it.

1. Make another branch off of master called `lab3-master` and follow the same steps as for `lab3-wip`.

To reduce clutter, you'll want to delete these branches from both your local and GitHub repositories after you've been successful.

Now that you have a continuous integration and deployment system in place, you can continue working on your Hackday project with even more ease.
