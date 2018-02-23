# Public key

## Run on local machine

```
ssh-keygen -t rsa -b 4096
```

And copy the key

```
cat ~/.ssh/id_rsa.pub
```

## Run on remove machine

```
nano ~/.ssh/authorized_keys
```

Paste the content.