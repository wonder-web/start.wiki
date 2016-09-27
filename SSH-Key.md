## Check for existing SSH keys
Type this:
```
ls -al ~/.ssh
```
If there is something like _id_rsa.pub_ then you have the key

## Add the existing SSH key
```
clip < ~/.ssh/id_rsa.pub
```