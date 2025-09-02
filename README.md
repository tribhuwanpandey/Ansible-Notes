# Ansible

Ansible is a **Configuration Management Tool**.

Ansible is managed by **System Administrators**.

---

## System Administrator

In every project, we use multiple machines to set up infrastructure for our application.

All these machines are managed by a **System Administrator**.

The roles and responsibilities of a System Administrator include managing configuration for machines manually.

---

## Configuration Management

Configuration Management is a method through which we **automate** admin tasks like:

- Creating users
- Installing software
- Adding, updating, deleting data
- Data backup

Anything required for our project setup.

Configuration management tools turn your **code into infrastructure**, making it:

- Testable  
- Repeatable  
- Versionable  

**Infrastructure** refers to the composite of:

- Software  
- Network  
- People  
- Process  

> If we have hundreds of machines, manual configuration management becomes difficult.

### Problems with Manual Configuration:

- Time-consuming  
- Error-prone  
- Repetitive tasks  

### To avoid this, Automation Configuration Management Tools came into the market:

- **Ansible** (Trending Tool)  
- Chef  
- Puppet  

---

## Push vs Pull Based Architecture

- **Ansible** works on a **Push** mechanism  
- **Chef** and **Puppet** work on a **Pull** mechanism  

---

# Ansible Overview

- Ansible is a **DevOps Configuration Management** tool, known for its simplicity.
- **Open-source** software developed by **Michael DeHaan** and owned by **RedHat**.
- Used for **IT configuration management**, **deployment**, and **orchestration**.
- Easy to deploy as it is **agentless** — works via **SSH**.
- Uses the **master-slave** concept.
- Automates jobs using **Playbooks** written in **YAML** (Yet Another Markup Language).
- Defines **Infrastructure as Code (IaC)**.
- Designed for **multi-tier deployments**.
- Uses a **hosts file** to group and manage machines.
- GUI is called **Ansible Tower** (drag and drop interface).
- Written in **Python** and depends on Python.
- Doesn’t require software installed on managed machines.
- Can manage **multiple systems in parallel** — ideal for large-scale deployments.
- Used for tasks like software installation, file management, and service management.
- Main Components:  
  - **Playbooks**  
  - **Configuration Management**  
  - **Deployment**

---

## History

- Developed in **Feb 2012** by **Michael Dehaan**
- Acquired by **RedHat** in **2013**
- Available for OS like Oracle Linux, Debian, CentOS, RHEL
- Over the years, added many features including:
  - Security enhancements
  - Cloud provider support
  - Windows system support
- Used for both **on-prem** and **cloud** environments
- Ansible **turns your code into infrastructure**

---

## Ansible Features

- Agentless management via **SSH**
- Written in **Python**
- **YAML-based playbooks** (human and machine-readable)
- Secure connections using **SSH**
- **Push-based architecture**
- Lightweight and fast
- Easy integration with existing tools
- Suitable for managing large-scale environments

---

## Why Ansible?

- Automates and simplifies **repetitive and complex** tasks
- **Open-source**, saves time and human effort
- Easy to learn and implement
- Doesn’t require agents on client nodes
- Lightweight and fast deployments
- Ideal for managing **multiple servers** with similar configurations
- Reduces manual errors and skipped steps
- Follows: _Describe the Desired State of the System_

---

## Ansible Uses

- **Agentless Architecture** – no need for software on remote nodes
- **Open-source** – widely used and community-supported
- **Simple Syntax** – YAML-based, easy for anyone to read/write
- **Ease of Use** – handles complex infrastructure easily
- **Powerful & Flexible** – supports complex IT workflows
- **Efficient** – no extra load on server resources
- **Secure** – encrypted SSH-based communication
- **Configuration Management** – automates provisioning, deployment, infra management
- **Scalability** – manage thousands of machines at once
- **Integration** – works with Docker, Kubernetes, AWS, etc.

---

## What Can Ansible Do?

1. Configuration Management  
2. App Deployment  
3. Continuous Delivery  


## Ansible Work-flow / Ansible Architecture

![alt text](image.png)

## Ansible Master-Slave Architecture

Ansible uses a **Master-Slave Architecture**.

- The machine on which Ansible is installed is called the **Master Node** / **Control Node** / **Ansible Server**.
- The machines that are managed by the Master Node are called **Host Nodes** / **Slave Nodes**.

---

## How It Works

- Inside the Master Node, we write **Playbooks** to automate configuration management.
- Playbooks are written in **YAML** (Yet Another Markup Language).
- Ansible connects to your nodes and pushes out small programs called **Ansible Modules**.
- The Master Node connects to Host Nodes through **SSH** and executes modules on the host machines to perform tasks like software installation.
- After execution, the modules are **removed** from the host machines.
- The Master Node controls the **entire execution** of the playbook.
- The **Inventory File** provides the list of hosts where Ansible modules need to be run.

---

## Core Components of Ansible Automation

1. **Control Node / Master Node**  
   - The machine that contains the Ansible server.  
   - It controls other Host Nodes.

2. **Managed Nodes / Host Nodes**  
   - The nodes which are managed or controlled by Ansible.

3. **Ansible Playbook**  
   - Playbooks are used to automate configurations on Host Nodes.  
   - Written in **YAML** format.  
   - A playbook is a collection of **tasks** that are run on one or more host nodes.

---

## Inventory File

- The **Inventory File** is used to store the IP addresses or hostnames of the target servers.
- Hosts can be **listed and grouped** for easier management.

**Default location:**  
```bash
/etc/ansible/hosts
```

# Blank lines are ignored

# Ungrouped hosts
192.168.122.1    # Private_IP
192.168.122.2
192.168.122.3

[webservers]
192.168.122.1
#192.168.122.2
192.168.122.3

[dbserver]
192.168.122.1
192.168.122.2 	
silver-db1    # hostname
silver-db2

