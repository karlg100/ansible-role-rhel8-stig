# RHEL 8 STIG remediation fixes

This branch contains four Ansible idempotence corrections for CI validation:

- [Rsyslog](https://github.com/karlg100/content/tree/fix/rsyslog-idempotence): change configuration only when needed and restart rsyslog when any relevant configuration cleanup or insertion changes it.
- [Network sniffer](https://github.com/karlg100/content/tree/fix/network-sniffer-idempotence): disable promiscuous mode only on interfaces that have it enabled.
- [Rootfiles](https://github.com/karlg100/content/tree/fix/rootfiles-idempotence): preserve correct canonical tmpfiles entries and consolidate duplicate or conflicting entries.
- [Audit ordering](https://github.com/karlg100/content/tree/fix/audit-immutable-ordering): insert audit rules before the immutable marker so repeated remediations preserve its final position.

## Provenance

- Content baseline: [942ca145100fcd0ac952e8899d1ecbee5ea6a4ac](https://github.com/ComplianceAsCode/content/commit/942ca145100fcd0ac952e8899d1ecbee5ea6a4ac).
- Combined source: [0622591898be2781cfed3a9816903f9c15c7ed0d](https://github.com/karlg100/content/commit/0622591898be2781cfed3a9816903f9c15c7ed0d).
- Published role baseline: [6af3653de5219cb3d7c3e63ac0932435cd7eb938](https://github.com/RedHatOfficial/ansible-role-rhel8-stig/commit/6af3653de5219cb3d7c3e63ac0932435cd7eb938).

Both content revisions were built with the same Fedora 43 toolchain, using the upstream `rhel8-profile-playbooks` target and `utils/ansible_playbook_to_role.py --dry-run` for the STIG playbook. Only the generated task delta between those revisions was applied to the published role. The branch retains the published versions of all unrelated tasks, defaults, metadata, variables, and README.

## Validation

The source fixes passed 42 focused regression tests: 38 tests executing Ansible tasks against isolated fixtures and four regular-expression tests. The complete role still needs guest CI validation.
