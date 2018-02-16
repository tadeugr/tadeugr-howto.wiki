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

