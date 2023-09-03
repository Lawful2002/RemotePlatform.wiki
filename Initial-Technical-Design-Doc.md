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
* Creation of long lived machines and machines that are accessible outside of the platform (eg. via SSH, or VNC). 
* VMs which can access the internet.
* VMs with GPU support.
* APIs to create machines using external requests.

## **Assumptions**
The only major assumption is that it is possible to programatically create and manage VMs on a device based on requests send through the frontend.

## **High Level Solution**
The application consists of a web based interface that the user use to select their VM configuration of choice and interact with the VM either by using the terminal or a GUI. The frontend service would be responsible for logial processing related to the frontend (eg. selection of a VM, configuration etc.) and would pass this information on to the service backend that acts as an intermediator between the frontend and the actual VM creation engine. This service creates configuration files for the VM that will then be executed by the VM creation engine to create the requested VM. This VM would then be embedded into the frontend.

The frontend would be a React (possibly Next.js) based web application that would be the interface for the users. The frontend service would then call the service backend, to create the configuration files necessary to start the VM on the creation engine. The service engine would be based on golang and would communicate with the VM creation engine using RPC (gRPC).

### **High level architecural diagram**
![image](https://github.com/Lawful2002/RemotePlatform/assets/73544247/803fbf31-4cd5-49f0-930e-0a05f3848cd7)

### Basic Flow
* The user selects the device configuration from the web interface (or alternatively uploads a Dockerfile).
* This request is then sent to the Service Backend that either creates a Dockerfile based on the selected machine configuration or if the user uploaded a Dockerfile, the uploaded file is sanitized and edited accordingly.
* Once a configuration is finalized, the service backend then sends a procedure call to the Machine Creation Engine, which uses a machine manager to create a docker instance based on the requested configuration, after which this machine will be embedded into the frontend via the service backend.
* If the user exists the web page, the component destructor should trigger the service backend to request the termination of the instance of the machine.

## Architectural decisions
### Tech Stack
#### <u>Decision 1: React for the frontend</u>
Alternative(s) considered: Angular, Vue
<table>
<tr><th></th><th>React</th><th>Angular</th><th>Vue</th></tr>
<tr><th>Performance</th><td>Fastest first contentful paint and speed index</td><td>Second fastest first contentful paint and speed index</td><td>Slowest first contentful paint and speed index</td></tr>
<tr><th>Bundle Size</th><td>Second smallest bundle size</td><td>Largest bundle size</td><td>Smallest bundle size</td></tr>
<tr><th>Demand</th><td>Highest Industry Demand</td><td>Lowest Industry Demand</td><td>Second Largest Industry Demand</td></tr>
<tr><th>Scalibilty</th><td>High</td><td>High</td><td>Low</td></tr>
</table>

Based on the above factors along with the low complexity of the frontend using **React** for the frontend seems like the best option.

#### <u>Decision 2: Node (Typescript) for the service backend</u>
Alternative(s) considered: Django (Python), Springboot (Java)
* Given that Node is highly scalable, good for event driven applications and generally has a smaller development time compared to Django and Spring, using Node for the service backend seems like the best option. Also considering that the service backend only ever calls the machine creation engine and doesn't need to make system calls or perform any significant computations, using Django and Spring is not necessary.

#### <u>Decision 3: Golang for the machine creation engine</u>
Alternative(s) considered: Python
* As the Machine Creation Engine is primarily a scripting based server that makes system calls to create and manage machines, Golang seems to be the option for this service given its high performace compared to Python. Also Go features great support for RPC and protocol buffers which makes it the ideal candidate for this application, as the Machine Creation Engine communicates with the service engine using RPC (gRPC).

#### <u>Decision 4: Apache Guacamole for machine embedding</u>
Alternative(s) considered: Myrtille
* Myrtille is similar to Guacamole in that it's an RDP client running through an HTTP(s) gateway. However, unlike Guacamole, it is more specifically intended for Windows as it uses the IIS and the . NET (C#) framework. Also Guacamole being a more mature solution, makes it the best option for this project.


### Platform
#### <u>Decision 1: Docker for machine creation</u>
Alternative(s) considered: IaaS solutions (Azure, AWS)
* While it is possible to programmatically possible to create and manage VMs using IaaS solutions like Azure and AWS, Docker is chosen for this application, even though IaaS solutions would be better in terms of availabilty and scalibilty, simply because of the ease of programming a Docker based solution and the high price of maintaining an IaaS solution for a small experimental project such as this one. 

## Future Scope
* Add functionality to automatically find and terminate idle machines.
* Add a mandatory sign-in option and track machine hours used by a particular account and enforce monthly limits (subscription based service).
* Migrate the machine creation from a Docker based solution to IaaS solutions like Azure and AWS.
* Create a routine to automatically clear least used Docker images from the machine creation host.
* Add a system to restrict the Docker images that can be used in the custom Dockerfiles created/uploaded by the users.
* Create and expose an API endpoint to allow users to create machines that can be accessed outside of the web application through SSH.