Welcome to the DevOpsProject wiki!



* Download and install vagrant
* Download Oraclebox


# Provision servers (vms) using vagrant

Cloned my git repo for this lab and ran `vagrant up` command on the terminal within the directory where the vagrantfile is present
provisioned servers will show up in virtualbox


In order to ssh into any vm we have just provisioned, use `vagrant ssh control` control is the name of our node

# Managing server config using ansible
copy the host file from our repo to add info about the nodes in `/etc/hosts`


192.168.56.1 control

192.168.56.2 node1

192.168.56.3 node2

192.168.56.4 node3

If we use `ssh vagrant@node1`, we should be able to ssh into _node1 _from _control_ using the default vagrant password

But we can also set up ssh key pair for easy login

* first we generate the ssh key pair using 

`ssh-keygen`

`ssh-copy-id node1 && ssh-copy-id node2 && ssh-copy-id node3`


# ANSIBLE









