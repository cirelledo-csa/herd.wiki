# [OS and Application Configuration]

# Linux

##
Our default automation tool for OS and Application Configuration is Ansible.
Ansible is written in python and can be installed with:

  ```
  pip install ansible
  ```

  * Use our baseline ucopacme.$roles ansible roles to create standard Amazon Machine Images
  * Read the friendly manuals [RTFM](https://docs.ansible.com/ansible/latest/index.html)
  * Looking to build something new?
  search [Ansible Galaxy](https://galaxy.ansible.com/):

    ```
    ansible-galaxy search db2
    ```

# Quick start

  * run ansible locally and get list of ansible variables

    ```
    ansible -i "localhost," all -m setup -c local
    ```

  * run ping host

    ```
    ansible -i "$host," all -m setup -u $user --key-file $key_file
    ```

  * run ansible on a host as a user and get list of ansible variables

    ```
    ansible -i "$host," all -m setup -u $user --key-file $key_file
    ```

  * list host but don't do anything

    ```
    ansible -i $inventory all -m setup -u $user --key-file $key_file -f 15 -t /tmp/setup --list-hosts
    ```

  * limit hosts

    ```
    ansible -i $inventory all -m setup -u $user --key-file $key_file -f 15 -t /tmp/setup --limit $hostname
    ```

  * run ansible with 15 concurrent sessions on an inventory and save results per host

    ```
    ansible -i $inventory all -m setup -u $user --key-file $key_file -f 15 -t /tmp/setup
    ```

  * run adhoc raw command on a host

    ```
    ansible -i "$host," all -m raw -a uptime -u $user --key-file $key_file
    ```

# Roles

  * Need a custom ansible role? Use [molecule](https://molecule.readthedocs.io/en/latest/)
  to create small reuseable tested role(s). Install molecule with pip:

    ```
    pip install molecule
    ```

  Initialize a new ansible-galaxy role with:

    ```
    molecule init role -r ucopacme.your-incredible-role -d docker
    ```

  Test your role with:

    ```
    cd ucopacme.your-incredible-role
    molecule converge
    ```

  Develop your role locally with:

    ```
    cd ucopacme.your-incredible-role
    molecule converge
    #hack
    molecule converge
    #more hacking
    molecule converge
    ```

  Molecule converge runs a persistent local docker container so that you don't
  have to start from scratch. You can debug by doing:

    ```
    docker exec -it $container bash
    ```

# Windows
