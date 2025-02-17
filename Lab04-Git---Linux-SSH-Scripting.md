This lab was pretty straightforward overall. It involved connecting Linux systems to a Github repository, generating private and public encryption keys, writing scripts for hardening ssh and creating a user which can be logged into with the use of keys rather than a password. 

**Instuctions for connecting a Linux system to a Git repository can be found here:** https://github.com/rosepheobieshea/SYS-265/wiki/Connecting-Linux-System-to-Git-Ecosystem


**Setting up passwordless ssh login**
1. On the client machine generate your keys
```
ssh-keygen -t rsa -b 4096 -C "your_email@domain.com"
```
Accept the default file path and set a password if desired. 

2. On the server machine run the user user-create script which can be found in:
https://github.com/rosepheobieshea/SYS-265/blob/main/linux/rocky8/user-create.sh \
Enter a username and temporary password when prompted. 

3. On the client machine copy your ssh keys to the server with:
```
ssh-copy-id <username>@<server>
```

**Securing ssh**
1. Run the secure-ssh script on the server machine to disable password login and root login:
https://github.com/rosepheobieshea/SYS-265/blob/main/linux/rocky8/secure-ssh.sh
