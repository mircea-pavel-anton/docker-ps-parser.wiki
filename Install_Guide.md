# How to install

## Download the precompiled binaries

Simply download the appropriate binary for you architecture from the [releases page](https://github.com/mikeanth-dev/docker-ps-parser/releases).

Supported architectures:

|  Name   | Architecture |
| :-----: | :----------: |
| x86-64  |  64 bit x86  |
| aarch64 |  64bit ARM   |
| armv6l  |  32bit ARM   |

``` bash
wget https://github.com/mikeanth-dev/docker-ps-parser/releases/download/v1.0.0/docker-ps-parser-x86_64
chmod +x ./docker-ps-parser-x86_64; # make the file executable
sudo mv ./docker-ps-parser-x86_64 /bin/dps; # add it to path
```

## Automated install via Ansible

You can use an automation tool, like Ansible to script out this installation.  
In your playbook/role, you can simply add the following task, and Ansible will take care of it for you!

``` yaml
...
- name: Download dps v1.0.0
  become: true
  get_url:
    url: 'https://github.com/mikeanth-dev/docker-ps-parser/releases/download/v1.0.0/docker-ps-parser-{{ ansible_architecture }}'
    dest: '/bin/dps'
    mode: '0755'
    owner: root
    group: root
...
```

> Note: The arch in the release name matches the ansible `{{ ansible_architecture }}` for all supported architectures.

## Build from source

If you cannot find your architecture supported in the available releases, fear not. There is still a way for you to run this app, by compiling it yourself.

Prerequisites: `g++` & `make`.

Clone this repository and compile the project via the makefile:

``` bash
git clone https://github.com/mikeanth-dvlp/docker-ps-parser.git;
cd docker-ps-parser;
make;
```

You should now have a new file called `dps` in that directory. You can execute it by running `./dps`. However, it would be more convenient to have it readily available at all times, so i recommend copying it to `/bin/` via : `sudo cp ./dps /bin/dps`.
