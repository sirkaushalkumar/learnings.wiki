# AWS Certified Solutions Architect Associate (CSAA) Preparation Notes

## Introduction to Cloud Computing  and AWS Global Infrastructure
Data Center is a physical location where we server hosting. A customer can have one or more data centres. It equips secutity, cooling etc.

The problem is usually of cost viz, infrastructure, location, security, cooling etc.

Components of Data Center:
- Network (Backbone)
- Security
- Servers (Compute)
- WAN
- Internet
- Storage
- File Sharing

`In computing, load balancing (or server load balancing) distributes workloads across multiple computing ressources such as computers, a computer cluster, network links,  central processing units, or disk drives. Load balancing aims to optimize resource use, maximize throughput, minimize response time and avoid overload of any single resource.`

`DC Multi-Tenancy is the ability to host multiple client/users on the Same infrastructure, while maintaining isolation and security for each tenant. This implies virtualizing compute/servers and storage`

Servers can be:
- Blade Servers
- Physical Standalone Rack Servers

The evolution was virtualization using hypervisor (virtualization layer). In AWS it is called Elastic Compute Cloud (EC2). <br/>
This ia a conerstone in cloud computing.<br/>
Network, Storage, Security, SLB etc, all can  be virtualized.


### Cloud Computing Definitions
Cloud Computing , often referred to as simply _the cloud_, is the delivery of on-demand computing resources-everything from appliations to data centers-over the internet on a pay-for-use basis <br/>
**Cloud computing** is a type of computing that relies on sharing **computing** resources rather than having local serveers or persona; deviceto handle applications. <br/>
**Cloud Computing** is a kind of _internet-based_ **computing** that provides shared processing resources and data to computers and other devices on demand. <br/>

### Cloud Computing Offerings
- Infrastructure as a Service (IaaS)
- Platform as a Service (PaaS)
- Database as a Service (DaaS)
- Sftware as a Service (SaaS)

### Cloud Deployment Models
- Private cloud for a single tenant
- Public cloud, as a name implies, is shared among multiple tenants
- Hybrid cloud is the composition of two or more private & public clouds


### Cloud vs. On-Premise
- Pros: 
    - OPEX vs CAPEX (operation vs capital), pay for what you use
    - Time to deploy
    - Dev and Test Environements made easier
    - Flexibility of chnages
    - Elasticity
    - Automation
- Cons
    - Lack of Visibility (where is your Data)

### Global IaaS Leaders:
-  Amazon Web Services  (AWS)
- Microsoft Azure 
- IBM 
- Google

### Why become AWS Certified ?
- AWS Certificates are becomin more in demand day by day
- Salary surveys shows that AWS Certified Solutions Architect - Associate slaries average at 120K+
- AWS is growing massively , and is leading the public cloud space which created higher demand for CSA-A's
- The Architect role itself gives you the opportunity to be creative, and the exposure to consulting and pre-sales roles.

### AWS Global Infrastructure (Building Fault Tolerant Application on AWS)

- Regions and Availability Zones:
    - Another key element to achieving greater fault tolerance is to distribute your application geographically.
    - If a single Amazon Web Srvices datacenter fails for any reason, you can protect your application by running it simultaneously in a geographically distant datacenter
    - Amazon Web Services are available in _geographic regions_.
        - When you use AWS, you can specify the Region in which your adta will be stored, instances run, queues  started, and databases instantiated.
    - Regions consist of one or more Availability Zones, are geographically dispersed, and are in separate geographic areas or counteries.
    - Within each Region are Availability Zones (AZs)
        - Availability Zoens are distinct locations that are engineered toi be insulated from failures in other Availability Zones
        - They provide inexpensive, low latency network connectivity to other Availability Zones in the same region.
        - By launching instances in separate Availability Zones you can protect your applications from a failure (unlikely as it might be) that affects an entire zone.
    - the desired goal os to have an independednt copy of each application stack in two or more Availability Zones.
    - To achieve Hight Availability, deploy your application across multiple Availaibility Zones.
    - Use reduntant instances for each tier (e,g., web application, and database) of an application could be placd in distinct Availability Zones thereby creating multi-site solution.
    - To achieve even more fault tolerance with less manual intervention, you can use Elastic Load Balancing.
    -  Note that Auto Scaling can work across multiple Availaibility Zones in an AWS Region.
        - This makes it easier to automate increasing ans decreasing of capacity.
    - You get improved fault tolerance by placing your compute instances behind an Elastic Load Balancer,
        -  This enables the automatic balance of traffic across multiple instances and multiple Availaibility Zones and ensure that only healthy Amazon EC2 instances receive traffic.
    - You can setup Elastic Load Balancer to balance incoming application traffic across Amazon EC2 instances in a single Availaibilty Zone or multiple Availaibility Zones.
    - Elastic Load Balaning can detect the health of Amazon EC2 instances.
    - The multi site solution is available, and by design will cope with individual compenent or even Availability Zone failuers.
    - For single availability Zone, in case of disasterm another AZ will setup, Foe multi Availability Zone, we need to make the configuration maually.
    - You can also use Route 53 to build fault tolerance applications across AWS Region for higher avaialability and Disater Recovery (ELB operates in a region).
    - EBS is avialabilty zone specific, we cannot move it another AZ.
    - Snapshots are in S3. We can create another EBS Volume through  S3. It will be connected to EC2 (created or on standby craeted through Elastic IPs) on Standby and process it.