# ansible-hackathon-redhat

Project layout for Red Hat Ansible Automation Platform (AAP).

```
rulebooks/                 Event-Driven Ansible (EDA) rulebooks
  webhook.yml              webhook on :5000 -> launches "Hello World" job template
playbooks/                 Automation Controller playbooks
  hello_world.yml
collections/requirements.yml   collections installed on project sync
```

## Setup in AAP

1. **Push this repo** so AAP can pull it (AAP reads from the Git remote, not your local copy).
2. **Credential** (private repo only): *Automation Execution → Infrastructure → Credentials*, type
   *Source Control*, with an SSH key or GitHub token. Use the HTTPS URL with a token,
   or the SSH URL with a key.
3. **Controller project**: *Automation Execution → Projects → Create*, SCM type Git,
   URL `https://github.com/justTil/ansible-hackathon-redhat.git`, branch `main`.
4. **Job template**: name it `Hello World` (the rulebook launches it by this name),
   organization `Default`, inventory `Demo Inventory`, playbook `playbooks/hello_world.yml`.
   Tick **Prompt on launch** for *Extra variables* so EDA can pass `message`.
5. **EDA project**: *Automation Decisions → Projects → Create*, same Git URL.
   The import finds `rulebooks/webhook.yml`.
6. **EDA activation**: *Automation Decisions → Rulebook Activations → Create*, rulebook
   `webhook.yml`, decision environment `Default Decision Environment`, and attach a
   *Red Hat Ansible Automation Platform* credential so EDA can launch controller jobs.
7. **Test**:
   ```bash
   curl -X POST -H 'Content-Type: application/json' \
     -d '{"message": "hi from EDA"}' http://<activation-host>:5000/endpoint
   ```
   A `Hello World` job then appears under *Automation Execution → Jobs*.

## Local testing

```bash
pip install ansible-core ansible-rulebook
ansible-galaxy collection install -r collections/requirements.yml
ansible-playbook playbooks/hello_world.yml
```
