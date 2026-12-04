# Unit III – Nagios Monitoring

## 1. Continuous Monitoring: Definition, Importance, Benefits
Continuous monitoring is ongoing observation of systems, applications, networks and services using checks, metrics, logs and alerts. It detects outages and degradation early. Benefits include faster incident response, reduced downtime, trend analysis, capacity planning and proactive operations.

## 2. Introduction to Nagios
Nagios is an IT infrastructure monitoring system for hosts, services and network resources. Checks report states such as OK, WARNING, CRITICAL and UNKNOWN. Configured notifications alert administrators to problems.

## 3. Features and Architecture
Features include host/service checks, plugins, notifications, a web interface, event handling and downtime scheduling. Architecture: Nagios Core schedules checks; plugins execute checks; configuration defines objects; the web interface displays results; notification mechanisms alert contacts.

## 4. Plugins, Soft States and Hard States
**Plugins** are programs/scripts that check a host or service and return a Nagios-compatible result. Examples: HTTP response, port availability, disk space, CPU load and DNS resolution. **Soft state:** a newly changed state still within its retry period. **Hard state:** a confirmed state after configured checks/rules. Hard problem states may trigger notifications and event handlers.

## 5. Installation using Package Managers (apt-get/dpkg, yum/rpm)
Debian/Ubuntu commonly use apt-get and dpkg with .deb packages; RHEL/Fedora families commonly use yum/dnf and rpm with .rpm packages. Higher-level tools resolve dependencies from repositories; lower-level tools manage package files/database. Nagios availability varies by distribution; some installations use source builds.

## 6. Installing Prerequisites
Typical prerequisites: supported Linux OS, administrative access, development libraries/compiler if building from source, web server, Nagios Core, plugins, network access, monitoring user and correct permissions. Exact requirements depend on OS and Nagios release.

## 7. Setting up Web Server
The Nagios Core web interface is commonly served by Apache. Configure the web server interface/CGI paths, authentication and permissions. Nagios Core performs monitoring; the web server serves the browser interface. Restrict access to authorised users.

## 8. Command-Line Interfaces
CLI administration includes validating configuration, starting/stopping/checking services, inspecting logs/status files, running plugins manually and installing/updating packages. Commands differ by OS and installation method. Validate configuration before reload.

## 9. Nagios Configuration
Configuration objects include **hosts** (devices), **services** (checks attached to hosts), **commands** (plugin invocation), **contacts/contact groups** (notification recipients), **time periods** and **dependencies**. Configuration may be split across files; validate syntax and object relationships.

## 10. Monitoring Web Servers
Checks can test host reachability, HTTP/HTTPS port availability, HTTP response, expected page content and response time. A host can be reachable while its website is failing, so host and service checks provide different information.

## 11. Built-in Web Interface
The interface presents host/service status, problems, alerts, event history, downtime, comments and monitoring details. Available features depend on version/configuration. Restrict access.

## 12. Managing Hosts, Services, Downtimes, Comments, Information
**Hosts:** monitored devices. **Services:** functions/resources checked on hosts. **Downtime:** planned maintenance window during which notifications may be suppressed. **Comments:** operational notes. **Information:** check output, status, timing and history. Acknowledging an alert records awareness; it does not fix the fault.

## 13. Deploying a Simple Web Application on Server
Deploy the application, confirm the web server/application is running, define the machine as a Nagios host, add an HTTP/HTTPS service check, set thresholds/intervals, configure contacts and review the interface. Nagios monitors the application; it is not the deployment platform.

**Exam focus:** Nagios Core schedules and interprets checks; plugins perform checks; states describe results; the web interface presents monitoring information.