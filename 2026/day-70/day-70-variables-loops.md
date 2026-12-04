# Day 70 – Ansible Variables, Facts, Conditionals and Loops

## What I learned

Ansible playbooks become more useful when they can adapt to different servers.

- **Variables** store values such as an application name or port.
- **group_vars** stores values shared by a group of servers.
- **host_vars** stores values for one particular server.
- **Facts** provide information about a server, such as its OS, IP address and RAM.
- **Conditionals** (`when`) run a task only when a condition is true.
- **Loops** repeat a task for multiple users, directories or packages.
- **register** saves the output of a command so another task can use it.

> I practised basic playbook variables, command-line overrides, conditionals and loops earlier. This document focuses on the remaining work: group_vars/host_vars, facts and the server health report.

---

## Task 2 – group_vars and host_vars

### 1. Directory structure

The variable files are kept outside the playbook:

```text
ansible-practice/
├── inventory.ini
├── ansible.cfg
├── group_vars/
│   ├── all.yml
│   ├── web.yml
│   └── db.yml
├── host_vars/
│   └── web-server.yml
└── playbooks/
    └── site.yml
```

### 2. Variables for every server

File: `group_vars/all.yml`

```yaml
---
ntp_server: pool.ntp.org
app_env: development

common_packages:
  - vim
  - htop
  - tree
```

Because this file is inside `group_vars/all`, these values are available to all inventory hosts.

### 3. Variables for web servers

File: `group_vars/web.yml`

```yaml
---
http_port: 80
max_connections: 1000

web_packages:
  - nginx
```

These values apply to hosts that belong to the `web` inventory group.

### 4. Variables for database servers

File: `group_vars/db.yml`

```yaml
---
db_port: 3306

db_packages:
  - mysql-server
```

These values apply to hosts in the `db` group.

### 5. Variables for one specific host

File: `host_vars/web-server.yml`

```yaml
---
max_connections: 2000
custom_message: "This is the primary web server"
```

These values apply only to the inventory host named `web-server`.

### 6. Playbook to check the variables

File: `playbooks/site.yml`

```yaml
---
- name: Apply common config
  hosts: all
  become: true

  tasks:
    - name: Install common packages
      apt:
        name: "{{ common_packages }}"
        state: present
        update_cache: true

    - name: Show environment
      debug:
        msg: "Environment: {{ app_env }}"

- name: Configure web servers
  hosts: web
  become: true

  tasks:
    - name: Show web config
      debug:
        msg: "HTTP port: {{ http_port }}, Max connections: {{ max_connections }}"

    - name: Show host-specific message
      debug:
        msg: "{{ custom_message }}"
```

Run it from the `ansible-practice` directory:

```bash
ansible-playbook playbooks/site.yml
```

**Note:** The package task uses `apt` because the lab machines run Ubuntu. The original exercise used `yum`, which is for Red Hat-based systems.

### 7. Variable precedence

When two variable files define the same variable, Ansible uses the variable with higher precedence.

For this exercise:

1. `group_vars/all.yml` – shared by all hosts.
2. `group_vars/web.yml` – applies to web hosts.
3. `host_vars/web-server.yml` – applies only to `web-server`.
4. Extra variables passed with `-e` have very high precedence and override normal playbook variables.

Example:

- `group_vars/web.yml` sets `max_connections: 1000`.
- `host_vars/web-server.yml` sets `max_connections: 2000`.
- Therefore, `web-server` uses **2000**.

Useful verification commands:

```bash
ansible web-server -m debug -a "var=max_connections"
ansible db -m debug -a "var=db_port"
ansible all -m debug -a "var=app_env"
```

Expected value for `web-server`:

```text
max_connections: 2000
```

---

## Task 3 – Ansible Facts

Facts are details that Ansible automatically collects from managed servers.

### Commands used to inspect facts

```bash
ansible web-server -m setup
ansible web-server -m setup -a "filter=ansible_os_family"
ansible web-server -m setup -a "filter=ansible_distribution*"
ansible web-server -m setup -a "filter=ansible_memtotal_mb"
ansible web-server -m setup -a "filter=ansible_default_ipv4"
```

### Facts playbook

File: `facts-demo.yml`

```yaml
---
- name: Facts demo
  hosts: all

  tasks:
    - name: Show OS information
      debug:
        msg: >
          Hostname: {{ ansible_hostname }},
          OS: {{ ansible_distribution }} {{ ansible_distribution_version }},
          RAM: {{ ansible_memtotal_mb }}MB,
          IP: {{ ansible_default_ipv4.address }}

    - name: Show network interfaces
      debug:
        var: ansible_interfaces
```

Run it:

```bash
ansible-playbook facts-demo.yml
```

### Five useful facts

| Fact | What it tells us | Why it is useful |
|---|---|---|
| `ansible_hostname` | Server hostname | Identify which server a task is running on |
| `ansible_distribution` | Operating system distribution | Choose the correct package manager |
| `ansible_distribution_version` | OS version | Apply version-specific configuration |
| `ansible_memtotal_mb` | Total RAM in MB | Make decisions based on server memory |
| `ansible_default_ipv4.address` | Default IPv4 address | Use the server IP in configuration or reports |

---

## Tasks 1, 4 and 5 – Quick revision

These topics were practised earlier.

### Variables

Variables let us reuse values instead of writing them repeatedly.

```yaml
vars:
  app_name: terraweek-app
  app_port: 8080
```

Extra variables can override normal values:

```bash
ansible-playbook variables-demo.yml -e "app_name=my-custom-app app_port=9090"
```

### Conditionals

The `when` keyword runs a task only when its condition is true.

```yaml
- name: Install Nginx only on web servers
  apt:
    name: nginx
    state: present
  when: "'web' in group_names"
```

### Loops

A loop repeats the same task for each item in a list.

```yaml
- name: Install multiple packages
  apt:
    name: "{{ item }}"
    state: present
  loop:
    - git
    - curl
    - unzip
    - jq
```

`loop` is the modern recommended syntax. Older playbooks may use `with_items`.

---

## Task 6 – Server Health Report

This task combines facts, commands, registered results, conditions and a report file.

### Playbook

File: `server-report.yml`

```yaml
---
- name: Server Health Report
  hosts: all
  become: true

  tasks:
    - name: Check disk space
      command: df -h /
      register: disk_result
      changed_when: false

    - name: Check memory
      command: free -m
      register: memory_result
      changed_when: false

    - name: Check running services
      shell: systemctl list-units --type=service --state=running | head -20
      register: services_result
      changed_when: false

    - name: Generate report
      debug:
        msg:
          - "========== {{ inventory_hostname }} =========="
          - "OS: {{ ansible_distribution }} {{ ansible_distribution_version }}"
          - "IP: {{ ansible_default_ipv4.address }}"
          - "RAM: {{ ansible_memtotal_mb }}MB"
          - "Disk: {{ disk_result.stdout_lines[1] }}"
          - "Memory: {{ memory_result.stdout_lines[1] }}"
          - "Running services (first 20): {{ services_result.stdout_lines | length }}"

    - name: Flag if disk is critically low
      debug:
        msg: "ALERT: Check disk space on {{ inventory_hostname }}"
      when: disk_result.stdout is search('9[0-9]%|100%')

    - name: Save report to a file
      copy:
        content: |
          Server: {{ inventory_hostname }}
          OS: {{ ansible_distribution }} {{ ansible_distribution_version }}
          IP: {{ ansible_default_ipv4.address }}
          RAM: {{ ansible_memtotal_mb }}MB
          Disk: {{ disk_result.stdout }}
          Memory: {{ memory_result.stdout }}
          Running services: {{ services_result.stdout_lines | length }}
          Checked at: {{ ansible_date_time.iso8601 }}
        dest: "/tmp/server-report-{{ inventory_hostname }}.txt"
        mode: '0644'
```

### What does register do?

`register` saves the result of a command in a variable.

For example:

```yaml
- name: Check disk space
  command: df -h /
  register: disk_result
```

Ansible stores information such as:

- `disk_result.stdout` – command output.
- `disk_result.stderr` – error output, if any.
- `disk_result.rc` – return code (`0` usually means success).
- `disk_result.stdout_lines` – command output split into lines.

The later tasks can use this saved information without running the disk command again.

### Run and verify

Run the playbook:

```bash
ansible-playbook server-report.yml
```

Check that report files exist on all managed hosts:

```bash
ansible all -m shell -a "ls -l /tmp/server-report-*.txt"
```

Read the reports:

```bash
ansible all -m shell -a "cat /tmp/server-report-*.txt"
```

Each host should have a report named:

```text
/tmp/server-report-<inventory-hostname>.txt
```

The report contains the host name, OS, IP, RAM, disk output, memory output, running-service count and check time.

---

## Key takeaways

1. `group_vars` stores variables shared by a group of hosts.
2. `host_vars` stores variables for one specific inventory host.
3. Ansible facts provide information about managed servers.
4. `when` controls whether a task runs.
5. `loop` repeats a task for multiple items.
6. `register` saves command results for later tasks.
7. A single playbook can collect information from several servers and create a separate report for each one.

## Completion checklist

- [ ] Created `group_vars/all.yml`, `web.yml` and `db.yml`.
- [ ] Created `host_vars/web-server.yml`.
- [ ] Ran `playbooks/site.yml` and checked variable values.
- [ ] Inspected Ansible facts and ran `facts-demo.yml`.
- [ ] Reviewed variables, conditionals and loops from earlier practice.
- [ ] Ran `server-report.yml`.
- [ ] Verified the report file on each managed server.
- [ ] Added actual terminal screenshots/output to the submission if required.

**Evidence note:** Add your own terminal screenshots and actual command output before submitting. Example values in this document explain what to look for; they are not claimed as captured lab results.
