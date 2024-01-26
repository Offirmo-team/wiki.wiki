

**A**mazon **W**eb **S**ervices Voir aussi [[cloud]], [[kubernetes]], [[serverless]], [[virtualisation]]...

http://aws.amazon.com/

## Introduction

* +++ explication des services https://expeditedsecurity.com/aws-in-plain-english/
* +++ explanation diagrams https://www.awsgeek.com/
  * element table https://www.awsgeek.com/Periodic-Table-of-Amazon-Web-Services/

### Concepts
* official glossary https://docs.aws.amazon.com/glossary/latest/reference/glos-chap.html
* ++ "getting started guide" https://aws.amazon.com/getting-started/cloud-essentials/

Words
* IAM
* "pay as you go"
* "undifferentiated heavy lifting of IT"
  * vs. install, manage, update, scale, hnadle fail over and availabitity
* Trade upfront expense for variable expense.
* Stop guessing capacity.
* Go global in minutes.
* cloud computing = On-demand delivery of IT resources and applications through the internet with pay-as-you-go pricing
* CaaS "Compute as a Service"
* EC2 = Elastic Compute Cloud
* "high availability"
* Trusted advisor "5 pillars"
  * cost optimization
  * performance
  * security
  * fault tolerance
  * service limits
* regions
  * availability zone
* storage "classes"
  * depend on use case
  * Elastic Block Storage EBS = files
    * files = many blocks, can edit
    * need an EC2
    * AZ level
    * does not scale in size
    * "lift and shift" = ex. move DB servers to EC2 (NOT managed)
  * Simple Storage Service (S3) = objects
    * object = new version, no edit
    * web enabled
    * Glacier = vaults
  * Elastic File System (EFS)
    * shared file system scaled by AWS
    * region level
    * true FS
    * scale up automatically
  * Database https://aws.amazon.com/getting-started/decision-guides/databases-on-aws-how-to-choose/
    * relational = RDS = managed DB
      * Amazon Aurora (compatible MySQL & PostgreSQL, resp 5x and 3x faster?)
      * PostgreSQL
      * MySQL
      * MariaDB
      * Oracle Database
      * Microsoft SQL Server
    * NON relational, NoSQL:
      * NOT use SQL
      * fast, scalable
      * DynamoDB
        * has an accelerator
      * DocumentDb = Mongo
    * Neptune = graph
    * Quantum ledger (QLDB) = immutable
    * Data Warehouse: Redshift
    * ElastiCache caching layers



### actualités
* https://aws.amazon.com/blogs/

### advocacy
* 

### Apprendre

Sources
* ++ https://skillbuilder.aws/
* ++ https://docs.aws.amazon.com/wellarchitected/
* https://aws.amazon.com/fr/events/builders-online-series/
* https://aws.amazon.com/registration-confirmation/

#### Certifications https://aws.amazon.com/blogs/training-and-certification/steps-to-start-your-aws-certification-journey/

https://www.aws.training/Certification

1. Foundational
  * AWS Certified Cloud Practitioner https://aws.amazon.com/certification/certified-cloud-practitioner/
2. Associate
  * AWS Certified Solutions Architect (SAA-C03)
  * AWS Certified Developer
  * AWS Certified Data Engineer
  * AWS Certified SysOps Administrator
3. Professional
  * AWS Certified Solutions Architect
  * AWS Certified DevOps Engineer
4. Specialty
  * AWS Certified Machine Learning
  * AWS Certified Advanced Networking
  * AWS Certified Data Analytics
  * AWS Certified Security Specialty
  * AWS Certified Database
  * Certified SAP on AWS - Specialty 


## Sécurité
Intro
* https://www.awsgeek.com/AWS-Summit-Online-EMEA-2020/Introduction-to-AWS-Security/
* https://www.tripwire.com/state-of-security/introduction-aws-security

Concepts
* AWS Shared Responsibility Model 
* EC2
  * techniquement possible d'échapper à l'hyperviseur. Hyperviseur AWS est secret et non public.
  * https://security.stackexchange.com/questions/130274/how-do-big-cloud-providers-guard-against-vm-escape-attacks
  * dedicated hosts
  * https://aws.amazon.com/ec2/nitro/nitro-enclaves/

...

* racine vs IAM "Identity and Access Management" https://aws.amazon.com/iam/
* users / policies / groups / roles / organisations / organizational units (OU)
  * user
    * "root user" "AWS account root" user XXX need strong security and MFA
    * "AIM user" = sub account (ideally mapped 1/1 with employees)
      * no permissions at all at start
  * policy (json) effect / action / resource = attached to one or many IAM user ~template~classe
    * "least privilege"
    * SCP Service Control Policies -> applies to member and OU
  * group
    * easier to attach policies to groups than users
  * role = assumed for temp amount of time




## Utilisation

### choice
* instances vs docker(ECS vs EKS) vs Fargate vs Lambda ???


### Best practices
* "well architected framework"



## Avancé
* performances fluctuantes : http://blog.scalyr.com/2012/10/16/a-systematic-look-at-ec2-io/
* exécuter AMI http://serverfault.com/questions/216176/how-can-i-run-the-ubuntu-ec2-ami-images-locally


## Problèmes rencontrés

