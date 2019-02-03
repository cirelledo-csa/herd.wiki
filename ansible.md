# THIS IS A DRAFT!
# [Ansible](https://www.ansible.com/)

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

  * Need a custom ansible role? Use [molecule](https://molecule.readthedocs.io/en/latest/)
  to create small reuseable tested role(s). Install molecule with pip:

    ```
    pip install ansible
    ```

  Initialize a new role with: (this will create directory tree that includes
  the templates to create an ansible-galaxy role.

    ```
    molecule init role -r ucopacme.your-incredible-role -d docker
    ```


