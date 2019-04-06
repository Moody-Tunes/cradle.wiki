We use [ansible](https://docs.ansible.com/ansible/latest/index.html) for provisioning our hosts for running systems needed for moodytunes. One purpose of this automation is to define variables for use by the applications running on the host. These variables will change based on the application and environment being provisioned, and as such it is important to know where to declare the variables loaded into ansible. This page documents the layout of our inventory and variable definitions to assist in managing our host inventories with ansible.

TL;DR
- Host specific variables go in `host_vars/{host}`
- Variables for a specific environment go in `group_vars/{env}`
- Variables that differ between environments go in `group_vars/{app}_{env}`

## Ansible Inventory

Ansible uses an inventory system to know what hosts are to be provisioned and to set arguments/variables on a per host basis. You can also specify groups in the inventory and assign hosts to these groups to allow for greater control over the system you are running ansible against. Consider the following example:

```
# hosts.ini
example ansible_host=192.168.10.10 ansible_connection=ssh

[webservers]
example

[prod:children]
webservers
```

In this example inventory we've defined one host (example) and two groups (webservers and prod.) We set some variables for ansible on the host (ansible_host and ansible_connection) that will be picked up by ansible when running a playbook using this inventory. We then assign the host to the `webservers` group, and assign the `webservers` group to the `prod` group. Groups can be nested in other groups, configurations defined in children groups will always override parent group definitions.

The inventory file used by ansible can be set in the `ansible.cfg` file or passed as a command line argument: `ansible-playbook -i inventory/hosts site.yml`

## Variable Loading Order

## Where Do I Put This Variable?