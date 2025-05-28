Voir aussi [[AWS]], [[GCP]], [[Cloudflare]], [[Netlify]]...


## Introduction

"someone else's computer"

According to [[AWS]]: https://aws.amazon.com/what-is-cloud-computing/
> We define cloud computing as
> * the on-demand delivery of IT resources over the internet
> * with pay-as-you-go pricing.
> 
> This means that you can make requests for IT resources like compute, networking, storage, analytics, or other types of resources, and then they're made available for you on demand.
> You don't pay for the resource upfront. Instead, you just provision and pay at the end of the month. 

Concepts
* flavors https://aws.amazon.com/types-of-cloud-computing/
  * models
    * Infrastructure as a Service (IaaS)
    * Platform as a Service (PaaS)
    * Software as a Service (SaaS)
  * Deployment Models
    * private cloud
    * hybrid cloud
    * public Cloud
* Elasticity = the ability to dynamically adjust the capacity of a service or resource based on demand. Scaling can be vertical (e.g. increase instance size) or horizontal (e.g. add more EC2 instances).
* cloud portability
  * https://www.infoworld.com/article/3095894/why-cloud-workload-portability-is-a-pipe-dream.html
  * Each public cloud has its own nuances, and those nuances make portability ... less portable
  * multi cloud, “accidental multicloud” vs “intentional multicloud”
  * VM-centric to container-centric = supposed to help
* cloud native https://thenewstack.io/cloud-native/10-key-attributes-of-cloud-native-applications/
* Adoption phases
  1. Envision
  1. Align
  1. Launch
  1. Scale
  1. Post-adoption
* Types of workload
  * Business-Critical Workloads = highest priority workloads requiring the highest level of compliance stringency, security, and availability. Breaches or downtime could result in the halt of service, loss of customer trust, reputational damage, and drastic loss in productivity
  * Strategic External-facing Workloads = support and impact one or more organizational, are designed to provide differentiated value and competitive advantage. They are customer facing and provide business value through the customers that use them. Breaches or downtime could have a damaging impact on the organization (…) and a moderate disruption in functionality of services examples online mobile banking applications
  * Strategic Internal-facing Workloads = have a large scope and a role at the organizational level or across business-level functions. They support strategic internal functions that are important to organizational or key team functionality. Breaches or downtime could result in degraded organization or business functions, data exposure or loss would be difficult to recover from, a potential for financial impact, and lost productivity for affected job roles and users. Some examples of important applications include simulators, data monitoring applications, content management systems, and supply chain management applications.
  * Internal Business Workloads = support the internal functional needs of the organization or business and access internal data. (problems) cause significant damage resulting in moderate financial loss, mild to serious disruptions in functionality and productivity for affected job roles and users, potentially negative publicity, and moderate unplanned expenditure to recover. Some examples of internal support workloads include employee attendance monitoring, warehouse applications, and customer relationship management (CRM) applications.
  * General Use Workloads = support access to public data and provide support to end-user functions. Breaches and downtime could result in minor impacts such as a minor financial loss, small effects on business function, and minimal effort or cost to recover. Some examples of general support workloads include job portals, social sites, and front-end support applications.
  * Experimentation or Testing Workloads = do not contain production, sensitive, or PII data. Breaches or downtime only affects teams doing experimentation and testing. Downtime or data loss is acceptable and expected. There would be no or nominal legal, financial, or productivity impact, with recovery being a part of planned normal experimentation effort and cost. Some examples of experimentation or testing workloads include proof-of-concept, service or feature evaluation, and offline chaos engineering test systems.


## Sécurité


## Architecture

* event driven https://www.awsgeek.com/AWS-Summit-Online-EMEA-2020/Event-Driven-Architecture/
  * event = "sth that happens"
  * events tell us a fact
  * immutable time series
  * events vs API commands
* flux
