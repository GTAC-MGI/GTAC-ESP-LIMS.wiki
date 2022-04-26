<img width="759" alt="Screen Shot 2022-04-26 at 3 48 38 PM" src="https://user-images.githubusercontent.com/91081406/165389922-4c917219-7ba0-4495-9393-d2367a689428.png">

## copy_content

ESP sometimes has issues importing yaml files (`make import`) or copying pipeline scripts to their appropriate home on the server (`make reload`). This solution provided by L7 should address these issues.

**Note:** Ansible playbooks can be found in: `/home/vagrant/base/app/esp-content/roles/esp/tasks` (`~/base/app/esp-content/roles/esp/tasks`)

In the VM:
- `~/base` - maps development content that sits outside the VM (the source)
- `~/Lab7_ESP` - where files reside on the server (the destination)

You can set up an Ansible task to copy between the two by running `make copy_content`.

Add this Ansible task to the bottom of the `Makefile`:

```
copy_content: ## Only use for dev-content development, to update content files (scripts, etc).  env:dev uses symlinks
	ANSIBLE_CONFIG=setup.cfg \
	ANSIBLE_SSH_ARGS='-o UserKnownHostsFile=/dev/null -o StrictHostKeyChecking=no -o IdentitiesOnly=yes -o IdentityFile=./.vagrant/machines/default/docker/private_key -o ControlMaster=auto -o ControlPersist=60s' \
	ansible-playbook --connection=ssh --timeout=30 --limit="localhost" --inventory-file=roles/hosts --tags=copy_content -v roles/dev.yml
```

Set up `dev.yml` in the following way:

```
---
- hosts: vagrant

  vars:
    env: dev-content

    server_base: /home/vagrant
    ssh_user: vagrant
    admin_user: admin@localhost
    admin_pass: password
    customer_port: 11702

  vars_files:
    - packages.yaml

  roles:
    - npm
    - esp

  tasks:
  - name: Remove copied folders
    file:
      state: absent
      path: "{{ server_base }}/Lab7_ESP/Data/content"
    tags:
      - copy_content
      - never
  - name: Link Content
    file:
        src: "/home/vagrant/base/content"
        dest: "{{ server_base }}/Lab7_ESP/Data/content"
        state: link
        force: yes
    tags:
      - copy_content
      - never
```

---

## link_content

Adding these Ansible tasks to your `dev.yml` file will allow you to create the symlinks you need:

```
### Dev-Content Environment Symlink Support
    - name: Clear Content for Symlink
      file:
          src: "/home/vagrant/base/content"
          dest: "{{ server_base }}/Lab7_ESP/Data/content"
          state: absent
      tags:
        - link_content
        - never

    - name: Clear Common Content for Symlink
      file:
          src: "/home/vagrant/base/app/esp-content/content"
          dest: "{{ server_base }}/Lab7_ESP/Data/common"
          state: absent
      tags:
        - link_content
        - never

    - name: Clear Sources for Symlink
      file:
          src: "/home/vagrant/base/conf"
          dest: "{{ server_base }}/Lab7_ESP/Data/sources"
          state: absent
      tags:
        - link_content
        - never
    - name: Link Content
      file:
          src: "/home/vagrant/base/content"
          dest: "{{ server_base }}/Lab7_ESP/Data/content"
          state: link
      tags:
        - link_content
        - never
    - name: Link Common Content
      file:
          src: "/home/vagrant/base/app/esp-content/content"
          dest: "{{ server_base }}/Lab7_ESP/Data/common"
          state: link
      tags:
        - link_content
        - never


    - name: Link Sources
      file:
          src: "/home/vagrant/base/conf"
          dest: "{{ server_base }}/Lab7_ESP/Data/sources"
          state: link
      tags:
        - link_content
        - never
```

Adding this to the end of your `Makefile` will allow you to run the symlink command at any time with `make link_content`:

```
link_content: ## Only use for dev-content development, to update content files (scripts, etc).  env:dev uses symlinks
	ANSIBLE_CONFIG=setup.cfg \
	ANSIBLE_SSH_ARGS='-o UserKnownHostsFile=/dev/null -o StrictHostKeyChecking=no -o IdentitiesOnly=yes -o IdentityFile=./.vagrant/machines/default/docker/private_key -o ControlMaster=auto -o ControlPersist=60s' \
	ansible-playbook --connection=ssh --timeout=30 --limit="localhost" --inventory-file=roles/hosts --tags=link_content -v roles/dev.yml
```

These 2 steps should allow you to symlink your local project with the container so `make reload` is no longer required.