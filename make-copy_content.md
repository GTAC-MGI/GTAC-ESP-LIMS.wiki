ESP sometimes has issues importing yaml files ('make import') or copying pipeline scripts to their appropriate home on the server ('make reload'). This solution provided by L7 should address these issues.

In the VM:
- '~/base' - maps development content that sits outside the VM (the source)
- '~/Lab7_ESP' - where files reside on the server (the destination)

You can set up an Ansible task to create a symlink between the two by running `make copy_content`.

Add this Ansible task to the bottom of the `Makefile`:

`copy_content: ## Only use for dev-content development, to update content files (scripts, etc).  env:dev uses symlinks`
	`ANSIBLE_CONFIG=setup.cfg \`
	`ANSIBLE_SSH_ARGS='-o UserKnownHostsFile=/dev/null -o StrictHostKeyChecking=no -o IdentitiesOnly=yes -o IdentityFile=./.vagrant/machines/default/docker/private_key -o ControlMaster=auto -o ControlPersist=60s' \`
	`ansible-playbook --connection=ssh --timeout=30 --limit="localhost" --inventory-file=roles/hosts --tags=copy_content -v roles/dev.yml`

Set up `dev.yml` in the following way:

`---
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
`
