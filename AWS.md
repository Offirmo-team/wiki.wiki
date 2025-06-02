

**A**mazon **W**eb **S**ervices Voir aussi [[cloud]], [[kubernetes]], [[serverless]], [[virtualisation]]...

Liens rapides:
* **[Dashboard↗](https://ap-southeast-2.console.aws.amazon.com/console/home)**
* https://aws.amazon.com/
  * https://aws.amazon.com/marketplace
* https://explore.skillbuilder.aws/


## Introduction

* +++ explication des services https://expeditedsecurity.com/aws-in-plain-english/
* +++ explanation diagrams https://www.awsgeek.com/
  * element table https://www.awsgeek.com/Periodic-Table-of-Amazon-Web-Services/


### Concepts
* official glossary https://docs.aws.amazon.com/glossary/latest/reference/glos-chap.html
* ++ "getting started guide" https://aws.amazon.com/getting-started/cloud-essentials/

Words
* workload = collection of resources and code that delivers business value, such as an application or backend process
* IAM "Identity and Access Management" https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies.html
  * AWS account root user
    * As a best practice, do not use the root user for everyday tasks.
  * IAM identity, policy, user, group
  * IAM user = identity within your AWS account that has specific permissions for a single person or application
    * ideally avoid long-term cred, instead rely on temp creds. also rotate keys regularly
    * Temporary IAM user permissions – An IAM user or role can assume an IAM role to temporarily take on different permissions for a specific task
  * IAM policy = a document that grants or denies permissions to AWS services and resources
    * Although you can attach IAM policies to an IAM group, this would not be the best choice for this scenario of an employee only needs to be granted temporary permissions.
  * IAM group = an identity that specifies a collection of IAM users. You can't sign in as a group
  * IAM role = an identity that has specific permissions. It is similar to an IAM user, but is not associated with a specific person. An IAM role is an identity that you can assume to gain temporary access to permissions. When someone assumes an IAM role, they abandon all permissions that they had under a previous role and assume the permissions of the new role. IAM roles are ideal for situations in which access to services or resources needs to be granted temporarily instead of long-term.
  * IAM Identity Center = SSO
  * SCP Service control policies enable you to centrally control permissions for the accounts in your organization. An SCP is not the best choice for granting temporary permissions to an individual employee.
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
      * DynamoDB = key/value
        * has an accelerator
      * DocumentDb = Mongo
    * Neptune = graph
    * Quantum ledger (QLDB) = immutable
    * Data Warehouse: Redshift
    * ElastiCache caching layers
* AWS Cloud Adoption Framework
  * perspectives: business, governance, Ops, People

### core services
* Cloudfront = CDN
  * Lambda@edge https://aws.amazon.com/lambda/edge/
* Elastic Compute Cloud (EC2)
  * + related instance store or EBS
* Elastic Kubernetes Service (EKS)
* Simple Storage Service (S3) = objects
* Elastic Block Storage EBS = files ATTACHED TO A COMPUTE
* Elastic File System (EFS) = shared files region level
* Aurora = compatible MySQL & PostgreSQL
* Redshift = Data Warehouse
* SageMaker = Machine Learning
* security:
  * AWS guard duty = intelligent threat detection
  * AWS shield = DDOS
  * AWS inspector = best practices
  * AWS WAF = firewall
  * security group = virtual firewall = feature of EC2
  * ACL = subnet level = section of a VPC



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
Liens rapides:
* https://www.aws.training/Certification
* https://cp.certmetrics.com/amazon/en/schedule/schedule-exam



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


## bachotage AWS CCP
* https://d1.awsstatic.com/training-and-certification/docs-cloud-practitioner/AWS-Certified-Cloud-Practitioner_Exam-Guide.pdf
* official practice questions https://explore.skillbuilder.aws/learn/course/internal/view/elearning/14050/exam-prep-official-question-set-aws-certified-cloud-practitioner-clf-c02-english
* free training https://www.w3schools.com/quiztest/quiztest.php?qtest=AWSCE



The exam has the following content domains and weightings:
• Domain 1: Cloud Concepts (24% of scored content)
• Domain 2: Security and Compliance (30% of scored content)
• Domain 3: Cloud Technology and Services (34% of scored content)
• Domain 4: Billing, Pricing, and Support (12% of scored content)


Support plans: https://aws.amazon.com/premiumsupport/plans/
* Basic (no tech support)
* Dev =
* Biz = Trusted Advisor, phone support
* Enterprise on ramp = TAM
* Enterprise =

Dev activity
* CodeCommit = git
* CodePipeline = CD
* CodeBuild = CI
* CodeArtifact = stores builds? = npm proxy
