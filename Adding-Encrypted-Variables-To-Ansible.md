When we need to add secrets, keys, or other configurations that shouldn't be read as plaintext we should take care to encrypt these values in version control. This will ensure that the values can still be stored and tracked in git without disclosing them to the world. ansible ships with a module called [ansible-vault](https://docs.ansible.com/ansible/latest/user_guide/vault.html) that can be used to encrypt values to be stored in a variables file.

## Generating The Encrypted Secret

Assume we have a variable with a value of `super-secret-key` that we want to store under the `app_secret_key` name. To store this variable in plaintext, we would simply write:

```
app_secret_key: super-secret-key
```

in the appropriate variables file. However, this would store it as plaintext, and anyone who has access to the file could see the value. To alleviate this, we'll encrypt the secret value before writing it to the variables file. To encrypt a value through ansible-vault, run the following command from the cradle repo root:

`ansible-vault encrypt_string --vault-password-file=.vault_password`

`.vault_password` contains the key used to encrypt values through ansible-vault. After entering this command, it will prompt you to enter your value through stdin. Enter the value and press `ctrl-d` twice to exit. The command will then print out a sequence of text that starts with `!vault |`. This is the encrypted value that should be saved in the variables file.

```
Reading plaintext input from stdin. (ctrl-d to end input)
super-secret-key[ctrl-d][ctrl-d]!vault |
          $ANSIBLE_VAULT;1.1;AES256
          <bunch of numbers as encrypted value>
Encryption successful
```

### Storing The Encrypted Secret

We can then take the output of the previous command and save it in the variables file:

```
app_secret_key: !vault |
    $ANSIBLE_VAULT;1.1;AES256
    <bunch of numbers from previous step>
```

This will store the encrypted value for the variable in the variables file. To properly read the variable when running ansible, you must make sure to pass the vault password file as an argument to ansible like so:

`ansible-playbook site.yml --vault-password-file=.vault_password`