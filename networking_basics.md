# Cloud Networking Basics

## What is a VPC?
A VPC (Virtual Private Cloud) is a logically isolated network in the cloud where resources are deployed. It allows control over IP address ranges, subnets, routing, and network-level security.  
From an architecture perspective, the VPC defines the **network boundary** of a system.


## CIDR and IP Addressing
CIDR blocks define the IP address range for a VPC and its subnets. Proper CIDR planning is important to avoid IP exhaustion and to support future scaling or network expansion.


## Subnets (Public vs Private)
Subnets divide a VPC into smaller network segments.

- **Public subnets** host resources that need internet access (e.g., load balancers, bastion hosts).
- **Private subnets** host internal resources (e.g., application servers, databases).

This separation reduces attack surface and improves security.

## Route Tables
Route tables control how traffic flows within the VPC and outside it.  
They define where network traffic should go based on destination IP ranges.

Correct routing is essential for connectivity, isolation, and fault control.

## Internet Gateway vs NAT Gateway
- **Internet Gateway (IGW)** allows inbound and outbound internet access for public subnets.
- **NAT Gateway** allows private subnet resources to access the internet **without being publicly exposed**.

This design supports security while still allowing updates and external communication.

## Security Groups vs NACLs
- **Security Groups** act as stateful firewalls at the resource level.
- **Network ACLs** act as stateless filters at the subnet level.

Security Groups are typically used for most access control, while NACLs provide an additional layer of protection.


## Load Balancers (High-Level)
Load balancers distribute traffic across multiple resources to improve availability and scalability.  
They also act as a controlled entry point into the system.
