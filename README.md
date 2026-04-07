<img src="https://cdn.prod.website-files.com/677c400686e724409a5a7409/6790ad949cf622dc8dcd9fe4_nextwork-logo-leather.svg" alt="NextWork" width="300" />

# Build a Virtual Private Cloud

**Project Link:** [View Project](http://learn.nextwork.org/projects/aws-networks-vpc)

**Author:** Nii OB  
**Email:** niiobdavid@gmail.com

---

## Build a Virtual Private Cloud (VPC)

![Image](http://learn.nextwork.org/genuine_navy_mysterious_monkey/uploads/aws-networks-vpc_2facf927)

---

## Introducing Today's Project!

In this project, I will demonstrate how to Build a Virtual Private Cloud in AWS. 
I'm doing this project to learn the core of AWS networking.

### What is Amazon VPC?

Amazon VPC is a service that allows you to create a logically isolated virtual network within AWS, where you can launch and manage your cloud resources.

It is useful because it gives you full control over your network configuration, including IP address ranges, subnets, routing, and security, enabling you to build secure, scalable, and well-structured cloud environments.

In today’s project, I used Amazon VPC to create a secure and isolated virtual network where I could launch and manage resources, configure subnets, enable internet connectivity, and control how traffic flows within my environment.

### Personal reflection

This project took me about 30mins. Could've been shorter but I wanted to try new things.

One thing I didn't expect in this project was having to first detach the internet gateway and delete it, then delete the subnet, and only when nothing depends on the VPC would AWS allow me to delete the VPC.

---

## Virtual Private Clouds (VPCs)

### What I did in this step

In this step, I will create a Virtual Private Cloud (VPC) because it allows me to define a secure and isolated network within AWS, where I can control IP address ranges, subnets, routing, and access to my resources.

### How VPCs work

VPCs are private, isolated sections of a public cloud where you can launch resources.

### Why there is a default VPC in AWS accounts

There was already a default VPC in my account ever since my AWS account was created. This is because AWS automatically provisions a default VPC in each region to make it easy for users to launch resources quickly without needing to configure networking from scratch.

![Image](http://learn.nextwork.org/genuine_navy_mysterious_monkey/uploads/aws-networks-vpc_2facf927)

### Defining IPv4 CIDR blocks

To set up my VPC, I had to define an IPv4 CIDR block, which is a range of IP addresses (written in CIDR notation, e.g., 10.0.0.0/16) that determines how many private IP addresses are available within my VPC in AWS and how they are distributed across my network.

---

## Subnets

### What I did in this step

In this step, I will launch a subnet inside my VPC because it allows me to divide my VPC into smaller, organized network segments where I can place resources in specific availability zones and control their accessibility within AWS.

### Creating and configuring subnets

Subnets are smaller segments or subdivisions of a VPC’s IP address range that allow for organizing and isolating resources within the network. There are already subnets existing in my account, one for every Availability Zone in the Region I've set up my VPC in, because AWS automatically creates default subnets in each Availability Zone (AZ) to make it easy to launch resources without manual network setup.
SInce my region is Cape Town (af-south-1), which has 3 Availability Zones, I have 3 default subnets already

### Public vs private subnets

The difference between public and private subnets are how they handle internet access. A public subnet allows resources to communicate directly with the internet, while a private subnet restricts direct internet access. For a subnet to be considered public, it has to be associated with a route table that has a route to an Internet Gateway, and the resources within it must have public IP addresses to enable communication with the internet in AWS.

![Image](http://learn.nextwork.org/genuine_navy_mysterious_monkey/uploads/aws-networks-vpc_157c4219)

### Auto-assigning public IPv4 addresses

Once I created my subnet, I enabled auto-assign public IPv4 address. This setting makes sure that any instance launched in the subnet automatically receives a public IP address, so that it can communicate directly with the internet without requiring manual configuration in.

---

## Internet gateways

### What I did in this step

In this step, I will create an internet gateway because it enables communication between my VPC and the internet, allowing resources in public subnets to send and receive traffic externally within AWS.

### Setting up internet gateways

Internet gateways are the key VPC components that allow internet access for the resources in my VPC/subnet. An internet gateway is also how users in the public can access my
resources in a public subnet.

Attaching an internet gateway to a VPC means linking the gateway to the VPC so that resources within the VPC can route traffic to and from the internet. 
In short, the VPC and all instances with public IP Addresses can now access the internet.
If I missed this step, resources in my VPC (even those in a public subnet) would not be able to access the internet or be accessed from it, because there would be no path for external traffic in AWS.

![Image](http://learn.nextwork.org/genuine_navy_mysterious_monkey/uploads/aws-networks-vpc_4ae90410)

---

## Using the AWS CLI

### What I'm doing in this extension

In this project extension, I will use AWS CloudShell to run AWS CLI commands to set up a VPC, subnet, and internet gateway because it allows me to provision and manage resources programmatically, making the process faster, repeatable, and closer to real-world DevOps practices in AWS

### Exploring CloudShell and CLI

VPC resources could also be created with CloudShell, which is a browser-based shell environment provided by AWS that comes preconfigured with AWS tools and credentials, allowing me to run commands without installing anything locally. 
CLI is a Command Line Interface, which is a tool that let's me interact with AWS services by typing commands instead of using the graphical user interface, enabling automation and scripting.

### Debugging my setup

To set up a VPC or a subnet, you can use the command 'aws ec2 create-vpc' or 'aws ec2 create-subnet'.
Make sure to avoid errors by including required parameters such as the correct --cidr-block, specifying the --vpc-id when creating a subnet, and setting the appropriate --region, as well as ensuring your command syntax and formatting are accurate.

![Image](http://learn.nextwork.org/genuine_navy_mysterious_monkey/uploads/aws-networks-vpc_9b2465411)

### Comparing CloudShell vs AWS Console

Compared to using the AWS Console, an advantage of using commands is that they allow for automation, faster execution, and repeatability, which is essential for scripting and managing infrastructure at scale in AWS. An advantage of using the Console is that it provides a visual, user-friendly interface that makes it easier to understand configurations and is more beginner-friendly when learning new services. Overall, I preferred using the Console for its simplicity and clarity while learning, but the CLI for its efficiency and real-world applicability.

---

---
