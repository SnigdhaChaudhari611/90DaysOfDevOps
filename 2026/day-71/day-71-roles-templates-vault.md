# Day 71 – Ansible Roles, Galaxy, Templates and Vault

## What this day is about

Until now, we mostly used Ansible playbooks to tell servers what to do.

Day 71 introduces four ways to make Ansible automation easier to organise and reuse:

1. **Jinja2 templates** – create configuration files using variables and server information.
2. **Ansible roles** – organise tasks, handlers, variables and templates into reusable folders.
3. **Ansible Galaxy** – download roles created by other Ansible users.
4. **Ansible Vault** – encrypt passwords and other sensitive information.

Keep this simple idea in mind:

- A **playbook** says what should happen and on which hosts.
- A **role** organises the reusable work.
- A **template** creates a file with dynamic values.
- **Galaxy** provides roles that someone else has already built.
- **Vault** protects secrets.

---

# Task 1 – Jinja2 Templates

## 1.1 What is a template?

A normal configuration file contains fixed values. A Jinja2 template contains placeholders that Ansible fills in when it runs.

For example, instead of manually writing a different server name in every configuration file, we can write:

```jinja2
server_name {{ ansible_hostname }};
```

Ansible replaces `{{ ansible_hostname }}` with the actual hostname of the managed server.

### Important Jinja2 syntax

| Syntax | Meaning |
|---|---|
| `{{ variable }}` | Insert the value of a variable |
| `{{ ansible_hostname }}` | Insert the managed server's hostname (a gathered fact) |
| `{{ http_port \| default(80) }}` | Use `http_port`, or use `80` if it has not been defined |

A **fact** is information Ansible collects about a managed machine, such as its hostname, IP address, operating system and memory.

## 1.2 Create the template

File: `templates/nginx-vhost.conf.j2`

```jinja2
# Managed by Ansible - do not edit manually

server {
    listen {{ http_port | default(80) }};
    server_name {{ ansible_hostname }};

    root /var/www/{{ app_name }};
    index index.html;

    location / {
        try_files $uri $uri/ =404;
    }

    access_log /var/log/nginx/{{ app_name }}_access.log;
    error_log /var/log/nginx/{{ app_name }}_error.log;
}
```

What the important values mean:

- `http_port`: the port on which Nginx listens.
- `ansible_hostname`: the actual hostname of the managed server.
- `app_name`: the application name, used in the web-root and log paths.
- `.j2`: the usual file extension for a Jinja2 template.

## 1.3 Create the playbook

File: `template-demo.yml`

```yaml
---
- name: Demonstrate Jinja2 templates
  hosts: web
  become: yes

  vars:
    app_name: myapp
    http_port: 80

  tasks:
    - name: Install Nginx
      apt:
        name: nginx
        state: present
        update_cache: yes

    - name: Create application directory
      file:
        path: "/var/www/{{ app_name }}"
        state: directory
        mode: '0755'

    - name: Deploy Nginx virtual host configuration
      template:
        src: templates/nginx-vhost.conf.j2
        dest: /etc/nginx/conf.d/myapp.conf
        mode: '0644'
      notify: Restart Nginx

    - name: Deploy application index page
      copy:
        content: |
          <html>
          <body>
            <h1>Welcome to {{ app_name }}</h1>
            <p>Server: {{ ansible_hostname }}</p>
          </body>
          </html>
        dest: "/var/www/{{ app_name }}/index.html"
        mode: '0644'

  handlers:
    - name: Restart Nginx
      service:
        name: nginx
        state: restarted
```

**Why use `template` here?**

The `template` module reads the `.j2` file, replaces its variables with actual values and copies the finished configuration to the managed server.

**What does `notify` do?**

`notify: Restart Nginx` tells Ansible to run the matching handler if the template task reports a change. A handler is a task that normally runs only when another task notifies it.

**Why use `apt` instead of `yum`?**

The lab machines are Ubuntu. Ubuntu uses `apt`; `yum` is generally used on Red Hat-family systems.

## 1.4 Run and verify

```bash
ansible-playbook template-demo.yml --diff
```

`--diff` displays the changes Ansible is making, including the rendered configuration.

Check the configuration on the web hosts:

```bash
ansible web -m shell -a "cat /etc/nginx/conf.d/myapp.conf"
```

You should see actual values in the file, not Jinja2 placeholders such as `{{ app_name }}`.

---

# Task 2 – Understand Ansible Roles

## 2.1 What is a role?

Imagine a playbook with 30 tasks for configuring a web server. Keeping all those tasks in one file can become difficult to manage.

A role organises related automation into separate folders and files.

For example, a `webserver` role can contain:

- tasks to install and configure Nginx;
- handlers to restart Nginx;
- templates for Nginx and the website;
- variables for the application name and port.

A playbook can then call the role instead of containing every task itself.

## 2.2 Generate a role structure

```bash
ansible-galaxy init roles/webserver
```

Inspect it:

```bash
tree roles/webserver
```

If `tree` is unavailable:

```bash
find roles/webserver -maxdepth 2 -type f
```

Ansible creates a standard role structure. The files used in this exercise are:

```text
roles/
└── webserver/
    ├── defaults/
    │   └── main.yml
    ├── handlers/
    │   └── main.yml
    ├── tasks/
    │   └── main.yml
    ├── templates/
    └── vars/
        └── main.yml
```

Other folders may also be generated, such as `files`, `meta`, `tests` and `README.md`.

## 2.3 `defaults` versus `vars`

| Location | Purpose |
|---|---|
| `defaults/main.yml` | Default values that are easy to override |
| `vars/main.yml` | Role variables with higher precedence; harder to override |

For example, if the role's default HTTP port is `80`, a playbook can override that default with `8080`.

Use `defaults` for values users may reasonably need to customise. Use `vars` for role-specific values that should have higher priority.

---

# Task 3 – Build a Custom `webserver` Role

## 3.1 Set default variables

File: `roles/webserver/defaults/main.yml`

```yaml
---
app_name: myapp
http_port: 80
web_root: "/var/www/{{ app_name }}"
```

These are the role's default values. The role uses them unless a higher-precedence value overrides them.

## 3.2 Add the role tasks

File: `roles/webserver/tasks/main.yml`

```yaml
---
- name: Install Nginx
  apt:
    name: nginx
    state: present
    update_cache: yes

- name: Create application directory
  file:
    path: "{{ web_root }}"
    state: directory
    mode: '0755'

- name: Deploy Nginx virtual host
  template:
    src: vhost.conf.j2
    dest: "/etc/nginx/conf.d/{{ app_name }}.conf"
    mode: '0644'
  notify: Restart Nginx

- name: Deploy application index page
  template:
    src: index.html.j2
    dest: "{{ web_root }}/index.html"
    mode: '0644'
```

The role's `tasks/main.yml` is its main task list. When a playbook calls this role, Ansible runs these tasks.

Notice that the template paths are just filenames. Ansible automatically looks inside the role's `templates/` directory.

## 3.3 Add a handler

File: `roles/webserver/handlers/main.yml`

```yaml
---
- name: Restart Nginx
  service:
    name: nginx
    state: restarted
```

The task named `Deploy Nginx virtual host` notifies this handler when its configuration changes.

## 3.4 Add the virtual-host template

File: `roles/webserver/templates/vhost.conf.j2`

```nginx
server {
    listen {{ http_port }};
    server_name {{ ansible_hostname }};

    root {{ web_root }};
    index index.html;

    location / {
        try_files $uri $uri/ =404;
    }
}
```

This creates an Nginx virtual-host configuration using the role's variables and the server's hostname.

## 3.5 Add the HTML template

File: `roles/webserver/templates/index.html.j2`

```html
<html>
<body>
    <h1>Welcome to {{ app_name }}</h1>
    <p>Server: {{ ansible_hostname }}</p>
    <p>Application port: {{ http_port }}</p>
</body>
</html>
```

Ansible fills in the values before copying the finished HTML page to the web server.

## 3.6 Add the Nginx main-configuration template

File: `roles/webserver/templates/nginx.conf.j2`

```nginx
user www-data;
worker_processes auto;
pid /run/nginx.pid;

events {
    worker_connections 768;
}

http {
    include /etc/nginx/mime.types;
    default_type application/octet-stream;

    sendfile on;

    include /etc/nginx/conf.d/*.conf;
}
```

This is a basic Ubuntu-compatible main Nginx configuration template.

**Important:** In this exercise, we created this template but did not deploy it over `/etc/nginx/nginx.conf`. Replacing the package's main Nginx configuration unnecessarily can break an existing setup. The role deploys its virtual-host configuration under `/etc/nginx/conf.d/`.

## 3.7 Call the role from a playbook

File: `site.yml`

```yaml
---
- name: Configure web servers using custom role
  hosts: web
  become: yes

  roles:
    - webserver
```

This playbook is short because the actual work is organised inside the role.

## 3.8 Run and verify

```bash
ansible-playbook site.yml
```

Check Nginx configuration:

```bash
ansible web -m shell -a "nginx -t"
```

Check the page from the web server:

```bash
ansible web -m shell -a "curl -s http://localhost"
```

If the page displays the welcome message, the role has deployed the website.

---

# Task 4 – Ansible Galaxy

## 4.1 What is Ansible Galaxy?

Ansible Galaxy is a public repository where Ansible users can find and share reusable roles and collections.

Instead of writing every automation task yourself, you can install a role that someone has already created.

For example, `geerlingguy.docker` is a community role used to automate Docker installation and configuration.

## 4.2 Search for roles

```bash
ansible-galaxy search nginx --platforms EL
ansible-galaxy search mysql
```

`EL` means Enterprise Linux. This platform filter is part of the exercise; our lab machines use Ubuntu, so an Enterprise Linux search filter does not mean the result is suitable for Ubuntu. Check a role's supported operating systems before using it.

## 4.3 Install the Docker role

```bash
ansible-galaxy role install geerlingguy.docker
```

List installed roles:

```bash
ansible-galaxy role list
```

## 4.4 Use the Galaxy role

File: `docker-setup.yml`

```yaml
---
- name: Configure Docker on application servers
  hosts: app
  become: yes

  roles:
    - geerlingguy.docker
```

This tells Ansible to run the installed Docker role on the hosts in the `app` inventory group.

Run it when you are ready to configure those application hosts:

```bash
ansible-playbook docker-setup.yml
```

## 4.5 Create a requirements file

File: `requirements.yml`

```yaml
---
roles:
  - name: geerlingguy.docker
    version: 7.4.1

  - name: geerlingguy.ntp
```

Install the roles listed in the file:

```bash
ansible-galaxy role install -r requirements.yml
```

Verify:

```bash
ansible-galaxy role list
```

### Why is `requirements.yml` useful?

It records the external roles and versions a project depends on.

This helps because:

- another engineer can install the same dependencies;
- a new control machine can be prepared consistently;
- a CI/CD pipeline can install the required roles;
- specifying a version helps avoid unexpected changes from a newer release.

---

# Task 5 – Ansible Vault

## 5.1 Why do we need Vault?

Playbooks often need sensitive information, such as database passwords, API keys or tokens.

If we save those values as normal text in a Git repository, anyone with access to the repository may be able to read them.

Ansible Vault encrypts files or variables so their contents are not readable without the Vault password.

**Remember:** Vault protects the secret while it is stored encrypted. When a playbook runs, Ansible decrypts it in order to use the value. Protect the Vault password too.

## 5.2 Create an encrypted variables file

Create the directory:

```bash
mkdir -p group_vars/db
```

Create the Vault file:

```bash
ansible-vault create group_vars/db/vault.yml
```

Ansible asks you to choose and confirm a Vault password. Inside the editor, add dummy practice values:

```yaml
---
vault_db_password: "PracticeDB@123"
vault_api_key: "dummy-practice-key"
```

Save and exit.

These are practice values only. Do not use real production passwords or API keys in a learning exercise.

## 5.3 Check that the file is encrypted

```bash
cat group_vars/db/vault.yml
```

You should see an encrypted header similar to:

```text
$ANSIBLE_VAULT;1.1;AES256
```

You will not see the original variable values in the encrypted file.

## 5.4 Important Vault commands

```bash
# Create a new encrypted file
ansible-vault create group_vars/db/vault.yml

# Edit an encrypted file
ansible-vault edit group_vars/db/vault.yml

# View decrypted contents in the terminal
ansible-vault view group_vars/db/vault.yml

# Encrypt an existing plain-text file
ansible-vault encrypt path/to/plain-file.yml

# Change the Vault password
ansible-vault rekey group_vars/db/vault.yml
```

The file created in this exercise is already encrypted. Do not run `encrypt` on it again.

Be careful with `ansible-vault view`: it displays decrypted secrets on screen. Do not include that output in screenshots or public documentation.

## 5.5 Create a database playbook

File: `db-setup.yml`

```yaml
---
- name: Configure database servers
  hosts: db
  become: yes

  vars_files:
    - group_vars/db/vault.yml

  tasks:
    - name: Confirm database password is loaded
      debug:
        msg: "Database password is configured: {{ vault_db_password is defined }}"
```

The `vars_files` section loads the encrypted variables file.

The debug task checks whether the password variable exists. It does **not** print the password itself.

## 5.6 Run the playbook

```bash
ansible-playbook db-setup.yml --ask-vault-pass
```

Enter the Vault password when prompted.

`--ask-vault-pass` tells Ansible to ask for the password needed to decrypt the Vault file.

## 5.7 Protect a Vault password file

A password file can be used when automation needs to run without an interactive password prompt. It must be protected carefully.

If the exercise requires a `.vault_pass` file:

```bash
echo ".vault_pass" >> .gitignore
chmod 600 .vault_pass
```

The `.gitignore` entry prevents Git from tracking that file. The `600` permission means only the file owner can read and write it.

Never commit `.vault_pass` or a real Vault password to GitHub. For CI/CD, use the platform's protected secret storage rather than putting a password directly in a repository.

---

# Task 6 – Combine Roles, Templates and Vault

The final task combines the work from this day:

| Server group | What Ansible applies |
|---|---|
| `web` | Our custom `webserver` role |
| `app` | The Galaxy `geerlingguy.docker` role |
| `db` | A configuration template populated with Vault variables |

## 6.1 Create the database template

File: `templates/db-config.j2`

```jinja2
database:
  host: localhost
  port: 3306
  username: appuser
  password: "{{ vault_db_password }}"
```

The password placeholder is replaced with the decrypted Vault variable when Ansible renders the template.

## 6.2 Create the combined playbook

File: `combined-deployment.yml`

```yaml
---
- name: Configure web servers
  hosts: web
  become: yes
  roles:
    - webserver

- name: Configure application servers
  hosts: app
  become: yes
  roles:
    - geerlingguy.docker

- name: Configure database servers
  hosts: db
  become: yes
  vars_files:
    - group_vars/db/vault.yml

  tasks:
    - name: Deploy database configuration
      template:
        src: templates/db-config.j2
        dest: /etc/myapp-db.yml
        owner: root
        group: root
        mode: '0600'
```

## 6.3 Run the combined playbook

```bash
ansible-playbook combined-deployment.yml --ask-vault-pass
```

Ansible will:

1. Apply the custom webserver role to the `web` group.
2. Apply the Docker Galaxy role to the `app` group.
3. Load the encrypted variables for the `db` group.
4. Render the database configuration template.
5. Save the resulting file on the database server with restrictive permissions.

The Docker role may make system-level changes to the application hosts. Run it only on the intended lab machines.

## 6.4 Verify database file permissions

The verification command also needs the Vault password because Ansible loads the encrypted group variables while processing inventory variables.

```bash
ansible db -m shell -a "ls -l /etc/myapp-db.yml" --become --ask-vault-pass
```

Expected permission format:

```text
-rw------- 1 root root ... /etc/myapp-db.yml
```

### What does `0600` mean?

| Permission | Meaning |
|---|---|
| Owner read | Allowed |
| Owner write | Allowed |
| Group access | Not allowed |
| Other users' access | Not allowed |

This protects the rendered database configuration because it contains a password.

**Do not run `cat /etc/myapp-db.yml` when capturing screenshots or sharing output.** It contains the decrypted password.

### Why did the verification command need `--ask-vault-pass`?

The playbook command was run with `--ask-vault-pass`, so Ansible had the password needed to decrypt the Vault file.

The later ad-hoc verification command was a separate Ansible invocation. It did not automatically remember the password from the earlier command.

Therefore, it also needed:

```bash
--ask-vault-pass
```

This is normal behaviour.

---

# Important Differences to Remember

## Playbook vs Role vs Template vs Galaxy vs Vault

| Term | Simple meaning | Example from this day |
|---|---|---|
| Playbook | Tells Ansible what to do and on which hosts | `site.yml` |
| Role | Organises reusable automation | `roles/webserver/` |
| Template | Creates a file using variables and facts | `vhost.conf.j2` |
| Galaxy | Provides reusable roles created by others | `geerlingguy.docker` |
| Vault | Encrypts sensitive data | `group_vars/db/vault.yml` |
| Handler | Runs when notified by a task | Restart Nginx |

## When should you use each one?

- Use a **playbook** to define the servers and automation you want to run.
- Use a **role** when related tasks should be reusable and organised.
- Use a **template** when configuration files need different values on different servers or environments.
- Use **Galaxy** when an existing community role can safely meet your requirement.
- Use **Vault** whenever Ansible needs to store or load sensitive values.

---

# Day 71 – Project File Structure

Your project should contain the relevant files from the exercise, similar to this:

```text
ansible-practice/
├── ansible.cfg
├── inventory.ini
├── template-demo.yml
├── site.yml
├── docker-setup.yml
├── requirements.yml
├── db-setup.yml
├── combined-deployment.yml
├── templates/
│   ├── nginx-vhost.conf.j2
│   └── db-config.j2
├── group_vars/
│   └── db/
│       └── vault.yml
└── roles/
    └── webserver/
        ├── defaults/
        │   └── main.yml
        ├── handlers/
        │   └── main.yml
        ├── tasks/
        │   └── main.yml
        └── templates/
            ├── vhost.conf.j2
            ├── index.html.j2
            └── nginx.conf.j2
```

Your directory may contain additional files and folders from earlier days. That is fine.

---

# Day 71 – Git Submission

The exercise asks for the work to be submitted under:

```text
2026/day-71/
```

From your learning repository, organise the Day 71 documentation and relevant project files in that directory.

Before committing, check what Git will include:

```bash
git status
```

Make sure the following are **not** committed:

- `.vault_pass`
- real passwords or API keys
- unencrypted files containing secrets
- unnecessary generated files such as `.terraform` directories, if present

Then commit and push:

```bash
git add 2026/day-71/
git commit -m "Complete Day 71 Ansible roles templates and vault"
git push
```

If your project files are currently in `~/ansible-practice`, copy only the required Day 71 files into the correct repository directory before running these Git commands.

---

# Quick Revision – Test Your Understanding

Try answering these without looking at the explanations above.

1. **What is a Jinja2 template?**  
   A file with placeholders that Ansible replaces with variables or facts.

2. **What is `ansible_hostname`?**  
   A fact containing the managed server's hostname.

3. **What is the purpose of `defaults/main.yml`?**  
   It stores default role variables that can be overridden.

4. **What is the purpose of `tasks/main.yml`?**  
   It contains the main tasks executed by the role.

5. **What is a handler?**  
   A task that runs when another task notifies it, commonly to restart a service after a configuration change.

6. **What is Ansible Galaxy?**  
   A place to find and install reusable Ansible roles and collections.

7. **Why use `requirements.yml`?**  
   To record role dependencies and versions so they can be installed consistently.

8. **What is Ansible Vault?**  
   A feature that encrypts sensitive files or variables.

9. **Why use `--ask-vault-pass`?**  
   To provide Ansible with the password needed to decrypt Vault-encrypted data.

10. **Why use permission `0600` for the database configuration?**  
    Because the file contains a password and should only be readable and writable by its owner.

---

## Day 71 – Completion Checklist

- [ ] Created and rendered a Jinja2 Nginx template.
- [ ] Generated the custom `webserver` role structure.
- [ ] Added role defaults, tasks, handlers and templates.
- [ ] Called the custom role from `site.yml`.
- [ ] Searched for and installed Galaxy roles.
- [ ] Created and installed roles using `requirements.yml`.
- [ ] Created an encrypted Vault variables file.
- [ ] Loaded Vault variables in a playbook.
- [ ] Combined the web, app and database configurations.
- [ ] Verified the database configuration file permissions.
- [ ] Prepared the Day 71 documentation and Git submission.

**Main takeaway:** Day 71 teaches you how to stop putting everything into one large playbook. You can organise reusable work into roles, generate dynamic files with templates, reuse community automation through Galaxy, and protect sensitive values with Vault.
