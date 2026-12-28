# Ansible Infrastructure Automation with GitHub Actions

[![Lab checks](https://github.com/nkydigitech/ansible_practical/actions/workflows/ansible-cicd.yml/badge.svg?branch=main)](https://github.com/nkydigitech/ansible_practical/actions/workflows/ansible-cicd.yml)

I wanted to answer two questions. Can I open the page after the playbook finishes? And if I run the same playbook again, what changes?

The first version copied a page into `/var/www/myapp`. On a fresh Ubuntu installation, Nginx normally serves files from `/var/www/html`. So the copy task could succeed and I could still be looking at the wrong page.

I moved the page under the web root and added a check for the actual words **Hello from Ansible!** at `/myapp/`. Just getting a response from Nginx would also pass if it served its welcome page.

## What runs

[One playbook](ansible-project/playbook.yml) runs three roles on the same Ubuntu host.

| Role | What it does |
| --- | --- |
| [webserver](ansible-project/roles/webserver/tasks/main.yml) | Installs Nginx, starts it and enables it at boot. |
| [mysql](ansible-project/roles/mysql/tasks/main.yml) | Reads an encrypted variables file, checks for a database name and ensures MySQL is installed and running. |
| [app](ansible-project/roles/app/tasks/main.yml) | Creates the directory and copies a small static page into it. |

The page has no database connection. The Vault exercise reads a variable without displaying it. It does not create a database or a user.

## What the pipeline checks

The [workflow](.github/workflows/ansible-cicd.yml) runs on pushes to main, pull requests to main and manual runs. It uses a temporary GitHub-hosted Ubuntu runner. There is no production target.

1. Lint the task files and check the playbook syntax and inventory.
2. Create a temporary encrypted test file with a fresh password. The original encrypted file stays untouched.
3. Run the playbook twice. The second run must report `changed=0`, with no failed or unreachable hosts.
4. Run check mode with a diff on the configured host, check both services and compare the HTTP response with the expected text.

The runner is discarded afterwards. [Open the runs](https://github.com/nkydigitech/ansible_practical/actions/workflows/ansible-cicd.yml) to see the results. Packages may already be installed on the runner.

## Try it yourself

Use a disposable Ubuntu 24.04 VM with sudo, Git, Python 3.12 and python3-venv. The [inventory](ansible-project/inventory.ini) points to **localhost**. Running the full playbook installs software and starts services on the machine where you run it. Keep the VM isolated and discard it when finished.

### Check the code

```bash
git clone https://github.com/nkydigitech/ansible_practical.git
cd ansible_practical
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
cd ansible-project
yamllint playbook.yml roles/*/tasks/main.yml
ansible-lint --offline playbook.yml roles/*/tasks/main.yml
ansible-playbook -i inventory.ini playbook.yml --syntax-check
```

### Prepare your own Vault file

Choose your own Vault password when prompted. Keep the file outside the repository. Enter a single line such as `db_name: practice` in the editor, then save and close it.

```bash
ansible-vault create "$HOME/ansible-lab.yml"
```

### Apply and verify

```bash
ansible-playbook -i inventory.ini playbook.yml --ask-become-pass --ask-vault-pass \
  -e "mysql_vault_file=$HOME/ansible-lab.yml"
curl -fsS http://127.0.0.1/myapp/
systemctl is-active nginx mysql
```

Run the same playbook command again. Look for `changed=0` in the recap. If the page is missing, check the URL and the active Nginx document root. If Vault fails, check the file path and use the password you chose for that file.

[15-module guide](https://nkydigitech.github.io/ansible-guide/) · [Practice labs](https://nkydigitech.github.io/ansible-lab/) · [Nkechi Ahanonye](https://www.linkedin.com/in/nkechiahanonye/)
