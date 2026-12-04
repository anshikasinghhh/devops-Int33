# Unit II – Advanced Puppet

## 1. Puppet Configuration
Puppet settings are commonly managed in puppet.conf. Settings can define server identity, environments, certificate handling, logging and run behaviour. Exact settings vary by version and installation.

## 2. Managing Packages in Puppet
The package resource installs, removes or maintains software versions through the platform's package provider.
```puppet
package { 'git': ensure => installed }
```
Common states include installed, absent and a specific version where supported.

## 3. Puppet Modules
A module is reusable, structured Puppet content containing manifests, files, templates and metadata. Example structure:
```text
modules/webserver/manifests/init.pp
modules/webserver/files/
modules/webserver/templates/
modules/webserver/metadata.json
```
Modules improve reuse, organisation, sharing and maintenance.

## 4. Monitoring Web Servers
Puppet can install monitoring agents, deploy their configuration, manage packages and ensure services are running. A monitoring platform performs ongoing checks and alerting; Puppet maintains the monitoring setup.

## 5. Load Balancing Clusters
A load balancer distributes incoming requests among backend servers. Puppet can install/configure the load balancer, backend lists, health checks and services. The load balancer distributes traffic; Puppet manages its configuration.

## 6. Scaling Puppet Environment
Horizontal scaling adds nodes and applies the same roles/modules. Vertical scaling increases resources such as CPU or memory on existing machines. Puppet standardises software configuration on new or resized nodes; the infrastructure platform controls compute capacity.

## 7. Connecting Puppet Agent with Puppet Master
The agent identifies the server, establishes a secure connection, authenticates with certificates, submits facts, requests a catalog, applies it and reports results. DNS, firewall, certificate, time and version problems can prevent connection.

## 8. Making Configuration Dynamic
Dynamic configuration uses facts, variables and node roles to select values. Example:
```puppet
if $facts['os']['family'] == 'Debian' {
  $web_package = 'nginx'
} else {
  $web_package = 'nginx'
}
package { $web_package: ensure => installed }
```
This demonstrates conditional structure; real OS-specific configurations may need different package names or paths.

## 9. Extending Puppet
Puppet can be extended with custom facts, functions, resource types/providers, tasks and modules. Custom facts add node data; functions perform reusable logic; resource types/providers manage specialised resources. Extensions should be tested, documented and reviewed for security.

## 10. Puppet Classes and Functions (including Custom Functions)
**Classes** organise configuration and declare resources. **Functions** encapsulate reusable calculations, validation or transformations during catalog compilation, depending on the Puppet function API/version. Classes manage configuration resources; functions perform logic.
```puppet
class profile::web {
  package { 'nginx': ensure => installed }
}
```

## 11. Using Puppet via Command Line
Common commands: `puppet --version` displays version; `puppet agent --test` triggers an agent run; `puppet apply file.pp` applies a manifest locally; `puppet parser validate file.pp` validates syntax where supported. Confirm options with `puppet help` for the installed release.

## 12. Managing Resources with puppet apply
`puppet apply` applies manifests locally without a central server for that run. Example:
```puppet
file { '/tmp/hello.txt':
  ensure  => file,
  content => "Hello from Puppet\n",
  mode    => '0644',
}
```
Run with `sudo puppet apply hello.pp`. A resource has a type, title and attributes; common types include package, file, service, user and group.

## 13. Puppet Manifests
Manifests are .pp files containing resource declarations, classes, variables, conditionals and relationships. Keep them readable, use meaningful names and declare dependencies with metaparameters such as require, before, notify and subscribe.

**Exam focus:** Modules package reusable code; classes organise resources; manifests declare desired state; puppet apply applies manifests locally.