Linux - How to install ruby via RVM
-----------

Install RVM:

```
$ \curl -sSL https://get.rvm.io | bash -s stable
```

Init environment:

```
$ source /home/USER/.rvm/scripts/rvm
```

Check available Ruby versions:

```
$ rvm list known
```

Install last Ruby versions:

```
$ rvm install ruby-head
```