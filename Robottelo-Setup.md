# How to setup Robottelo

- [How to setup Robottelo](#how-to-setup-robottelo)
  - [Install system dependencies](#install-system-dependencies)
  - [Set up Python Virtual Environment](#set-up-python-virtual-environment)
    - [Create a virtual environment](#create-a-virtual-environment)
    - [Clone the repository](#clone-the-repository)
    - [Install dependencies](#install-dependencies)
    - [Configuration](#configuration)
      - [Additional configuration](#additional-configuration)
    - [Run tests](#run-tests)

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
git clone --origin upstream git@github.com:SatelliteQE/robottelo.git
cd robottelo/
```

Optional: Fork the repository if you haven't done already and
add it as a remote.

```text
git remote add origin git@github.com:<your-github-username>/robottelo.git
```

### Install dependencies

Optional: Install [uv](https://github.com/astral-sh/uv) package manager which
is blazingly fast - [10-100x faster](
https://github.com/astral-sh/uv/blob/main/BENCHMARKS.md) than `pip`.

```text
pip install uv
```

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

### Run tests

Run one of our simplest tests - the test to test `hammer ping`.

```text
pytest tests/foreman/api/test_ping.py
```

The test should pass without errors.

## UI testing setup

docker run

```yaml
ui:
  browser: remote
  webkaifuku:
    webdriver_options:
      command_executor: http://localhost:4444
```

http://localhost:4444/ui/#/sessions

Advanced, make robottelo env, git clone airgun, remove airgun, symlink local one.