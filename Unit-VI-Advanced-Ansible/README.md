# Unit VI – Advanced Ansible

## 1. Ansible Roles and Command-Line Usage
A role is a reusable structure organising tasks, variables, handlers, templates, files and metadata. Typical directories include `tasks/`, `handlers/`, `defaults/`, `vars/`, `templates/`, `files/` and `meta/`. Roles make automation modular.
Common CLI commands: `ansible --version`; `ansible-inventory --list -i inventory.ini`; `ansible all -i inventory.ini -m ping`; `ansible-playbook -i inventory.ini site.yml`; `ansible-playbook --syntax-check site.yml`; `ansible-playbook --check site.yml`. Check mode is only a preview aid where supported.

## 2. Playbooks: Structure, Writing and Running with ansible-playbook
A playbook is a YAML file containing one or more plays. A play maps hosts to ordered tasks and may define variables, privilege escalation, handlers and roles.
```yaml
- name: Configure a web server
  hosts: web
  become: true
  tasks:
    - name: Install Nginx
      ansible.builtin.package:
        name: nginx
        state: present
    - name: Ensure Nginx is running
      ansible.builtin.service:
        name: nginx
        state: started
        enabled: true
```
Run with `ansible-playbook -i inventory.ini web.yml`. YAML indentation and valid syntax are important.

## 3. Real-World Playbook Examples
Create a user with `ansible.builtin.user` and `state: present`; deploy a configuration file with `ansible.builtin.copy`, setting destination, owner, group and mode. Real deployments also require correct paths, validation, secret handling and rollback planning.

## 4. Handlers
A handler is a special task run only when notified by a task that reports a change. Common use: restart/reload a service only after its configuration file changes. Duplicate notifications are normally consolidated.
```yaml
tasks:
  - name: Deploy config
    ansible.builtin.copy:
      src: files/nginx.conf
      dest: /etc/nginx/nginx.conf
    notify: Restart Nginx
handlers:
  - name: Restart Nginx
    ansible.builtin.service:
      name: nginx
      state: restarted
```

## 5. Environment Variables
Environment variables are key-value settings passed to processes. Ansible can set them for a task using the `environment` keyword or read control-node variables using the env lookup. Avoid printing credentials; use Ansible Vault or an approved secret manager for sensitive values.

## 6. Variables
Variables store reusable values in playbooks, inventory, roles and templates. Example: `package_name: nginx`, then reference it as `{{ package_name }}`. Ansible has variable precedence rules when values conflict. Use meaningful names and avoid unnecessary overrides.

## 7. Facts
Facts are information gathered from managed nodes, such as OS, distribution, IP addresses, memory and CPU details. They support platform-aware automation. Fact gathering can be disabled when not needed.

## 8. Prompts
`vars_prompt` asks the operator for input when a playbook runs. It is useful for interactive choices. Password prompts should be private, and secrets must not be printed. Prompts are unsuitable for unattended automation unless values are supplied another way.

## 9. Tags
Tags label plays, roles or tasks so selected portions can run. Example: add `tags: configure` to a task and run `ansible-playbook site.yml --tags configure`. Skipping tasks can leave systems incomplete; understand dependencies.

## 10. Blocks
Blocks group tasks and can use `rescue` and `always`. `block` contains main tasks; `rescue` runs when a task in the block fails; `always` runs regardless of success/failure subject to Ansible error-handling rules. Useful for recovery and cleanup logic.

## 11. Ansible with AWS for Application Deployment
Typical flow: provision an EC2 instance/network; configure secure SSH access; add instance to static or dynamic inventory; install packages/runtime; deploy application/configuration; start service; verify health and logs. Use least-privilege IAM, restrict inbound access, protect SSH keys/secrets and never commit credentials.

**Exam focus:** Roles organise reusable automation; playbooks define tasks; handlers respond to changes; variables/facts add flexibility; prompts, tags and blocks control execution.