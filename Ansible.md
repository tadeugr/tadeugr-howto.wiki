# Ping all hosts

```
ansible all -m ping -u root
```

# Ping localhost

```
 ansible all -m shell -a "ping -c 3 localhost" -u root
```

# Define key path

```
ansible all -m ping -u root --private-key=~/.ssh/id_rsa
```

# Install nginx in all hosts

```
ansible all -m apt -a "pkg=nginx state=latest update_cache=true" -u root
```

# Tutorials

https://serversforhackers.com/c/ansible-installation-and-basics

