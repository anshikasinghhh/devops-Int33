# Unit V – Introduction to Ansible

## 1. Introduction to Ansible and Configuration Management
Ansible is an open-source automation/configuration management tool for software installation, server configuration, user management, application deployment and orchestration. It uses YAML playbooks and commonly connects to Linux targets over SSH.

## 2. How Ansible Works
Ansible commonly uses an agentless push model: administrator runs Ansible on a control node; inventory identifies hosts; Ansible connects using SSH or another connection plugin; modules perform tasks; results return to the control node. Linux targets generally do not need a continuously running Ansible agent, though connectivity/authentication and module prerequisites are required.

## 3. Modern Infrastructure Management
Ansible automates on-premises servers, cloud VMs, containers, network devices and application services. Use cases include configuration, deployment, package/service management, user access and repeated operational tasks.

## 4. Ansible and Red Hat
Ansible was created by Michael DeHaan and later became part of Red Hat. Ansible Core is the community automation engine; Red Hat also provides enterprise automation products with centralised management/governance capabilities.

## 5. Ansible Architecture
**Control node:** runs Ansible. **Managed nodes:** target systems. **Inventory:** hosts/groups. **Modules:** perform work. **Plugins:** extend connections, inventory and output. **Playbooks:** YAML automation instructions. **Collections:** packages of modules, plugins, roles and content.

## 6. Infrastructure Management: From Shell Scripts to Ansible
Shell scripts run command sequences but can be difficult to maintain across many hosts/platforms. Ansible adds structured inventory, reusable modules, YAML playbooks, variables, conditions, loops, handlers and execution reports. Idempotency means repeated runs converge on the same desired state; modules often support it, but raw shell commands are not automatically idempotent.

## 7. Installing Ansible
Install Ansible on the control node using a supported OS package or Python-based method. Verify with `ansible --version`, test connectivity/authentication to a managed node and install required collections. Managed Linux nodes usually do not need Ansible installed.

## 8. Creating a Basic Inventory File
Inventory identifies target hosts and groups. INI example:
```ini
[web]
web1.example.com
web2.example.com
[db]
db1.example.com
```
Inventory can also be YAML and can define connection variables. Do not store secrets in plain-text inventory.

## 9. Using Ansible with Vagrant: Setup and Usage
Vagrant creates reproducible development VMs using a provider such as VirtualBox. Install Vagrant/provider, define machines in a Vagrantfile, configure Ansible as a Vagrant provisioner or use Vagrant SSH details, start the VMs and run playbooks. Vagrant creates test machines; Ansible configures them.

**Exam focus:** Ansible is commonly agentless and push-based; inventory identifies hosts, modules perform tasks and playbooks organise automation.