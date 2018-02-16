# Ping all hosts

```
ansible all -m ping -u root
```

# Define key path

```
ansible all -m ping -u root --private-key=~/.ssh/id_rsa
```

