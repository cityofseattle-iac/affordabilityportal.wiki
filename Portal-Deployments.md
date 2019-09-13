## Resources:
### Public Repo (Source of Truth)
https://github.com/cityofseattle-iac/affordabilityportal

### Public Prod Site
https://www.affordableseattle.org/

### Public Test Site
https://test.affordableseattle.org/

### Connecting to EC2 instances:
#### Test instance:
`ssh -i <pem file> ubuntu@ec2-34-209-250-68.us-west-2.compute.amazonaws.com`
#### Prod portal1 instance:
`ssh -i <pem file> ubuntu@ec2-54-188-104-36.us-west-2.compute.amazonaws.com`
#### Prod portal2 instance:
`ssh -i <pem file> ubuntu@ec2-34-211-253-61.us-west-2.compute.amazonaws.com`


## Deployments:
### Test Site
This site updates automatically. A CI/CD pipeline has been set up utilizing a cron job that runs every 2 minutes, pulling the latest master branch from the public repo. The new branch is automatically built and deployed. There may be a short period of the test site being unavailable as the new version is built and deployed.

The output of the deployment script may be found in _/var/log/portalcicd.log_

In the event that there is an issue that causes the Docker build or run to fail, the CI/CD process can be re-triggered with the following command:

`deploy.sh force`

### Prod Site
This site requires a semi-automatic deployment of a new version, which can be done in a blue/green manner resulting in no site outage.

Deployment process:
* Log in to AWS console at https://`<user alias>`.signin.aws.amazon.com/console
* Check Route53 configuration to determine which www.affordableseattle.org instance is offline (zero weighted)
* ssh to offline ec2 instance
* Trigger deployment:
`sudo deploy.sh force`
* Verify portal is running via Services > EC2 > Target Groups:
    * Select the target group for the portal being deployed to
    * Go to the "Targets" tab and ensure the Status is "healthy" (it can take a minute to update after a new deployment)
* In the Route 53 configuration, set the weight for the www.affordableseattle.org entry for the new portal version to "100" and set the weight of the other version to "0"

