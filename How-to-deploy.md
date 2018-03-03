# Warning
Deploying on multiple workers is not supported as database replication is not configured.
## Requirements
- Ubuntu 16.04
- SSL key for https://gregory-k.me
- Ansible >= 2.4
- Travis CI
## Deployment to Digital Ocean
- Add your ssh private key to Digital Ocean droplets (e.g. /root/.ssh/authorized_keys)
- Setup Ansible hosts to use desired droplets
- Run `ansible-playbook --vault-id db@db_keyfile.txt --vault-id cert@cert_keyfile.txt deploy.yml`
- Run `ansible-playbook make-travis-deployable.yml`
- Enable Travis CI

Note: repository contains database password and SSL keys encrypted with `db_keyfile.txt` and `cert_keyfile.txt`. These files must be present on deployers machine. Also `.travis.yml` relies on your Travis configuration to have keys for `ansible_key.enc`.
