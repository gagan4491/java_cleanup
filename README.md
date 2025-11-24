# java_cleanup

An Ansible project to manage Java installation and cleanup on target hosts.

## Repository layout

- `cleanup.yml` — main playbook
- `inventory.yml` — hosts/inventory
- `roles/java_cleanup/tasks/main.yml` — cleanup tasks
- `roles/java8_azul/tasks/main.yml` — Azul Java 8 tasks

## Requirements

- Ansible installed on the control machine (macOS in this environment).
- SSH access to target hosts defined in `inventory.yml`.
- Sufficient privileges on target hosts (use `become` if required).

## Usage

Run the playbook from the repository root:

- Dry run (no changes):
- `ansible-playbook -i inventory.yml cleanup.yml --check --diff`

- Apply changes:
- `ansible-playbook -i inventory.yml cleanup.yml`

Add `-u <user>` or `--ask-become-pass` as needed for authentication.

## Roles

- `java_cleanup`  
  Contains tasks that detect and remove or clean up unwanted Java installations and artifacts.

- `java8_azul`  
  Contains tasks to install/configure Azul Java 8 (Azul Zulu) on target hosts.

## Testing and debugging

- Use `--check` and `--diff` to preview changes.
- Increase verbosity for troubleshooting: `-vvv`.

## Contributing

- Edit or add tasks under `roles/`.
- Update `inventory.yml` and test locally before submitting changes.

