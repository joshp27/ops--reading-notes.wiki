# Ops 401:Readings: Cloud Security Principles and Frameworks


*This topic is relevant because it discusses how to Compute Abstractions on AWS.

## **Explain the levels of abstraction in AWS to someone without a technical background.**

This abstraction allows you to focus on the integration aspects of your application, the flow of data, and the business logic where your workload provides value to your end users.

## **What are the control plane and data plane responsible for in container abstraction?**

- A containers control plane that is responsible for exposing the API and interfaces to define, deploy, and lifecycle containers. This is also sometimes referred to as the container orchestration layer.

- A containers data plane that is responsible for providing capacity (as in CPU/Memory/Network/Storage) so that those containers can actually run and connect to a network. From a practical perspective this is typically a Linux host or less often a Windows host where the containers get started and wired to the network.

## **Where does AWS Lambda fall in the layers of abstraction and what makes it so special?**

 Lambda is an execution environment that allows an AWS customer to run a single function. So instead of having to manage and run a full-blown OS instance to run your code, or having to track all software dependencies in a user-built container to run your code, Lambda allows you to upload your code and let AWS figure out how to run it at scale. 

 What makes Lambda so special is its event-driven model. The key point about Lambda is that you don’t have to manage the infrastructure underneath the function you are running. No need to track the status of the physical hosts, no need to track the capacity of the fleet, no need to patch the OS where the function will be running. In a nutshell, no need to spend time and money on the undifferentiated heavy lifting.

[Refrences](https://aws.amazon.com/blogs/architecture/compute-abstractions-on-aws-a-visual-story/)


### *Things I want to know more about.* 
- How many people to a team does it take to do the average SOC2 audit?