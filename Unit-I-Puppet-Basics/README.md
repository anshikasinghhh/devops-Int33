# Unit I – Puppet Basics

## 1. Configuration Management System
Configuration management (CM) is the practice of defining, maintaining and controlling server/software settings consistently. Settings include packages, users, services, files, permissions and application versions. It prevents configuration drift and reduces repetitive manual work. Benefits include consistency, repeatability, fewer errors, easier auditing and scaling.

## 2. Configuration Management: Pull and Push
- **Push:** A central controller sends configuration to targets when instructed. Ansible commonly uses this model.
- **Pull:** Each managed node contacts a central server and retrieves its configuration. Puppet agents commonly use this model.
Push gives the controller direct orchestration; pull allows nodes to check in independently and repeatedly enforce desired state.

## 3. Introduction to Puppet and Why Puppet
Puppet is an infrastructure automation and configuration management platform. It uses a declarative approach: describe the desired state, and Puppet works to make the machine match it. It automates repetitive administration, maintains consistency, detects drift and supports reusable code.

## 4. Components of Puppet
- **Puppet Server/Master:** Stores code, compiles catalogs and serves agents.
- **Puppet Agent/Client:** Requests and applies configuration on a managed node.
- **Manifest:** Puppet source file declaring resources.
- **Module:** Reusable collection of manifests, files, templates and metadata.
- **Catalog:** Compiled description of resources and relationships for a node.
- **Facts:** Information collected about a node.
- **Certificate Authority:** Issues/signs certificates for trusted agent-server identity.

## 5. Puppet Architecture
An agent gathers facts, securely contacts Puppet Server, authenticates with its certificate, requests a catalog, receives the compiled catalog, applies required changes and reports the result. Communication is normally protected with TLS. Puppet can also apply manifests locally.

## 6. Puppet Master: Manifest, Template, Files, Certificate Authority
**Manifest:** A .pp file declaring resources. Example:
```puppet
package { 'nginx': ensure => installed }
service { 'nginx': ensure => running, enable => true, require => Package['nginx'] }
```
**Template:** Generates dynamic configuration files, commonly using EPP or ERB. **Files:** Puppet can manage content, source, ownership and permissions. **Certificate Authority:** Signs certificate requests so agents and server can authenticate each other.

## 7. Puppet Clients: Agent
An agent is installed on each managed node. It gathers facts, authenticates, requests its catalog, applies resources and reports changes/failures. It may run periodically or be triggered manually.

## 8. Facter
Facter collects system information such as OS, version, hostname, IP address, CPU architecture and memory. These facts allow manifests to adapt to the target system. Facts are system information, not the same as user-defined variables.

## 9. Installation of Puppet
General sequence: check OS support; configure the official Puppet package repository; install Puppet Server; install agents on managed nodes; configure server identity; start services; complete certificate registration; verify communication. Commands and package names vary by OS and release.

## 10. Puppet Development in Isolation
Develop and test manifests in a controlled environment such as a disposable VM or test node before production. Keep code in version control, validate syntax, test on representative OS versions, review dependencies and avoid destructive production experiments.

**Exam focus:** Puppet is declarative and commonly agent/pull-based; manifests declare resources, catalogs describe desired state, and agents apply catalogs.