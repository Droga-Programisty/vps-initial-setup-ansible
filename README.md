# VPS Initial Setup with Ansible

This repository contains an idempotent Ansible playbook to perform the initial security hardening of a fresh VPS. You can run it on a new server or re-run it on an already configured server without issues.

## Playbook Structure

This playbook uses a two-play strategy to ensure it is safely re-runnable:

1.  **Bootstrap as `root`**: The first play connects as the `root` user. Its only job is to ensure the new administrative user exists and has passwordless `sudo` rights. This play is automatically skipped if `root` user login has already been disabled, preventing errors on subsequent runs.
2.  **Harden as Admin User**: The second play connects as the new administrative user. It uses `sudo` to perform all system configuration and hardening tasks, such as configuring the firewall and SSH.

This design means you can run the same command on a server at any stage of its lifecycle.

## What it Does

-   **Creates a New Admin User** (on first run) with passwordless `sudo`.
-   **Hardens SSH Access** by disabling root login and password authentication.
-   **Configures a Basic Firewall** (UFW) to deny incoming traffic by default, allowing only SSH.

## How to Use

### 1. Prerequisites

- Ansible installed on your local machine.
- A public SSH key (usually located at `~/.ssh/id_rsa.pub`).
- Initial access to your new VPS as the `root` user with your SSH key.

### 2. Clone the Repository

```bash
git clone https://github.com/your-username/vps-initial-setup-ansible.git
cd vps-initial-setup-ansible
```

### 3. Install Ansible Collections

This project's collection dependencies are defined in `collections/requirements.yml`. Install them with the following command:

```bash
ansible-galaxy collection install -r collections/requirements.yml
```

### 4. Configure Your Settings

You'll need to create your configuration files from the provided examples and then edit them:

**A. `inventory/hosts.yml`**:
   - Copy `inventory/hosts.example.yml` to `inventory/hosts.yml`.
   - Edit `inventory/hosts.yml`:
     - Set `ansible_host` to your server's IP address.
     - Set `ansible_user` to the **same username** you defined for `new_admin_user` in `group_vars/all.yml`. This will be the user Ansible connects with for long-term management.

   ```yaml
   # inventory/hosts.yml (after copying from hosts.example.yml and editing)
   all:
     hosts:
       vps:
         ansible_host: YOUR_SERVER_IP
         ansible_user: your_new_username
   ```

**B. `inventory/group_vars/all.yml`**:
   - Copy `inventory/group_vars/all.example.yml` to `inventory/group_vars/all.yml`.
   - Edit `inventory/group_vars/all.yml`:
     - Set `new_admin_user` to the username you want to create.
     - Verify `local_ssh_key_path` points to your public SSH key on your local machine.

   ```yaml
   # inventory/group_vars/all.yml (after copying from all.example.yml and editing)
   new_admin_user: your_new_username
   local_ssh_key_path: "{{ lookup('env', 'HOME') }}/.ssh/id_rsa.pub"
   ```

### 5. Run the Playbook

Thanks to the playbook's design, the command is the same for the first run and all subsequent runs.

First, do a dry run to see the planned changes:
```bash
ansible-playbook playbooks/main.yml --check --diff
```

If everything looks correct, run the playbook to execute the setup:
```bash
ansible-playbook playbooks/main.yml
```

## After Running the Playbook

-   **Log in with your new user:**
    ```bash
    ssh your_new_username@YOUR_SERVER_IP
    ```
-   You can use `sudo` for any commands that require root privileges.
