# kubernetes installation:
#  https://computingforgeeks.com/install-kubernetes-cluster-ubuntu-jammy/#3-1-upgrade-your-ubuntu-servers
# #Troubleshoot tips:
# Use many hosts by the same first letters: k8s
# #Update apt packages
# - name: Run the equivalent of "apt-get update" as a separate step
#   ansible.builtin.apt:
#     update_cache: yes
# # using tags to run specifice roles
#     - role: geerlingguy.docker
#       tags: ['docker','run']
# #run test on a node first
#  ansible-playbook -b -i inventory main.yml -uroot --tags "run" --limit=node2
# #ansible.builtin.to_nice_json filter – Convert variable to ‘nicely formatted’ JSON string[](https://docs.ansible.com/ansible/latest/collections/ansible/builtin/to_nice_json_filter.html#ansible-builtin-to-nice-json-filter-convert-variable-to-nicely-formatted-json-string)


