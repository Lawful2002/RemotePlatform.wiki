# Technical Design Doc

## **Goal**
Create an web application that provides users the facility to host a temporary machine based on either one of many predetermined options, or based on a custom configuration provided by the user.

## Solution Requirements
The solution should be able to provide the users a simple to understand and navigate web interface through which they should be able to create a temporary virtual machine of their choice on a remote server, which should then be accessible via the web interface only.

## Glossary
* **VM** : Virtual Machine
* **RDP** : Remote Desktop Protocol
* **gRPC** : Google Remote Procedure Call
* **Frontend** : User facing interface
* **Service Backend** : Mediator between the frontend and the machine creation service, manages the allocation of machines
* **VM Creation Engine** : Handles the actual creation and management of machines, called by the service backend

## **Non Goals**
Creation of long lived machines and machines that are accessible outside of the platform (eg. via SSH, or VNC). 
VMs which can access the internet.
VMs with GPU support.
APIs to create machines using external requests

## **Assumptions**
The only major assumption is that it is possible to programatically create and manage VMs on a device based on requests send through the frontend.

## **High Level Solution**
The application consists of a web based interface that the user use to select their VM configuration of choice and interact with the VM either by using the terminal or a GUI. The frontend service would be responsible for logial processing related to the frontend (eg. selection of a VM, configuration etc.) and would pass this information on to the service backend that acts as an intermediator between the frontend and the actual VM creation engine. This service creates configuration files for the VM that will then be executed by the VM creation engine to create the requested VM. This VM would then be embedded into the frontend.

The frontend would be a React (possibly Next.js) based web application that would be the interface for the users. The frontend service would then call the service backend, to create the configuration files necessary to start the VM on the creation engine. The service engine would be based on golang and would communicate with the VM creation engine using RPC (gRPC).

### **High level architecural diagram**
![image](https://github.com/Lawful2002/RemotePlatform/assets/73544247/803fbf31-4cd5-49f0-930e-0a05f3848cd7)

