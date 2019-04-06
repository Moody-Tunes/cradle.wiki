We use [ansible](https://docs.ansible.com/ansible/latest/index.html) for provisioning our hosts for running systems needed for moodytunes. One purpose of this automation is to define variables for use by the applications running on the host. These variables will change based on the application and environment being provisioned, and as such it is important to know where to declare the variables loaded into ansible. This page documents the layout of our inventory and variable definitions to assist in managing our host inventories with ansible.

TL;DR
- Host specific variables go in `host_vars/{host}`
- Variables for a specific environment go in `group_vars/{env}`
- Variables that differ between environments go in `group_vars/{app}_{env}`

## Ansible Inventory

Ansible uses an inventory system to know what hosts are to be provisioned and to set arguments/variables on a per host basis. You can also specify groups in the inventory and assign hosts to these groups to allow for greater control over the system you are running ansible against. Consider the following inventory example:

```
example ansible_host=192.168.10.10 ansible_connection=ssh

[webservers]
example

[app:children]
webservers
```

In this example inventory we've defined one host (example) and two groups (webservers and app.) We set some variables for ansible on the host (ansible_host and ansible_connection) that will be picked up by ansible when running a playbook using this inventory. We then assign the host to the `webservers` group, and assign the `webservers` group to the `prod` group. Groups can be nested in other groups, configurations defined in children groups will always override parent group definitions.

The inventory file used by ansible can be set in the `ansible.cfg` file or passed as a command line argument: `ansible-playbook -i inventory/hosts site.yml`

## Variable Loading Order

One of the most important things about ansible is its ability to configure variables to be used when provisioning a host. The two places we define variables are in the `group_vars` and `host_vars` directories. Ansible will look in these directories for variables when gathering facts during provisioning.

When ansible loads the inventory file it will figure out what hosts are defined and what groups they belong to. Based on this configuration it will load the variables it finds from the vars directories in the project. Ansible will look for variables in the `host_vars` directory for the specified host and the `group_vars` directory for all groups the host belongs to. For example, if we have a host named `example` that belongs to the `webservers` group, ansible will load variables from `host_vars/example` and `group_vars/webservers`. You can also specify a directory instead of a file for the lookup, if that is the case ansible will load files from the directory in alphabetical order.

It is important to know that ansible merges variables used in a playbook run for the host being targeted in a particular order. Ansible will first try to look for a variable in the `host_vars` directory for the specified host, then the `group_vars` file for the group(s) the host belongs to, then finally the `group_vars/all` file as a fallback. Using the example inventory file from earlier, the order of variable loading looks like this:

```
host_vars/example  # Highest Priority
group_vars/webservers
group_vars/prod
group_vars/all  # Lowest Priority
```

## Where Do I Put This Variable?

Generally speaking, you should place your variable in the most specific location for the purpose of the variable. In our inventory files, we designate the hosts to be included in the inventory along with an environment we are targeting and a matrix group comprised of the application and the env. This allows us to set general variables for an application, environment, and for a particular application in a particular environment. Consider this example:

```
moodytunes

[mtdj_local]
moodytunes

[local:children]
mtdj_local
```

We have one host here: moodytunes. This host belongs to the `mtdj_local` group and the `local` group. The order of variable loading would be

```
host_vars/moodytunes  # Highest Priority
group_vars/mtdj_local
group_vars/local
group_vars/all  # Lowest Priority
```

Variables defined in `host_vars/moodytunes` will be loaded across all environments (local, prod, qa, etc.) of moodytunes, variables defined in `group_vars/local` will be loaded across all applications provisioned in a local environment, and `group_vars/all` are loaded for everyone. The `group_vars/mtdj_local` is meant to define variables to be used in a local instance of moodytunes and would be different when provisioning an instance in another environment.

In short, try to ask yourself these questions:

- Is this variable specific to a particular host?
- Does this variable change from lower environments to higher environments?

If the variable is specific to a host, but remains constant across environments, put it in `host_vars/`

If the variable is specific to a host AND changes between environments, put it in `group_vars/{app}_{env}`

If the variable is not specific to any host, but changes between on environment, put it in `group_vars/{env}`

If the variable is not specific to any host AND it does not change between environments, put it in `group_vars/all`