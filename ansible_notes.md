# ANSIBLE NOTES
### vim settings for yaml files
```
.vimrc
autocmd FileType yaml setlocal ai ts=2 sw=2 et sts=2
```
### Environment Variables
```
ANSIBLE_CONFIG=/path
```
ansible.cfg
```
[defaults] #<== do NOT forget
host_key_checking = false
remote_user = ansible
inventory = /home/ansibleuser/inv.ini
roles_path = /home/ansible/.ansible/roles:/usr/share/ansible/roles#paths : separated
collections_path=/home/ansible/.ansible/collections:/usr/share/ansible/collection
deprecation_warnings=false
log_path = /var/log/ansible/execution.log
check: ansible-inventory --graph --vars
```

### ANSIBLE VAULT
ansible-vault <create|encrypt|decrypt|view|edit|rekey> [--vault-id label@source] [--ask-vault-pass] [--vault-password-file <file>] file.yml
ansible-playbook 

### ANSIBLE_INVENTORY VARIBLES
ansible_user, ansible_host, ansible_port, ansible_connection=local|ssh
[all:vars]
[group_name]
[group_name:children]

### ANSIBLE GALAXY

### JINJA2 TEMPLATES
```
{#comment#} {% for num in [1,2,3] %} {{ num }} {% endfor %} 
if: {% if var is defined %} text {% elif var is not defined %} text2 {% else %} text3 {%endif%}
```

### FILTERS: password_hash('sha512'), float

### FACTS
```
hostvars[host] with hosts: all get host specific facts for each host
groups.all
```

hostname (host, inventory, fqdn), distro, bios ver, total memory, devices, lvms 

ansible_hostname, ansible_fqdn, inventory_hostname, ansible_distribution, ansible_distribution_version, ansible_default_ipv4.address, ansible_default_ipv6.address, ansible_devices.vda.size, ansible_bios_version, ansible_memtotal_mb, ansible_lvm.vgs.vg0.size_g


```
- name: run code on groups
	debug:
	msg: this is dev
	when: "'dev' in group_names"

```

```
---
roles:
  - name: linux-system-roles.systemd
    src: http://192.168.0.100/galaxy/roles/systemd-1.3.1.tar.gz
    version: 1.3.1

```

### Ansible Collections
---
collections:
  - name: http://192.168.0.100/galaxy/collections/community-general-11.4.4.tar.gz
  - name: http://192.168.0.100/galaxy/collections/ansible-posix-2.1.0.tar.gz


SELinux= user:role:type:sensitivity

## MODULES/COLLECTIONS
### INSTALLATION
- yum_repository: name, file, description, baseurl, gpgcheck(bool:check on packages), gpgkey, enabled, repo_gpgcheck(bool:check repository)
- yum: name (list|'*'|"@Development tools"), state (present|latest)
- service: name, state (started, restarted), enabled (true|false)

### DOWNLOAD
- get_url: url, dest, mode, owner, group, secontext

### SCHEDULING
- cron: name, minute, hour, user, job

### ARCHIVING
- archive: path(list), exclude_path,  format, dest
- unarchive: src, dest, remote_src (bool)

### USER & GROUP
- user: name, group, groups, shell, uid, password, state
- group: name, gid, state

### LOGICAL VOLUMES/ FILE SYSTEMS
- parted: device, number, part_end, label, flags, state(present,info*)
- lvg: pvs, vg, state, force
- lvol: vg, lv, size, state, ops

### FILESYSTEM
- filesystem: dev, fstype (xfs, ext4, vfat) 
- mount: src, path, fstype, state(mounted,present), backup

### FILE
- file: path, owner, group,state={touch,directory,link,hard,file}, setype, seuser
- copy: src or content, dest, path, owner, group, mode, setype, seuser

### FILE MODIFICATION
- replace: path, regexp, replace 
- lineinfile: path, regexp, line, state
- blockinfile: path, block, insertafter (EOF), insertbefore
- template: src (template/file.j2), dest, setype, mode, owner, group

### SECURITY
- firewalld: zone, service, permanent, immediate (bool), state (enabled|disabled), port
- selinux: policy (targeted), state (enforcing|permissive|disabled)
- sefcontext: target, setype,state

```
- name: DL
  hosts: localhost
  gather_facts: False

  tasks:
    - name: Download
      ansible.builtin.get_url:
        url: http://192.168.0.101/change.txt
        dest: /root/output/
        mode: '0440'
```

### Scenarios:
LVM: i) check if vg exists and what size. If it is 1.5g make a 1.5g lvm, otherwise 0.8g lvm.
ii) Create lvm from scratch, including patitioning.
