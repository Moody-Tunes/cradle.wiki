We use [ansible](https://docs.ansible.com/ansible/latest/index.html) for provisioning our hosts for running systems needed for moodytunes. One purpose of this automation is to define variables for use by the applications running on the host. These variables will change based on the application and environment being provisioned, and as such it is important to know where to declare the variables loaded into ansible. This page documents the layout of our inventory and variable definitions to assist in managing our host inventories with ansible.

TL;DR
- Host specific variables go in `host_vars/{host}`
- Variables for a specific environment go in `group_vars/{env}`
- Variables that differ between environments go in `group_vars/{app}_{env}`

## Ansible Inventory

## Variable Loading Order

## Where Do I Put This Variable?