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

Create a new folder under your DevOpsProject named ansible and create two files ie myhosts and playbook1.yaml 

Install ansible sudo apt install ansible

cd into ansible directory and run 

TEST ANSIBLE 

` ansible nodes -i myhosts -m command -a hostname`

INSTALL PYTHON on all nodes

`ansible nodes -i myhosts -m command -a 'sudo apt-get -y install python-simplejson'`

**Run the ansible playbook to install Docker on all the nodes**

`ansible-playbook -i myhosts -K playbook1.yaml`


# CONTAINERIZING WITH DOCKER

create a new directory Docker on node1, create a docker file, requirements.txt, Docker-compose.yml and app.py (present in the git repo)

Test docker-compose app

`docker-compose up` in the directory where the docker file is present, a docker container should start running and we can check it using `docker ps` or using curl node1:port


# Container orchestration using Docker swarm

We will run this docker container on all three nodes

First, install docker swarm using the ansible-swarm-playbook for docker swarm (again present in Github repo, forked from another project)
This should create a new folder for this playbook and we will add our nodes in myhosts file for this playbook. 

myhosts file for ansible-swarm-playbook should look like this

[control]
control

[nodes]
node1
node2
node3

[manager]
node1

[worker]
node2
node3




`ansible-playbook -i myhosts -K swarm.yml`

Note- if you run into an error at this stage, make sure you change the ip address/ or the network adapter it points to what your node has in the swarm.yml file. 
And now the container should be running across all three nodes. We can look at the list using `docker node ls` , status, leader, hostname can be viewed using this. 

Take down the docker container we previously ran in vagrant/docker/ directory and rm the docker container as we now have it running on the swarm. 
`Docker stop "id"`

`Docker rm "id"'

