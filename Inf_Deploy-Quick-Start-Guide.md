For a screencast walkthrough of these steps, go to [OpenDelivery Platform Quick Start Guide](http://youtu.be/z9VkLlzz8RU)

### Step 1: Sign up for AWS CloudFormation
* Go to [AWS CloudFormation](http://aws.amazon.com/cloudformation/) and click the **Sign up now** button. You will then need to follow the wizard and it will setup the AWS cloudformation service. **NOTE: You will be charged  AWS fees for use of any AWS resources.** 

### Step 2: Create EC2 Key Pairs
* Go to [EC2 Key Pair Console](https://console.aws.amazon.com/ec2/home#s=KeyPairs) and click the **Create Key Pair** button. Give the Key Pair the name `development` and click **Create** and save the `development.pem` Key Pair file in a safe location.

* Repeat with the Key Pair name `production`

## Step 3: Create a Hosted Chef Account
* Go to Opscode's website and create a new Hosted Chef account: [Opscode](https://getchef.opscode.com/signup). Make a note of whatever you call your **Chef Organization** as you will need it in a future step.

* Login to your new [Hosted Chef](https://getchef.opscode.com/signup) account.

* You should be prompted to save your private key. Create an empty rsa key on your local system. Then Copy the content thats displayed into that empty rsa key. Lastly, save the rsa key in a safe place as you'll need it later.

* Click the **organizations** link on the top right. Then click `Regenerate validation key` for your organization. It should download a file to your local system.

* Click the `Generate knife config` link. It should download a file to your local system.

* Follow this [guide](http://docs.opscode.com/install_workstation.html) to setup your local Knife configuration.

## Step 4: Install Git on your local system
* Follow this [guide](http://git-scm.com/book/en/Getting-Started-Installing-Git) to setup git on your local system.

## Step 5: Forking and Cloning OpenDelivery to your local system
* Fork the [opendelivery_platform](https://github.com/stelligent/opendelivery_platform) and [opendelivery_jenkins](https://github.com/stelligent/opendelivery_jenkins) repos to your account
* Clone the platform repo to your local system: `git clone https://github.com/stelligent/opendelivery_platform.git`
* Clone the jenkins repo to your local system: `git clone https://github.com/stelligent/opendelivery_jenkins.git`

## Step 6: Push Chef cookbooks and roles into Hosted Chef
* Use knife to push the chef cookbooks from `opendelivery_platform/chef/` up to Hosted Chef.
* `cd opendelivery_platform/chef/cookbooks && knife cookbook upload *`

### Step 7: Create a S3 bucket
* Run this [template](https://console.aws.amazon.com/cloudformation/home?region=us-east-1#cstack=sn~PlatformSetup|turl~https://s3.amazonaws.com/OpenDelivery/templates/jenkins.linux.template) from the CloudFormation console and walk through the CloudFormation wizard. The parameters and usage instructions are described below.

* After the CloudFormation stack has completed, click the stack and navigate to the **Outputs** tab. Make a note of the **Value** for **BucketName** as you will need it in a future step.

## Step 8: Upload chef validation key to S3.
* Go into [AWS S3](https://console.aws.amazon.com/s3/home) and navigate into the S3 bucket you created in Step #7.
* Create a new folder called `cert`
* Upload the chef validation key that you downloaded from step #3 up to the S3 bucket you created in Step #7. Put the validation key in the `cert` folder

### Step 8: Create a Jenkins environment

Run the `jenkins.linux.template` template.

* Run this [template](https://console.aws.amazon.com/cloudformation/home?region=us-east-1#cstack=sn~PlatformSetup|turl~https://s3.amazonaws.com/OpenDelivery/templates/jenkins.linux.template) from the CloudFormation console and walk through the CloudFormation wizard. The parameters and usage instructions are described below.

**Parameter:** S3Bucket<br />
**What do you enter:** The **value** for **BucketName** from the CloudFormation stack created in Step #3.<br />
**Purpose:** This is used to download the Chef Validation key that you added in Step #5<br />
**Examples:**`s3bucekt-s3bucket-18shxguva9a2` is an example of the *S3Bucket* parameter.<br />

**Parameter:** GithubUsername<br />
**What do you enter:** Your GitHub Username<br />
**Purpose:** The CloudFormation stack uses your GitHub account to do a `git clone` of your forked OpenDelivery git repository you<br />
**Examples:** `aws@stelligent.com`, `stelligent`, `examplegithubusername`<br />

**Parameter:** ChefOrganization<br />
**What do you enter:** The name of your Hosted Chef organization<br />
**Purpose:** OpenDelivery will connect to your hosted chef to provision your environment.<br />
**Examples:** `stelligent`, `opendelivery` whatever you named your organization for Hosted Chef<br />

**Parameter:** JenkinsBranch<br />
**What do you enter:** The name of the GitHub branch of your opendelivery_jenkins git repository to use. If this is your first time running OpenDelivery, leave it as `master`<br />
**Purpose:** Opendelivery will create a Jenkins environment using the code in the specified branch<br />
**Examples:** `master`, `dev`<br />

**Parameter:** JenkinsBranch<br />
**What do you enter:** The GitHub branch of your opendelivery_jenkins git repository to use. If this is your first time running OpenDelivery, leave it as `master`<br />
**Purpose:** Opendelivery will create a Jenkins environment using the code in the specified branch<br />
**Examples:** `master`, `dev`<br />

**Parameter:** PlatformBranch<br />
**What do you enter:** The GitHub branch of your opendelivery_platform git repository to use. If this is your first time running OpenDelivery, leave it as `master`<br />
**Purpose:** Opendelivery will use the specified branch when running the platform<br />
**Examples:** `master`, `dev`<br />

**Parameter:** PlatformBranch<br />
**What do you enter:** The GitHub branch of your opendelivery_platform git repository to use. If this is your first time running OpenDelivery, leave it as `master`<br />
**Purpose:** OpenDelivery will use the specified branch when running the platform<br />
**Examples:** `master`, `dev`<br />
 
**Parameter:** SDBDomain<br />
**What do you enter:** The name of the SimpleDB domain to create. If this is your first time running OpenDelivery, leave it as `jenkins`<br />
**Purpose:** OpenDelivery will create an AWS SimpleDB domain for containing the pipeline configuration and metadata<br />
**Examples:** `jenkins`, `jenkins1`<br />

**Parameter:** SDBDomain<br />
**What do you enter:** The name of the SimpleDB domain to create. If this is your first time running OpenDelivery, leave it as `jenkins`<br />
**Purpose:** OpenDelivery will create an AWS SimpleDB domain for containing the pipeline configuration and metadata<br />
**Examples:** `jenkins`, `jenkins1`<br />

**Parameter:** SDBFile<br />
**What do you enter:** The name of the file to load SimpleDB with. If this is your first time running OpenDelivery, leave it as `platform.json`. This file is in the `opendelivery_platform/config/` directory of your forked OpenDelivery repository<br />
**Purpose:** OpenDelivery will load your SimpleDB domain with specific configuration, detailed to your particular organization/company<br />
**Examples:** `platform.json`, `test.json`<br />

### Step 9: Go to the Jenkins Dashboard

Go to the Jenkins dashboard that was created as part of the platform setup. The URL will be listed in the *Outputs* of the CloudFormation stack you created in Step #8

**Note:** You can launch the Jenkins dashboard by performing the following actions:
* Go to the [CloudFormation Console](https://console.aws.amazon.com/cloudformation/)
* Click the **Jenkins** Stack and Click the **Outputs** tab on the bottom panel

You will be prompted for an initial username and password.<br />
Username: `admin`<br />
Password: `admin`<br />

You should then change the admin password by going to `[INSTANCE IP]/jenkins/securityRealm/user/admin/configure`

Enter in a new Password and then click `save` at the bottom.

### Step 10: Run the CD Pipeline
* Click *Build* on the `StartDeliveryPipeline` job. Fill in the Parameters:<br />

**STACK_NAME:** This is used across the CD Pipeline for storing and retrieving values for the Target Environment CloudFormation stack using SimpleDB<br />
What you should enter for *testing*: **OpenDelivery**<br />

**deployToProduction:** Used for deciding whether the stack should be created with production keypair or development keypair. If you leave it unchecked, the stack will be created using development.pem.<br />
What you should enter for *testing*: **Leave it unchecked**<br />

* Click *Build* and go back to the Jenkins Dashboard.

The `CreateTargetEnvironment` and `DeployApplication` jobs will fire off sequentially, creating your target environment and then deploying to it.

* You will then receive an two emails with information for accessing your new Target Environment

### End State

By now you should have a 4 CloudFormation stacks in the CloudFormation console:
<br />
* **PlatformSetup** - Creates AWSCLI instance and initiates the creation of account_bucket_policies and jenkins stacks<br />
* **Account Bucket Policies** - Enables S3 Bucket permissions<br />
* **Jenkins** - Sets up Jenkins environment with CD Platform<br />
* **Target** - Created by CD Pipeline. Creates Target environment.<br />

To access the Jenkins instance:
* Go to the [CloudFormation Console](https://console.aws.amazon.com/cloudformation/) and click on the *jenkins* stack.
* Click the *Outputs* tab at the bottom and copy the *InstanceIPAddress* Value.
* Go to your terminal and type: `ssh -i [PATH TO DEVELOPMENT.PEM]/development.pem ec2-user@[InstanceIPAddress]`