# vsftpd on/off

`vsftpd.yml` enables or disables the vsftpd service on the `test_linux` hosts.

| `vsftpd_state` | Effect |
|---|---|
| `enabled` (default) | Starts vsftpd now and at boot |
| `disabled` | Stops vsftpd now and stops it starting at boot |

## Run from the command line

Put the instance's address and SSH user in `inventory.ini`, then:

```bash
ansible-playbook vsftpd.yml -e vsftpd_state=enabled
ansible-playbook vsftpd.yml -e vsftpd_state=disabled
ansible-playbook vsftpd.yml -e vsftpd_state=disabled --check   # dry run
```

The SSH user needs sudo; add `-K` if sudo asks for a password. To target other hosts, pass
`-e target_hosts=<group or host>`.

The playbook fails without changing anything if vsftpd isn't installed.

## Run from AWX

1. Create a project pointing at this repo, an inventory with the test instance in a `test_linux`
   group, and a Machine credential for its SSH user.
2. Create a job template with playbook `ansible/vsftpd/vsftpd.yml`.
3. Add a survey: variable `vsftpd_state`, multiple choice, `enabled` / `disabled`.
