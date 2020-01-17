We use [ansible](https://docs.ansible.com/ansible/latest/index.html) for provisioning our local and production hosts. The purpose of this automation is to define tasks that provision a host in our system by defining application settings/configuration, manage the file system, and configure processes on the host. These configurations might change based on the application and environment being provisioned, and as such it is important to know where to declare the variables that are loaded by ansible. This page documents the layout of our hosts inventory and variable configuration to ease the process of managing our stack.

TL;DR
- Host specific variables go in `host_vars/{host}`
- Variables for a specific environment go in `group_vars/{env}`
- Variables that differ between application environments go in `group_vars/{app}_{env}`

## Ansible Inventory

Ansible uses an inventory system to know what hosts are to be provisioned and to load variables using when provisioning the host. You can specify groups in the inventory and assign hosts to these groups to offer greater control over the inventory manifest. Consider the following inventory example:

```
example ansible_host=192.168.10.10 ansible_connection=ssh

[webservers]
example

[app:children]
webservers
```

In this example inventory we've defined one host (`example`) and two groups (`webservers` and `app`) We set some variables for ansible on the host (`ansible_hos`t and `ansible_connection`) that will be picked up by ansible when running a playbook using this inventory. We then assign the host to the `webservers` group, and assign the `webservers` group to the `app` group. Groups can be nested in other groups by specify the `children` value for a group.
- Note that child group vars take precedence over their parent when ansible loads the variables for a host. Using the previous example, if we were to set a variable `foo` in for the group `webservers` and also define it for `app`, the value defined for `webservers` would be used. More on variable loading later.
- Note also that ansible maintains a special group called `all`. As the name implies, it is a group that contains every host and group in the inventory. Variables defined for the `all` group can be used by any host defined in the inventory. These are the lowest priority values loaded and will be used only in the case they are not defined by any other host or group.

The inventory file used by ansible can be set in the `ansible.cfg` file or passed as a command line argument: `ansible-playbook -i inventory/hosts site.yml` will provision the hosts defined in the `inventory/hosts` file.

## Variable Loading Order

Ansible will load variables for a host based on its hostname and what groups the host belongs to. The `group_vars` and `host_vars` directories contain files that contain variables to be loaded when running a playbook. These variables can then be used in tasks, templates, and other modules in ansible.

It is important to know that ansible merges variables used in a playbook run for the host in a particular order. Ansible will first try to look for a variable in the `host_vars` directory for the specified host, then the `group_vars` file for the group(s) the host belongs to, then finally the `group_vars/all` file as a fallback. Using the example inventory file from earlier, the order of variable loading looks like this:

```
host_vars/example  # Highest Priority
group_vars/webservers
group_vars/app
group_vars/all  # Lowest Priority
```

## Where Do I Store Variables?

Generally speaking, you should place your variable in the most specific location for the purpose of the variable. In our inventory files we designate the hosts to be included in the inventory, along with an environment we are targeting. We also create a group whose name is comprised of a matrix of the application and the environment. This allows us to set general variables for an application, environment, and for a particular application in a particular environment. Consider this example:

```
moodytunes

[mtdj_local]
moodytunes

[local:children]
mtdj_local
```

We have one host here: `moodytunes`. This host belongs to the `mtdj_local` group and the `local` group. The order of variable loading would be

```
host_vars/moodytunes  # Highest Priority
group_vars/mtdj_local
group_vars/local
group_vars/all  # Lowest Priority
```

Variables defined in `host_vars/moodytunes` will be loaded across every instance of moodytunes.

Variables defined in `group_vars/mtdj_local` will be loaded across every local instance of moodytunes 

Variables defined in `group_vars/local` will be loaded across all applications provisioned in a local environment. 

Variables defined in `group_vars/all` will be loaded for all applications/environments

This can be useful when you consider a separate inventory for production hosts, which would look like this:

```
moodytunes

[mtdj_prod]
moodytunes

[prod:children]
mtdj_local
```

When using this inventory, the following variable definition files would be loaded:

```
host_vars/moodytunes  # Highest Priority
group_vars/mtdj_prod
group_vars/prod
group_vars/all  # Lowest Priority
```

Variables defined in `host_vars/moodytunes` will still be loaded like they are for local moodytunes instances

Variables defined in `group_vars/mtdj_prod` can be used for production instances of moodytunes

Variables defined in `group_vars/prod` can be used for production hosts

Variables defined in `group_vars/all` will still be loaded for local applications/environments

## Sumation

In short, try to ask yourself these questions:

1) Is this variable specific to a particular host?
- Put in `host_vars/{host}`

2) Is this variable constant across applications, but differ from lower environments to higher environments?
-  Put in `group_vars/{env}`

3) Is this variable unique to an application, but differ from lower environments to higher environments?
- Put in `group_vars/{app_name}_{env}`

4) If it is general enough to be used in all environments and applications
- Put in `group_vars/all`

