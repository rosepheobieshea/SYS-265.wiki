Generate keys for ssh 
```
ssh-keygen -t rsa -C "rose.davis@mymail.champlain.edu"
```

Start the ssh service 
```
eval "$(ssh-agent -s)"
```

Add private key to ssh agent 
```
ssh-add <path to private key>
```

Copy public key and give it to Github 
```
cat <path to public key>
```
Go to Github>Settings>SSH and GPG keys and add the copied key into a new SSH key.

Now you should be able to clone repositories via SSH.

Configure Git with: 
```
git config --global user.email <email>
```
```
git config --global user.name <username>
```
