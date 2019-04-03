Some of the variables in common.yml should be secret. 

To do so, we created a new ansible vault per-host at ```host_vars/INSERT_HOSTNAME_HERE/vault.yml```

```
mkdir host_vars
cd host_vars
mkdir INSERT_HOSTNAME_HERE
cd INSERT_HOSTNAME_HERE
ansible-vault create vault.yml
```

```
vault_fedora4_postgresqldatabase_user_password: actual_password_here
vault_hyrax_postgresqldatabase_user_password: actual_password_here
vault_hyrax_secret_key_base: actual_password_here
vault_tomcat_user_password: actual_password_here
```

The actual passwords should be long, different, and complicated. We use passwords like ```WYP7NlwMBd7v4XiigLCfmGMqyv0im9iXYaiNzK4Eq3ZH5wyVTIrUFXHgWgH6```

Then, in ```vars/common.yml```, change the secure vars to this:

```
fedora4_postgresqldatabase_user_password: "{{ vault_fedora4_postgresqldatabase_user_password }}"
hyrax_postgresqldatabase_user_password: "{{ vault_hyrax_postgresqldatabase_user_password }}"
hyrax_secret_key_base: "{{ vault_hyrax_secret_key_base }}"
tomcat_user_password: "{{ vault_tomcat_user_password }}"
```