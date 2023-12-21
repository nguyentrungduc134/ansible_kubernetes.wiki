kubernetes installation 
#Troubleshoot tips:
Use many hosts by the same first letters: k8s
#Update apt packages
- name: Run the equivalent of "apt-get update" as a separate step
  ansible.builtin.apt:
    update_cache: yes


