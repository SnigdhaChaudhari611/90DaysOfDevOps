# Day 68: Introduction to Ansible

## Overview

Ansible is an open-source automation and configuration management tool. It helps manage servers, install packages, configure services, and perform repetitive tasks across multiple machines.

Unlike many traditional configuration management tools, Ansible is **agentless**. It does not require an Ansible agent to be installed on managed nodes. It commonly connects to Linux machines over SSH and uses Python modules to perform tasks.

## 1. Configuration Management

Configuration management is the process of maintaining systems in a desired and consistent state.

For example, instead of manually connecting to several servers to install Git, create users, or configure services, we can automate those tasks and apply them across multiple servers.

### Benefits

- Reduces repetitive manual work.
- Keeps server configurations consistent.
- Makes infrastructure easier to manage at scale.
- Reduces human error.
- Makes tasks repeatable and easier to document.

### Configuration management tools

| Tool | Description |
|---|---|
| Ansible | Agentless automation tool that commonly uses SSH. |
| Chef | Uses a client-server model and recipes written in Ruby. |
| Puppet | Uses a declarative language and commonly follows an agent-based model. |
| Salt | Supports remote execution and configuration management, often using agents. |

## 2. Ansible Architecture

Ansible uses two main types of machines:

- **Control node:** The machine where Ansible is installed and commands or playbooks are executed.
- **Managed nodes:** The remote machines that Ansible manages.

Ansible reads an inventory to identify the managed nodes. It connects to them, usually through SSH, runs the required modules, and returns the results.

```text
                 Control Node
              (Ansible installed)
                      |
               Inventory file
                      |
                 SSH connection
          ____________|____________
         |            |            |
      Web server   App server   DB server
      (Managed)    (Managed)    (Managed)
```

### Why is Ansible agentless?

Ansible does not need a continuously running Ansible agent on each managed Linux server. It connects over SSH, transfers and runs the required module, and returns the result.

## 3. Lab Environment

For this lab, an Ubuntu EC2 instance was used as the Ansible control node. Three additional Ubuntu EC2 instances were planned as managed nodes.

| Machine | Purpose |
|---|---|
| Control node | Runs Ansible and manages the other instances |
| Web server | Managed node in the `web` group |
| App server | Managed node in the `app` group |
| DB server | Managed node in the `db` group |

The managed instances use an SSH key pair so that the control node can connect to them.

> **Security note:** Keep private keys private. Restrict their permissions and avoid committing them to GitHub. For ongoing AWS automation, use an appropriately scoped IAM role or identity rather than the AWS account root user.

## 4. Install Ansible on the Control Node

Update the package list and install Ansible:

```bash
sudo apt update
sudo apt install ansible -y
```

Verify the installation:

```bash
ansible --version
ssh -V
```

## 5. Create the Ansible Inventory

An inventory tells Ansible which machines to manage. Hosts can be grouped according to their roles.

Create a working directory:

```bash
mkdir -p ~/ansible-practice
cd ~/ansible-practice
```

Create the inventory file:

```bash
nano inventory.ini
```

Example inventory:

```ini
[web]
web-server ansible_host=WEB_SERVER_PUBLIC_IP

[app]
app-server ansible_host=APP_SERVER_PUBLIC_IP

[db]
db-server ansible_host=DB_SERVER_PUBLIC_IP

[all:vars]
ansible_user=ubuntu
ansible_ssh_private_key_file=/home/ubuntu/.ssh/ansible-lab-key.pem
```

Replace the three placeholder IP addresses with the public IP addresses of the managed EC2 instances.

Check that the SSH private key has restricted permissions:

```bash
chmod 400 ~/.ssh/ansible-lab-key.pem
```

Test SSH connectivity to each managed node:

```bash
ssh -i ~/.ssh/ansible-lab-key.pem ubuntu@WEB_SERVER_PUBLIC_IP
```

Repeat for the app and database instances. Exit the SSH session before continuing.

### Test Ansible connectivity

Run the Ansible ping module:

```bash
ansible all -i inventory.ini -m ping
```

A successful response contains:

```text
"ping": "pong"
```

The Ansible `ping` module checks whether Ansible can connect to the managed host and execute a module. It is not an ICMP network ping.

## 6. Run Ansible Ad-Hoc Commands

Ad-hoc commands allow us to run a one-time task without creating a playbook.

General syntax:

```bash
ansible <host-pattern> -i <inventory-file> -m <module> -a "<module-arguments>"
```

### Check system uptime

```bash
ansible all -i inventory.ini -m command -a "uptime"
```

### Check memory on web servers

```bash
ansible web -i inventory.ini -m command -a "free -h"
```

### Check disk usage on all servers

```bash
ansible all -i inventory.ini -m command -a "df -h"
```

### Install Git on web servers

```bash
ansible web -i inventory.ini -m apt -a "name=git state=present update_cache=yes" --become
```

The `--become` option runs the task with elevated privileges, similar to using `sudo`.

Verify the installation:

```bash
ansible web -i inventory.ini -m command -a "git --version"
```

### Copy a file to all managed nodes

Create a file on the control node:

```bash
echo "Hello from Ansible" > hello.txt
```

Copy it to the managed nodes:

```bash
ansible all -i inventory.ini -m copy -a "src=hello.txt dest=/tmp/hello.txt"
```

Verify the file on the managed nodes:

```bash
ansible all -i inventory.ini -m command -a "cat /tmp/hello.txt"
```

### `command` vs `shell`

- `command` runs a command directly and does not process shell features such as pipes, redirection, or shell variables.
- `shell` runs the command through a shell, so shell features such as pipes and redirection can be used.

Use `command` when shell features are not required. Use `shell` only when they are needed.

## 7. Ansible Groups and Host Patterns

Groups make it easier to target multiple machines based on their roles.

Add child groups to `inventory.ini`:

```ini
[application:children]
web
app

[all_servers:children]
application
db
```

The `application` group contains both web and app servers. The `all_servers` group contains the application group and database group.

### Examples of host patterns

Run the ping module against the application group:

```bash
ansible application -i inventory.ini -m ping
```

Target only database servers:

```bash
ansible db -i inventory.ini -m ping
```

Target all servers through the parent group:

```bash
ansible all_servers -i inventory.ini -m ping
```

Target both web and app groups:

```bash
ansible 'web:app' -i inventory.ini -m ping
```

Target all hosts except database servers:

```bash
ansible 'all:!db' -i inventory.ini -m ping
```

## 8. Configure `ansible.cfg`

Ansible can use a configuration file to set default options. This avoids repeatedly specifying the inventory file and SSH settings in every command.

Create `ansible.cfg` in the working directory:

```ini
[defaults]
inventory = inventory.ini
host_key_checking = False
remote_user = ubuntu
private_key_file = /home/ubuntu/.ssh/ansible-lab-key.pem
```

Now run commands without specifying the inventory every time:

```bash
ansible all -m ping
ansible web -m command -a "uptime"
```

> Disabling host key checking is convenient for a temporary lab, but production environments should use proper SSH host-key verification.

## 9. Important Ansible Commands

| Command | Purpose |
|---|---|
| `ansible --version` | Displays the installed Ansible version |
| `ansible-inventory --list` | Displays inventory in JSON format |
| `ansible all -m ping` | Checks Ansible connectivity to all inventory hosts |
| `ansible web -m ping` | Checks connectivity to the web group |
| `ansible all -m command -a "uptime"` | Runs uptime on all hosts |
| `ansible-config dump --only-changed` | Displays configuration settings that differ from defaults |

## 10. Key Learnings

- Ansible is an automation and configuration management tool.
- It is agentless and commonly uses SSH to manage Linux servers.
- The control node runs Ansible; managed nodes are the machines being managed.
- An inventory defines hosts and groups.
- Ad-hoc commands are useful for running one-time tasks.
- Modules such as `ping`, `command`, `apt`, and `copy` perform specific operations.
- Host patterns make it possible to target individual groups or combinations of hosts.
- `ansible.cfg` stores default configuration settings.

## Conclusion

This lab introduced Ansible and its basic architecture, inventory management, ad-hoc commands, host groups, and configuration. These fundamentals provide a starting point for automating server administration. The next step is to use Ansible playbooks to define and execute repeatable multi-task automation workflows.
