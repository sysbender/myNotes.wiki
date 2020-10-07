#  install ansible

1. enable wsl on windows 10
2. install centos (download centos 7), create user, add to wheel (sudoers), groupinstall desktop
3. install python3
4. install ansible as a normal user
5. try ansible
```
# create inventory file , ssh access through key
[example]
ip or hostname

```
 

# Ansible for the Windows Admin by Jeremy Murrah

## Terminology
* task 
* play = task + hosts
* playbook = plays
* hosts/inventory = machines
* vars/facts = variables - stored in a file or retrieved from a host
* list - in json/yaml, array in powershell
* dictionary - in json/yamal = hashtable in powershell
　

## ansible-playbook command line

```
ansible-playbook [options] playbook.yml 
--step : confirmation before each task
--limit : ignore inventory file/group , against specified machines
-v(vvvv) : 
-e : extra variable individially or @filename
--check : run but won't make any change
```