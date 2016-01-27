## What is Inf_Deploy?

Inf_Deploy provides a complete working Continuous Delivery solution using industry-standard open source tools such as Jenkins, Puppet, Chef, Capistrano, Ruby, Maven, git, Java, etc. 

Refer to the [Quick Start Guide](wiki/Inf_Deploy-Quick-Start-Guide) to get started setting up and using Inf_Deploy.

* **CloudFormation** - [CloudFormation](http://aws.amazon.com/cloudformation/) is a domain-specific language expressed in JSON for automating the provisioning/management of AWS resources. Inf_Deploy describes is the first scripts called in Inf_Deploy. These CloudFormation scripts automate the provisioning of AWS resources (IAM, EC2, S3, Route 53, SNS, RDS, ELB and Auto Scaling) and make calls to Puppet scripts that execute the rest (provisioning/configuration of servers on the instances)   
* **IAM** - [IAM](http://aws.amazon.com/iam/) is the user authentication and authorization service for AWS. Inf_Deploy provisions IAM users for secure access to AWS resources in its CloudFormation scripts. 
* **EC2** - (Security Groups, KeyPairs) [EC2](http://aws.amazon.com/ec2/) is the service for launching compute instances in AWS. Inf_Deploy automatically provisions EC2 instances based on AMIs. Inf_Deploy also configures security groups as part of virtual firewall configuration.
* **S3** - Inf_Deploy has CloudFormation scripts that push files, create keys, etc. in [S3](http://aws.amazon.com/s3/).
* **Route 53** - [Route53](http://aws.amazon.com/route53/) is an automated DNS. From CloudFormation, Inf_Deploy configures Route 53 to allocate domain names. 
* **Simple Notification Service (SNS)** - In CloudFormation, Inf_Deploy configures [SNS](http://aws.amazon.com/sns/) to send notification messages to inform users and services based on events.
* **RDS** - In CloudFormation, Inf_Deploy configures [RDS](http://aws.amazon.com/rds/)
* **Elastic Load Balancer** - In CloudFormation, Inf_Deploy provisions [ELB](http://aws.amazon.com/elasticloadbalancing/) to distribute traffic across multiple Amazon EC2 instances, as necessary.
* **Auto Scaling** - In CloudFormation, Inf_Deploy provisions launch configurations and [Auto Scaling](http://aws.amazon.com/autoscaling/) groups to provide support for scaling instances across AZs
* **Github** - Inf_Deploy uses [Github](http://github.com) for version control
* **Jenkins** - Inf_Deploy automates the provisioning and configuration for all of the [Jenkins](http://jenkins-ci.org/) Continuous Integration Server including plugins, jobs, server configuration, etc. 
* **Puppet** - [Puppet](https://puppetlabs.com/) scripts are called by CloudFormation. Inf_Deploy's Puppet scripts automate the provisioning and configuration of servers on the EC2 instances. These include, but are not limited to, Java, Ruby, GCC, Tomcat, MySQL and PostgreSQL.
* **Chef** - [Chef](http://www.opscode.com/chef/) Inf_Deploy is in the process of supporting Chef.
* **Cucumber** - [Cucumber](http://cukes.info/) is a behavior-driven framework written in Ruby. Inf_Deploy calls Cucumber scripts from Jenkins to test the infrastructure and deployment to ensure they were successful or, otherwise, notify team members.
* **Capistrano** - [Capistrano](https://github.com/capistrano/capistrano/wiki) is a deployment framework written in Ruby. Inf_Deploy calls Capistrano scripts from Jenkins to perform 
* **Ruby** - Inf_Deploy uses [Ruby](http://www.ruby-lang.org/en/) as the "glue" between all of its components. These Ruby scripts run tests, delete stacks and instances, etc.
* **Dev Platforms** - Inf_Deploy provides "out-of-the-box" automation for Rails, Java and Grails on the Linux operating system. Other platforms can be supported by Inf_Deploy. In addition, Inf_Deploy provides analogous automation for MySQL, PostgreSQL, Tomcat and Apache. 

Refer to [EOPS New Customer Setup](wiki/EOPS-New-Customer-Setup) for the initial setup for Elastic Operations.