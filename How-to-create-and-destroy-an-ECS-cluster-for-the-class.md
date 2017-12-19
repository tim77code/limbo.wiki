(While students might be curious about this page, the material herein is not for them.  This is intended for the instructors setting up the infrastructure for the course.)

I've tried creating a cluster from both the ECS Web UI in the AWS console, and from the `ecs-cli` command-line tool.  The former didn't work: in particular, while EC2 instances were created, for some reason they were somehow not "registered" into the cluster, causing the system to complain that there wasn't any capacity to deploy services.

The following worked (with the right AWS keys installed in my environment):
```
ecs-cli up --region us-east-1 -c limbo --keypair tim77ecs --capability-iam --image-id ami-fad25980 --size 2 --instance-type t2.medium
```
Note the explicit reference to the image id (`ami-fad25980`).  This is the latest ECS-optimized image for `us-east-1` published by AWS as of 12/18/2017 (see http://docs.aws.amazon.com/AmazonECS/latest/developerguide/ecs-optimized_AMI.html).  (Interestingly, the instances created by the Web UI used this latest image -- but those instances were left out of the cluster.)

Destroying the cluster is straightforward:
```
ecs-cli down -c limbo --force
```