andrewrothstein.temurin
=========

![Build Status](https://github.com/andrewrothstein/ansible-temurin/actions/workflows/build.yml/badge.svg)

Installs Adoptium's OpenJDK distribution [Temurin](https://adoptium.net/releases.html)

Installation
------------

From git, without contacting Ansible Galaxy. Add this to your `requirements.yml` and run `ansible-galaxy role install -r requirements.yml`:

```yml
- name: andrewrothstein.temurin
  src: https://github.com/andrewrothstein/ansible-temurin.git
  scm: git
  version: <commit sha>
```

Use the commit of the [release](https://github.com/andrewrothstein/ansible-temurin/tags) you want. A tag name also works, but a tag can be moved and a commit cannot.

From Ansible Galaxy:

```sh
ansible-galaxy role install andrewrothstein.temurin
```

Either way, the roles this one depends on are installed from git at the commits pinned in [meta/requirements.yml](meta/requirements.yml).

Requirements
------------

See [meta/main.yml](meta/main.yml)

Role Variables
--------------

See [defaults/main.yml](defaults/main.yml)

Dependencies
------------

See [meta/main.yml](meta/main.yml)

Example Playbook
----------------

```yml
- hosts: servers
  vars:
    openjdk_app: jre
    openjdk_ver:
      major: 17
      minor: 0
      patch: 1
      b: 12
  roles:
    - andrewrothstein.temurin
```

License
-------

MIT

Author Information
------------------

Andrew Rothstein <andrew.rothstein@gmail.com>
