# Day 69 – Ansible Playbooks and Modules

## Objective

Learn to create Ansible playbooks and automate server configuration using different Ansible modules.

Today's challenge covers:
- Creating and executing Ansible playbooks.
- Understanding plays, tasks and modules.
- Managing packages, services, files and directories.
- Using handlers to restart services only when required.
- Performing dry runs and checking configuration differences.
- Managing multiple server groups through a single playbook.

---

# Task 1: Your First Playbook

### Objective
Create a playbook to install Nginx, start the service and deploy a custom HTML page on web servers.

### File: `install-nginx.yml`

```yaml
---
- name: Install and start Nginx on web servers
  hosts: web
  become: true

  tasks:
    - name: Install Nginx
      apt:
        name: nginx
        state: present
        update_cache: true

    - name: Start and enable Nginx
      service:
        name: nginx
        state: started
        enabled: true

    - name: Create a custom index page
      copy:
        content: "<h1>Deployed by Ansible - TerraWeek Server</h1>"
        dest: /var/www/html/index.html
```

**Note:** Ubuntu uses `apt` instead of `yum`. The default Nginx document root on Ubuntu is `/var/www/html`.

### Execute the playbook

```bash
ansible-playbook install-nginx.yml
```

### Execute it again

```bash
ansible-playbook install-nginx.yml
```

### Verify Nginx

```bash
curl http://<WEB_SERVER_PUBLIC_IP>
```

Expected page content:

```html
<h1>Deployed by Ansible - TerraWeek Server</h1>
```

### Concepts learned

- `hosts`: Specifies the inventory group.
- `become: true`: Enables privilege escalation.
- `tasks`: Contains the operations to execute.
- `apt`: Installs packages on Ubuntu.
- `service`: Manages services.
- `copy`: Copies files or content to managed nodes.
- `state: present`: Ensures a package is installed.
- `state: started`: Ensures a service is running.
- `enabled: true`: Enables a service at boot.

### Idempotency

Idempotency means running the same playbook multiple times produces the same desired state without making unnecessary changes.

On the first run, tasks may show `changed`. On a subsequent run, they should show `ok` if nothing needs modification.

---

# Task 2: Understand the Playbook Structure

### Basic playbook structure

```yaml
---
- name: Play name
  hosts: web
  become: true

  tasks:
    - name: Task name
      module_name:
        key: value
```

### Explanation

| Component | Explanation |
|---|---|
| `---` | Marks the beginning of a YAML document |
| `name` | Gives a descriptive name to a play or task |
| `hosts` | Defines which inventory group to target |
| `become` | Enables privilege escalation |
| `tasks` | Contains a list of tasks |
| `module_name` | Defines the Ansible operation |
| `key: value` | Supplies module arguments |

### Answers to the challenge questions

**1. What is the difference between a play and a task?**

A play defines which hosts to target and what operations to perform. A task is one individual operation inside a play.

**2. Can you have multiple plays in one playbook?**

Yes. A single playbook can contain multiple plays targeting different inventory groups.

**3. What does `become: true` do at the play level vs the task level?**

- At play level, privilege escalation applies to all tasks in that play by default.
- At task level, privilege escalation applies only to that specific task.

**4. What happens if a task fails?**

By default, Ansible stops executing subsequent tasks on the affected host. Other hosts can continue executing their tasks.

---

# Task 3: Learn the Essential Modules

### Objective

Practise the seven essential Ansible modules using `essential-modules.yml`.

### 1. apt – Install and remove packages

```yaml
- name: Install essential packages
  apt:
    name:
      - git
      - curl
      - wget
      - tree
    state: present
    update_cache: true
```

**Explanation:**
- Installs multiple packages.
- `state: present` ensures packages are installed.
- `update_cache: true` refreshes the package repository information.

### 2. service – Manage services

```yaml
- name: Ensure Nginx is running
  service:
    name: nginx
    state: started
    enabled: true
```

**Explanation:**
- Starts Nginx if it is not running.
- Enables it to start automatically during boot.

### 3. copy – Copy files

Created a sample configuration file.

**File: `files/app.conf`**

```ini
APP_NAME=TerraWeek
APP_ENV=development
APP_PORT=8080
```

Copy task:

```yaml
- name: Copy application configuration
  copy:
    src: files/app.conf
    dest: /etc/app.conf
    owner: root
    group: root
    mode: '0644'
```

**Explanation:**
Copies a file from the control node to managed nodes and sets its ownership and permissions.

### 4. file – Manage files and directories

```yaml
- name: Create application directory
  file:
    path: /opt/myapp
    state: directory
    owner: ubuntu
    group: ubuntu
    mode: '0755'
```

**Explanation:**
Creates the application directory and configures its ownership and permissions.

### 5. command – Execute commands

```yaml
- name: Check disk space
  command: df -h
  register: disk_output
  changed_when: false

- name: Display disk space
  debug:
    var: disk_output.stdout_lines
```

**Explanation:**
- `command` executes a command directly without shell features.
- `register` stores the command output.
- `debug` displays the stored output.
- `changed_when: false` prevents a read-only check from being reported as a change.

### 6. shell – Execute shell commands

```yaml
- name: Count running processes
  shell: ps aux | wc -l
  register: process_count
  changed_when: false

- name: Display process count
  debug:
    msg: "Total processes: {{ process_count.stdout }}"
```

**Explanation:**
The `shell` module executes commands through a shell and supports pipes, redirects and other shell features.

### 7. lineinfile – Manage individual lines

```yaml
- name: Set timezone in environment
  lineinfile:
    path: /etc/environment
    line: 'TZ=Asia/Kolkata'
    create: true
```

**Explanation:**
Adds or updates a particular line in an existing file.

### Complete playbook: `essential-modules.yml`

```yaml
---
- name: Practice essential Ansible modules
  hosts: all_servers
  become: true

  tasks:
    - name: Install essential packages
      apt:
        name:
          - git
          - curl
          - wget
          - tree
        state: present
        update_cache: true

    - name: Install Nginx on web servers
      apt:
        name: nginx
        state: present
        update_cache: true
      when: "'web' in group_names"

    - name: Ensure Nginx is running on web servers
      service:
        name: nginx
        state: started
        enabled: true
      when: "'web' in group_names"

    - name: Copy application configuration
      copy:
        src: files/app.conf
        dest: /etc/app.conf
        owner: root
        group: root
        mode: '0644'

    - name: Create application directory
      file:
        path: /opt/myapp
        state: directory
        owner: ubuntu
        group: ubuntu
        mode: '0755'

    - name: Check disk space
      command: df -h
      register: disk_output
      changed_when: false

    - name: Display disk space
      debug:
        var: disk_output.stdout_lines

    - name: Count running processes
      shell: ps aux | wc -l
      register: process_count
      changed_when: false

    - name: Display process count
      debug:
        msg: "Total processes: {{ process_count.stdout }}"

    - name: Set timezone in environment
      lineinfile:
        path: /etc/environment
        line: 'TZ=Asia/Kolkata'
        create: true
```

### Execute the playbook

```bash
ansible-playbook essential-modules.yml
```

### Verify the configuration

```bash
ansible all_servers -b -m command -a "cat /etc/app.conf"
```

### Command vs Shell

| command | shell |
|---|---|
| Executes commands directly | Executes through a shell |
| Does not support pipes | Supports pipes |
| Does not support shell redirects | Supports redirects |
| Preferred for simple commands | Used when shell features are required |

**Best practice:** Prefer `command` unless you specifically need shell functionality.

---

# Task 4: Handlers – Restart Services Only When Needed

### Objective

Understand how handlers avoid unnecessary service restarts.

A handler is a special task that runs only when notified by another task that reports a change.

### Step 1: Create Nginx configuration

**File: `files/nginx.conf`**

```nginx
server {
    listen 8080;
    server_name _;

    location / {
        root /var/www/html;
        index index.html;
    }
}
```

### Step 2: Create the playbook

**File: `nginx-config.yml`**

```yaml
---
- name: Practice Ansible handlers
  hosts: web
  become: true

  tasks:
    - name: Deploy Nginx configuration
      copy:
        src: files/nginx.conf
        dest: /etc/nginx/conf.d/ansible-lab.conf
        owner: root
        group: root
        mode: '0644'
      notify: Restart Nginx

  handlers:
    - name: Restart Nginx
      service:
        name: nginx
        state: restarted
```

### Step 3: Check syntax

```bash
ansible-playbook --syntax-check nginx-config.yml
```

### Step 4: Execute the playbook

```bash
ansible-playbook nginx-config.yml
```

### Step 5: Execute it again

```bash
ansible-playbook nginx-config.yml
```

### Expected behaviour

**First execution:**
- Configuration file is created.
- Copy task reports `changed`.
- Handler is notified.
- Nginx restarts.

**Second execution:**
- Configuration is already present.
- Copy task reports `ok`.
- Handler does not run.

### Important concepts

- `notify` triggers a handler.
- Handlers execute at the end of the play by default.
- Multiple notifications for the same handler normally result in one execution per play.
- Handlers run only when notified by a task that reports a change.

---

# Task 5: Dry Run, Diff and Verbosity

### Objective

Learn how to preview changes, inspect file differences and debug playbook execution.

## 5.1 Dry run – Check mode

```bash
ansible-playbook install-nginx.yml --check
```

**Explanation:**

- Simulates playbook execution.
- Shows which tasks would change.
- Does not intentionally apply the changes.

Check mode is useful for reviewing playbooks before making actual modifications.

## 5.2 Diff mode

```bash
ansible-playbook nginx-config.yml --check --diff
```

**Explanation:**

- `--check` previews changes.
- `--diff` displays differences in supported files.
- Combining them helps review configuration changes before deployment.

## 5.3 Verbosity

```bash
ansible-playbook install-nginx.yml -v
```

```bash
ansible-playbook install-nginx.yml -vv
```

```bash
ansible-playbook install-nginx.yml -vvv
```

| Option | Purpose |
|---|---|
| `-v` | Basic additional output |
| `-vv` | More execution details |
| `-vvv` | Detailed debugging and connection information |

## 5.4 Limit execution to specific hosts

```bash
ansible-playbook install-nginx.yml --limit web-server
```

**Explanation:**

Runs the playbook only against the specified inventory host.

## 5.5 List affected hosts

```bash
ansible-playbook install-nginx.yml --list-hosts
```

**Explanation:**

Displays the hosts targeted by the playbook without executing tasks.

## 5.6 List playbook tasks

```bash
ansible-playbook install-nginx.yml --list-tasks
```

**Explanation:**

Displays the tasks in the playbook without executing them.

### Why is `--check --diff` important for production?

It allows engineers to preview proposed changes and inspect configuration differences before modifying production infrastructure.

This reduces the risk of unintended changes and makes deployments safer.

---

# Task 6: Multiple Plays in One Playbook

### Objective

Configure web, application and database servers using a single playbook containing multiple plays.

### File: `multi-play.yml`

```yaml
---
- name: Configure web servers
  hosts: web
  become: true

  tasks:
    - name: Install Nginx
      apt:
        name: nginx
        state: present
        update_cache: true

    - name: Start Nginx
      service:
        name: nginx
        state: started
        enabled: true

- name: Configure app servers
  hosts: app
  become: true

  tasks:
    - name: Install Node.js dependencies
      apt:
        name:
          - gcc
          - make
        state: present
        update_cache: true

    - name: Create app directory
      file:
        path: /opt/app
        state: directory
        mode: '0755'

- name: Configure database servers
  hosts: db
  become: true

  tasks:
    - name: Install MySQL client
      apt:
        name: mysql-client
        state: present
        update_cache: true

    - name: Create data directory
      file:
        path: /var/lib/appdata
        state: directory
        mode: '0700'
```

**Note:** The original challenge used `yum` and CentOS package names. This implementation uses Ubuntu-compatible `apt` packages.

### Check syntax

```bash
ansible-playbook --syntax-check multi-play.yml
```

### Execute the playbook

```bash
ansible-playbook multi-play.yml
```

### Verify the web server

```bash
ansible web -b -m command -a "nginx -v"
```

### Verify the application server

```bash
ansible app -b -m command -a "ls -ld /opt/app"
```

### Verify the database server

```bash
ansible db -b -m command -a "mysql --version"
```

### Verify Nginx installation across servers

```bash
ansible all_servers -b -m shell -a "dpkg -l nginx 2>/dev/null | grep '^ii' || echo 'Nginx not installed'"
```

**Important:** Nginx may already be installed on other servers because of earlier Task 3 exercises. The multi-playbook itself targets Nginx installation only at the web group.

### Concepts learned

- One playbook can contain multiple plays.
- Each play can target a different inventory group.
- Tasks execute only against the hosts selected by their play.
- This approach makes multi-tier infrastructure management easier.

---

# Additional Ansible Practice

The following exercises were completed as additional practice beyond the six original challenge tasks.

## 1. Ansible Variables

Variables allow us to store reusable values and reference them in playbooks.

### File: `variables.yml`

```yaml
---
- name: Practice Ansible variables
  hosts: all_servers
  become: true

  vars:
    app_name: TerraWeek
    app_environment: development
    app_port: 8080
    app_directory: /opt/myapp

  tasks:
    - name: Display application details
      debug:
        msg: "Application {{ app_name }} runs in {{ app_environment }} on port {{ app_port }}"

    - name: Create application directory
      file:
        path: "{{ app_directory }}"
        state: directory
        owner: ubuntu
        group: ubuntu
        mode: '0755'

    - name: Create application configuration
      copy:
        content: |
          APP_NAME={{ app_name }}
          APP_ENV={{ app_environment }}
          APP_PORT={{ app_port }}
        dest: "{{ app_directory }}/app.conf"
        owner: ubuntu
        group: ubuntu
        mode: '0644'

    - name: Display application directory
      debug:
        msg: "Application directory: {{ app_directory }}"
```

Execute:

```bash
ansible-playbook variables.yml
```

Override variables from the command line:

```bash
ansible-playbook variables.yml -e "app_environment=production app_port=9090"
```

Verify:

```bash
ansible all_servers -b -m command -a "cat /opt/myapp/app.conf"
```

**Key concept:** Extra variables supplied through `-e` have higher precedence than play-level variables.

## 2. Ansible Templates (Jinja2)

Templates generate dynamic configuration files using variables.

### File: `templates/app.conf.j2`

```jinja2
APP_NAME={{ app_name }}
APP_ENV={{ app_environment }}
APP_PORT={{ app_port }}
SERVER_HOSTNAME={{ inventory_hostname }}
```

### File: `template.yml`

```yaml
---
- name: Practice Ansible templates
  hosts: all_servers
  become: true

  vars:
    app_name: TerraWeek
    app_environment: development
    app_port: 8080

  tasks:
    - name: Create application configuration from template
      template:
        src: templates/app.conf.j2
        dest: /opt/myapp/app.conf
        owner: ubuntu
        group: ubuntu
        mode: '0644'
```

Execute:

```bash
ansible-playbook template.yml
```

Verify:

```bash
ansible all_servers -b -m command -a "cat /opt/myapp/app.conf"
```

**Key concept:** The `template` module processes Jinja2 expressions and generates a configuration file on each managed node.

## 3. Ansible Loops

Loops repeat a task for multiple items.

### File: `loops.yml`

```yaml
---
- name: Practice Ansible loops
  hosts: all_servers
  become: true

  tasks:
    - name: Install multiple packages
      apt:
        name: "{{ item }}"
        state: present
        update_cache: true
      loop:
        - git
        - curl
        - wget
        - tree

    - name: Create multiple directories
      file:
        path: "/opt/{{ item }}"
        state: directory
        owner: ubuntu
        group: ubuntu
        mode: '0755'
      loop:
        - app1
        - app2
        - app3
```

Execute:

```bash
ansible-playbook loops.yml
```

Verify:

```bash
ansible all_servers -b -m command -a "ls -ld /opt/app1 /opt/app2 /opt/app3"
```

**Key concept:**
- `loop` contains the list of items.
- `item` represents the current item being processed.
- Ansible repeats the task for every item.

## 4. Ansible Conditionals

Conditionals control whether a task should execute.

### File: `conditionals.yml`

```yaml
---
- name: Practice Ansible conditionals
  hosts: all_servers
  become: true

  tasks:
    - name: Install Nginx only on web servers
      apt:
        name: nginx
        state: present
        update_cache: true
      when: "'web' in group_names"

    - name: Install MySQL only on database servers
      apt:
        name: mysql-server
        state: present
        update_cache: true
      when: "'db' in group_names"

    - name: Display server role
      debug:
        msg: "This server belongs to {{ group_names }}"
```

Execute:

```bash
ansible-playbook conditionals.yml
```

**Key concept:**
- `when` checks a condition before running a task.
- `group_names` identifies the inventory groups of the current host.
- Tasks that do not satisfy the condition are skipped.

## 5. Ansible Tags

Tags allow us to execute selected tasks from a playbook.

### File: `tags.yml`

```yaml
---
- name: Practice Ansible tags
  hosts: all_servers
  become: true

  tasks:
    - name: Install Git
      apt:
        name: git
        state: present
      tags:
        - packages

    - name: Create application directory
      file:
        path: /opt/tag-demo
        state: directory
        owner: ubuntu
        group: ubuntu
        mode: '0755'
      tags:
        - directories

    - name: Create application information file
      copy:
        content: "Created using Ansible tags"
        dest: /opt/tag-demo/info.txt
        owner: ubuntu
        group: ubuntu
        mode: '0644'
      tags:
        - configuration
```

List available tags:

```bash
ansible-playbook tags.yml --list-tags
```

Run only package installation:

```bash
ansible-playbook tags.yml --tags packages
```

Run only directory creation:

```bash
ansible-playbook tags.yml --tags directories
```

**Key concept:** Tags allow selective execution of tasks instead of running the entire playbook.

## 6. Ansible Vault

Ansible Vault encrypts sensitive information such as passwords, API keys and credentials.

Create an encrypted file:

```bash
ansible-vault create secrets.yml
```

Enter a Vault password and add:

```yaml
db_username: admin
db_password: MySecurePassword123
api_key: sample-api-key-123
```

View encrypted content:

```bash
cat secrets.yml
```

View decrypted content:

```bash
ansible-vault view secrets.yml
```

Edit encrypted content:

```bash
ansible-vault edit secrets.yml
```

Change the Vault password:

```bash
ansible-vault rekey secrets.yml
```

Other useful commands:

```bash
ansible-vault encrypt existing-file.yml
ansible-vault decrypt existing-file.yml
```

**Key concept:** Vault protects sensitive information stored in Ansible files. Never commit actual unencrypted credentials to GitHub.

---

# Hints and Best Practices

1. YAML indentation matters. Use two spaces and never tabs.
2. `state: present` ensures a package is installed.
3. `state: absent` removes a package.
4. `state: started` ensures a service is running.
5. `state: restarted` restarts a service.
6. Handlers normally run at the end of a play.
7. Multiple notifications for one handler normally result in one execution per play.
8. `register` saves task output into a variable.
9. `debug` displays task output and variable values.
10. `{{ inventory_hostname }}` returns the current inventory hostname.
11. Use `ansible-playbook --syntax-check` to validate playbook syntax.
12. Use `--check --diff` to preview changes before applying them.
13. Prefer `command` over `shell` unless shell functionality is necessary.
14. Use Ansible Vault to encrypt sensitive data.

---

# Day 69 – Final Outcome

Completed the original six-task Ansible Playbooks and Modules challenge and practised additional Ansible concepts.

### Skills Practised

- Ansible playbooks and YAML structure.
- Ansible modules: `apt`, `service`, `copy`, `file`, `command`, `shell`, `lineinfile` and `debug`.
- Idempotency.
- Variables and command-line overrides.
- Jinja2 templates.
- Loops and conditionals.
- Tags.
- Ansible Vault.
- Handlers and service restarts.
- Check mode, diff mode and verbosity.
- Multiple plays and server groups.
- Git-based project documentation and submission.

### Challenge Deliverables

- `install-nginx.yml`
- `essential-modules.yml`
- `nginx-config.yml`
- `multi-play.yml`
- `day-69-playbooks.md`

Additional practice files:
- `variables.yml`
- `template.yml`
- `loops.yml`
- `conditionals.yml`
- `tags.yml`
- `secrets.yml`

**Day 69 – Ansible Playbooks and Modules**

**Status: Completed.**

# Git Submission

```bash
git add 2026/day-69/
git commit -m "Complete Day 69 Ansible Playbooks and Modules"
git push origin main
```

---

Happy Learning!

#90DaysOfDevOps #DevOpsKaJosh #TrainWithShubham
