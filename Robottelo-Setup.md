# How to setup Robottelo

- [How to setup Robottelo](#how-to-setup-robottelo)
  - [Install system dependencies](#install-system-dependencies)
  - [Set up Python Virtual Environment](#set-up-python-virtual-environment)
    - [Create a virtual environment](#create-a-virtual-environment)
    - [Clone the repository](#clone-the-repository)
    - [Install dependencies](#install-dependencies)
    - [Configuration](#configuration)
      - [Additional configuration](#additional-configuration)
    - [Advanced setup - Git Worktrees for Multiple Satellite Versions](#advanced-setup---git-worktrees-for-multiple-satellite-versions)
    - [Run tests](#run-tests)
  - [UI testing setup](#ui-testing-setup)
    - [Advanced setup - airgun development](#advanced-setup---airgun-development)
  - [Developer Setup](#developer-setup)
    - [Install Pre-Commit Hooks](#install-pre-commit-hooks)
      - [Steps to Set Up Pre-Commit Hooks](#steps-to-set-up-pre-commit-hooks)
    - [Code Linting with Ruff](#code-linting-with-ruff)
      - [Using Ruff](#using-ruff)

## Install system dependencies

```text
dnf -y install gcc python3-devel libxml2-devel
```

## Set up Python Virtual Environment

To ensure a clean and isolated environment for robottelo, it's highly
recommended to use a Python virtual environment (venv).
This prevents conflicts with system-wide Python packages and allows you
to manage project dependencies independently.

There are multiple tools that you can use to create venv with.
For example [uv](https://docs.astral.sh/uv/pip/environments/),
[virtualenvwrapper](https://virtualenvwrapper.readthedocs.io/en/latest/command_ref.html#managing-environments),
[venv](https://docs.python.org/3/library/venv.html), and many more.

### Create a virtual environment

Use tool of your choice to create a venv. This guide demonstrates how to set
it up using `virtualenvwrapper`.

Install (Fedora/RHEL)

```text
dnf install python-virtualenvwrapper
# or using pip
pip install virtualenvwrapper
```

or install it [using brew](https://formulae.brew.sh/formula/virtualenvwrapper)
if you use MacOS

```text
brew install virtualenvwrapper
```

Reload shell to get access to `virtualenvwrapper` scripts or run

```text
source /etc/profile
```

Create and activate the venv

```text
mkvirtualenv robottelo
```

After running the command, new directory containing the virtual environment
gets created in `$HOME/.virtualenvs`. This is where `virtualenvwrapper`
stores venvs.

Essential `virtualenvwrapper` commands for venv management are:

- `mkvirtualenv` to create the venv
- `workon <venv-name>`
to activate the venv or to show what venv is currently activated
- `rmvirtualenv` to remove the virtualenv.
- `lsvirtualenv` list all virtual environments
  See [the documentation](
https://virtualenvwrapper.readthedocs.io/en/latest/command_ref.html)
for more.

### Clone the repository

Clone the upstream repository from GitHub and enter the robottelo directory.

```text
If you have SSH keys added to your account:
  # git clone --origin upstream git@github.com:SatelliteQE/robottelo.git
Else, the HTTP clone:
  # git clone https://github.com/SatelliteQE/robottelo.git
cd robottelo/
```

Optional: Fork the repository if you haven't done already and
add it as a remote.

```text
git remote add origin git@github.com:<your-github-username>/robottelo.git
```

### Install dependencies
>
> [!TIP]
> Optional: Install [uv](https://github.com/astral-sh/uv) package manager which
> is blazingly fast - [10-100x faster](
> https://github.com/astral-sh/uv/blob/main/BENCHMARKS.md) than `pip`.
>
> ```text
> pip install uv
> ```

Install requirements. If you do not want to use `uv`, start the command with
`pip`. Make sure the virtual environment is activated.

```text
uv pip install -r requirements.txt -r requirements-optional.txt
```

Robottelo is using broker to perform remote execution on the remote hosts.
First, we need to ensure that `broker_settings.yaml` exists and contains the
correct credentials for remote execution. To do that, run `broker --version` to
generate it and to display the path where the config file is stored. Once the
config file is obtained, an editor is opened.

```text
broker --version
Broker settings file not found at /home/franta/.broker/broker_settings.yaml.
Get example file from
https://raw.githubusercontent.com/SatelliteQE/broker/master/broker_settings.yaml.example?
https://raw.githubusercontent.com/SatelliteQE/broker/master/broker_settings.yaml.example
(y, n) [y]:
Downloading example file from:
https://raw.githubusercontent.com/SatelliteQE/broker/master/broker_settings.yaml.example
Version: 0.5.3
Broker Directory: /home/franta/.broker
Settings File: /home/franta/.broker/broker_settings.yaml
Inventory File: /home/franta/.broker/inventory.yaml
Log File: /home/franta/.broker/logs/broker.log
```

That let's you modify the settings. It is recommended to change the following
settings to have remote execution set up correctly.

```yaml
host_username: <remote-user-you-want-to-use-for-remote-exec>
host_password: "<password>"
# IMPORTATNT: keep the following setting only if you want to use key-based
# authentication, comment/remove it otherwise
host_ssh_key_filename: "</path/to/the/ssh-key>"
```

### Configuration

Robottelo uses [Dynaconf](https://dynaconf.com) configuration engine which is
set to load configuration files from the `conf/` directory.

Transform the template configuration files shipped with robottelo into an
actual configuration files.

```sh
for conffile in conf/*.yaml.template; do
  cp -- "$conffile" "${conffile%.yaml.template}.yaml"
done;
```

You can either modify config files in `conf/` or create `settings.local.yaml`
file in the root of the repository to override the settings from `conf/`.

```sh
cp settings.sample.yaml settings.local.yaml
```

To test the initial setup of robottelo, it is recommended to run a test.
Robottelo spins Satellite instances dynamically, to suppress this behavior, a
hostname of an existing Satellite/Foreman instance needs to be specified. To do
that put the following into your `settings.local.yaml` or similarly edit
`conf/server.yaml`.

```yaml
dynaconf_merge: true
server:
  hostnames: ['the.fqdn.of.your.satellite.acme.com']
  ssh_username: <remote-user-name>
  ssh_password: <remote-user-password>
```

#### Additional configuration

Please keep in mind that the above setup is a minimal one. If you or your
organization has an existing robottelo configuration stored elsewhere, it might
be desired to not copy the template configuration files, but copy the existing
one into `conf/`. Depending on what is desired, configuration can be also
symbolically linked to robottelo's `conf/` directory and these settings can be
overridden by `settings.local.yaml`.

### Advanced setup - Git Worktrees for Multiple Satellite Versions

For testing against multiple Satellite versions (6.15.z, 6.16.z, etc.), git worktrees provide an elegant solution to maintain separate environments without complex configuration management.

#### Why Git Worktrees?

- **Environment isolation**: Each satellite version gets its own dedicated workspace
- **Clean configuration**: Separate `settings.local.yaml` per environment eliminates configuration conflicts
- **Simple switching**: No need for version-based hostname switching logic in robottelo
- **Proven workflow**: Uses standard git functionality without framework complexity

#### Setting Up Git Worktrees

1. **Create worktrees for each satellite version you need to test:**

   ```sh
   # From your main robottelo directory
   git worktree add ../robottelo-6.15 6.15.z
   git worktree add ../robottelo-6.16 6.16.z
   ```

2. **Set up dedicated virtual environments for each worktree:**

   ```sh
   # Create separate virtual environments
   mkvirtualenv robottelo-6.15
   mkvirtualenv robottelo-6.16
   ```

3. **Configure each worktree with its own settings:**

   ```sh
   # In robottelo-6.15 directory
   cd ../robottelo-6.15
   workon robottelo-6.15
   uv pip install -r requirements.txt -r requirements-optional.txt

   # Create environment-specific configuration
   cp settings.sample.yaml settings.local.yaml
   # Edit settings.local.yaml with 6.15-specific satellite hostnames
   ```

4. **Example `settings.local.yaml` for each environment:**

   ```yaml
   # robottelo-6.15/settings.local.yaml
   dynaconf_merge: true
   server:
     hostnames: ['sat615-1.example.com', 'sat615-2.example.com']
     ssh_username: root
     ssh_password: your_password

   # robottelo-6.16/settings.local.yaml
   dynaconf_merge: true
   server:
     hostnames: ['sat616-1.example.com', 'sat616-2.example.com']
     ssh_username: root
     ssh_password: your_password
   ```

#### Daily Workflow

Switch between environments easily:

```sh
# Test against Satellite 6.15
cd ~/robottelo-6.15
workon robottelo-6.15
pytest tests/foreman/api/test_ping.py

# Test against Satellite 6.16
cd ~/robottelo-6.16
workon robottelo-6.16
pytest tests/foreman/api/test_ping.py
```

#### Managing Worktrees

```sh
# List all worktrees
git worktree list

# Remove a worktree when no longer needed
git worktree remove ../robottelo-6.15
git branch -d 6.15.z  # if you want to delete the branch too

# Update worktrees with latest changes
cd ../robottelo-6.16
git pull origin 6.16.z
```

### Run tests

Run one of our simplest tests - the test to test `hammer ping`.

```text
pytest tests/foreman/api/test_ping.py
```

The test should pass without errors.

## UI testing setup

This section describes how to set up robottelo for UI testing.

There are multiple ways to run UI tests - different browsers and webdrivers. The default browser used by robottelo is `chrome` and the [webdriver_kaifuku](https://github.com/RedHatQE/webdriver_kaifuku) driver.
This guide walks you through the setup using the default settings. They contain a minimal setting that should quickly get you started with UI testing.

A prerequisite is having a Selenium Grid running. You can spin it up in a container if you do not have one.

```text
podman run -d -p 4444:4444 -p 5900:5900 --shm-size="2g" -e SE_VNC_NO_PASSWORD=1 docker.io/selenium/standalone-chrome:latest
```

If you do not have Grid running on `localhost` on port `4444`, change the `ui.grid_url` setting. You could use the `settings.local.yaml` for that.

```yaml
# settings.local.yaml
---
ui:
  grid_url: http://<fqdn-of-your-grid>:<grid-hub-listen-port>
```

Try to run a UI test

```sh
pytest tests/foreman/ui/test_operatingsystem.py::test_positive_verify_os_name
```

While the test is running, you should see an active session on your [Selenium Grid](http://localhost:4444/ui/#/sessions) in the _Sessions_ section.

### Advanced setup - airgun development

make robottelo env

```sh
git clone --origin upstream git@github.com:SatelliteQE/airgun.git
```

In robottelo venv, remove the existing installation of airgun.

```sh
uv pip uninstall airgun
```

And install airgun in the [development mode](https://setuptools.pypa.io/en/latest/userguide/development_mode.html) - `-e, --editable`, passing the path to the airgun directory as an argument.

```sh
uv pip install --editable ~/airgun
```

> [!WARNING]
> Keep in mind that every time you run `pip install -r requirements.txt`, airgun is updated to the latest version, overriding the editable install.

Let's do a simple patch in airgun, add `sleep` to give us more time to investigate what is on the Operating Systems page.

```patch
diff --git a/airgun/entities/os.py b/airgun/entities/os.py
index 827c46a..2752044 100644
--- a/airgun/entities/os.py
+++ b/airgun/entities/os.py
@@ -33,6 +33,8 @@ class OperatingSystemEntity(BaseEntity):
     def search(self, value):
         """Search for operating system entity"""
         view = self.navigate_to(self, 'All')
+        import time
+        time.sleep(200)
         return view.search(value)

     def read(self, entity_name, widget_names=None):
```

Apply the patch:

```sh
git apply /tmp/the.patch
```

From robottelo directory, run the test:

```sh
pytest tests/foreman/ui/test_operatingsystem.py::test_positive_verify_os_name
```

## Developer Setup

This section guides you through setting up your development environment for robottelo.

### Install Pre-Commit Hooks

Pre-commit hooks help ensure code quality and consistency before code is committed by automatically running checks such as formatting, linting, and security checks.

#### Steps to Set Up Pre-Commit Hooks

1. **Install Pre-Commit**

   Activate your virtual environment and run:

   ```sh
   uv tool install pre-commit
   ```

2. **Install Pre-Commit Hooks**
   Run the following command to install the hooks defined in the .pre-commit-config.yaml file:

   ```sh
   pre-commit install --install-hooks
   ```

3. **Run Pre-Commit Manually**
   To check all files manually, run:

   ```sh
   pre-commit run --all-files
   ```

### Code Linting with Ruff

Ruff is a fast and efficient Python linter that checks your code for style violations and other issues, ensuring consistency across the project. It’s installed automatically when you install the optional dependencies. You can also install it by running the following command.

```sh
uv tool install ruff
```

> [!TIP]
> In most cases, you won't need to run Ruff manually because it's integrated into the pre-commit hooks. Ruff will automatically apply linting and formatting whenever you commit changes.

#### Using Ruff

Once installed, you can manually run Ruff on your code to check for issues.

To lint a specific file or directory, use:

```sh
ruff <file_or_directory>
```

For example:

```sh
ruff tests/
```

This will lint all Python files in the tests/ directory.

**Auto-Fixing with Ruff**

Ruff has an auto-fix feature that can automatically correct some common issues. To run Ruff in auto-fix mode, use:

```sh
ruff --fix <file_or_directory>
```

For example, to auto-fix all issues in the current directory:

```sh
ruff --fix .
```

**Unsafe Fixes**

In rare cases, you may need to apply more aggressive fixes that could potentially change the behavior of your code. To do this, you can run Ruff with the `--unsafe-fixes` option:

```sh
ruff check --fix --unsafe-fixes <file_or_directory>
```

> [!WARNING]
> Use this option cautiously, as it can apply changes that might impact the functionality of your code.

**Pre-Commit Hooks**

Ruff is integrated with the pre-commit hooks in this project, so most of the time, simply running `git commit` will automatically apply Ruff linting and formatting. The pre-commit hook will handle both safe linting and formatting, keeping your codebase clean and consistent.

In most cases, you’ll be fine relying on pre-commit to handle Ruff, and there’s no need to run Ruff manually unless you want to apply unsafe fixes.
