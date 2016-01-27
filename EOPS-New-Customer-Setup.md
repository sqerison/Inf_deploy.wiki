This is the initial process between a new customer and the EOPS team to move a customer's infrastructure onto the EOPS platform.

1. New customer runs [create_admin](https://console.aws.amazon.com/cloudformation/home?region=us-east-1#cstack=sn~CreateEOPSUser|turl~https://s3.amazonaws.com/sea2shore/templates/create_admin.template) CloudFormation script. This will create the EOPS AWS User account with admin privileges. Once the template has been successfully created, the new customer will select the CloudFormation stack and click the **Outputs** tab. The **Outputs** tab will have values for the **Access Key ID** and the **Secret Access Key**.
1. New customer provides EOPS with the AWS credentials (the Access Key ID and the Secret Access Key) for the IAM account they created in the previous step.
1. Customer [signs up](https://github.com/signup/) for a GitHub account (if they don't already have an account)
1. EOPS forks the [OpenDelivery](https://github.com/stelligent/continuous_delivery_open_platform) repo for the customer - as a *private* repo
1. (*Optional*) Customer forks from the EOPS customer forked repo (so that they can contribute changes to the infrastructure)
1. The customer provides EOPS with the credentials for accessing the customer’s version-control repository
1. (*Optional*) If the customer is using GitHub for their application code, EOPS puts public key in Customer’s Github SSH Keys
1. EOPS runs `platform_setup.template` on the customer's AWS account using the [Quick Start Guide](wiki/OpenDelivery-Quick-Start-Guide)
1. New customer provides the EOPS team with detailed setup instructions for creating a target environment.
1. New customer provides the EOPS team with detailed instructions for running a deployment on a new target environment.
1. The EOPS team makes custom changes to environment scripts and commits them to the customer's forked GitHub repo
1. The EOPS team makes custom changes to deployment scripts  and commits them to the customer's forked GitHub repo