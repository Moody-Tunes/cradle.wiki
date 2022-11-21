This page will document the steps for creating a production instance of moodytunes.

## Provisioning

Regardless of the service used to host moodytunes, you'll still need to run ansible against it. Assuming you've followed the steps outlined in the doc, you should just need to enter

```
ansible-playbook \
-i inventory/prod_mtdj \
--ask-become-pass \
--vault-password-file=.vault_password \
mtdj.yml
```

to start the provisioning process. The vault password file should contain the password used when encrypting variables for the host through `ansible-vault`. You'll be prompted for the password set for the ansible user on the host.

This command is saved in the [deploy script](https://github.com/Moody-Tunes/cradle/blob/master/scripts/deploy.bash) file in the project `scripts/` directory. You can run it from the project root to deploy the MoodyTunes production application like so:

```
# Need to have virtual environment activated to run ansible
(venv) bash scripts/deploy.bash
```

## DigitalOcean

Reference:
- https://www.digitalocean.com/community/tutorials/initial-server-setup-with-ubuntu-18-04
- https://www.digitalocean.com/community/tutorials/how-to-set-up-ssh-keys-on-ubuntu-1804

#### 1) Create droplet instance

Through the DigitalOcean console, create a new droplet for provisioning. Select the Ubuntu 18.04 x86 image to use for the virtual machine. The hostname should be set to `moodytunes-prod-#` with the id of the instance being created.

#### 2) Create ansible user

Once the instance is created, we'll need to create the user we login with to provision the machine. First, login to the machine using the root user for the IP address of the new instance. The password is emailed to the MoodyTunes infrasture email. You'll have to change the root password the first time you login. 

Next, execute the following steps on the machine:
- Add a user named ansible with `adduser ansible`
- Add the user to the sudo group with `usermod -aG sudo ansible`

This will create a user named `ansible` and add the user to the sudo group so they can execute privileged commands.

#### 3) Set SSH keys for instance

Since ansible uses ssh keys for sending commands to the target host, we'll need to configure the virtual machine to accept logins using ssh keys.

First, create an ssh keypair on the client machine (your laptop, for instance.) The command to generate a keypair is `ssh-keygen`. The file should be named something to denote this is the key the ansible user is meant to use, something like `id_ansible` would work.

Next, copy the ssh private key to the remote machine. This will add the key to the host `.ssh/authorized_keys` file so the user can login with their ssh key. You'll need to specify the newly created ssh key to send to the server with the `-i` option. The command would be `ssh-copy-id -i ~/.ssh/id_ansible.pub ansible@{{ Host IP Address }}`. You can verify this works by trying to ssh into the server using the newly created public key with ` ssh ansible@{{ Host IP Address }}. This should not require a password to login, as it uses the ssh key for authentication.

#### 4) Disable password authentication to server

Now that we have setup ssh key authentication, we should disable password based authentication to prevent against brute-force password attacks. In the `/etc/ssh/sshd_config` file set the `PasswordAuthentication` variable to `no`. This will prevent password based ssh authentication and require ssh key pair authentication for logging into the server. After you've edited the config file, you'll need to restart the ssh daemon to reload the config:

`sudo systemctl restart sshd.service`

#### 5) Setup SSL with LetsEncrypt

Once the server has been setup, we'll need to manually configure SSL certificates through LetsEncrypt. Fortunately, the process is relatively painless through the use of a package DigitalOcean provides for managing LetsEncrypt on a server. Follow this guide to setup LetsEncrypt with autorenew for the host: https://www.digitalocean.com/community/tutorials/how-to-secure-nginx-with-let-s-encrypt-on-ubuntu-18-04. Note that you don't need the package to manage redirects in the nginx configuration, we already have that setup through our ansible automation.

As of writing, the domains that we would need a cert for are

```
moodytunes.us
www.moodytunes.us
admin.moodytunes.us
```

#### 6) Add instance to production inventory

Once we've created a user for provisioning and added the ssh key for the user, we need to finally add the instance to our production inventory so it can be provisioned. Add the hostname as `moodytunes` and the `ansible_host` value set to the IP address of the new instance. This host should be places under the `mtdj_prod` group. The `ansible_ssh_private_key_file` value should be set to the ssh private key generated for connecting to ansible (like `~/.ssh/id_ansible`)
