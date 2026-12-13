# NfSpy: Legacy NFS Identity-Spoofing Client for Security Assessments

![NfSpy: Legacy NFS Identity-Spoofing Client for Security Assessments](http://vulners.com/static/img/kitploit.png)

## What NfSpy is

NfSpy is a Python-based NFS client developed by Daniel Miller to automate the falsification of NFS credentials when mounting a share. It targets the identity assumptions used by NFS before version 4, where the server relies substantially on host trust and accepts the UID and GID asserted by the client.

The project provides two client programs:

- `nfspy` mounts an NFS export through the Filesystem in Userspace (FUSE) library on Linux. Once mounted, standard utilities such as `grep` and `find` can be used to inspect the export.
- `nfspysh` provides an FTP-like interactive shell for exploring NFS exports. It does not require FUSE and can therefore run on non-Linux platforms.

NfSpy is an assessment and post-exploitation utility rather than a newly disclosed vulnerability. The supplied sources do not identify a CVE, affected NfSpy package version, or a patch associated with the project itself.

## Why legacy NFS identity spoofing matters

In the legacy model, authentication is based primarily on the UID and GID sent by the client. The NFS server then applies those asserted identifiers to the exported filesystem. This can work in directories managed through systems such as NIS, NIS+, and LDAP, but only when participating clients are trusted not to impersonate other identities.

If an assessor can reach an export and the deployment accepts a spoofed UID/GID combination, the available file permissions determine the result. Possible outcomes include reading another user's files, modifying data when the export is writable, or accessing directories associated with non-root privileged accounts. The tool does not inherently bypass filesystem permissions or export policy; it changes the identity presented before those controls are applied.

Practical exploitability therefore depends on several deployment-specific factors:

- Network reachability to the NFS server and export
- The server's NFS protocol version
- Export access-control rules
- The configuration of `root_squash`
- Whether `nfs_portmon` is enabled
- UID/GID mappings and filesystem permissions
- Whether the export is read-only or writable

## Installation prerequisites

The provided material establishes that NfSpy is implemented in Python and that the FUSE-based `nfspy` client runs on Linux. It does not provide a complete installation procedure or dependency list. The following setup steps can therefore be treated as prerequisites rather than version-specific installation instructions:

1. Use a Linux environment for the `nfspy` mount client.
2. Install the system packages required for FUSE and NFS client operations.
3. Install Python and the NfSpy package or its source tree using the project's own dependency instructions.
4. Confirm that the `nfspy` and `nfspysh` commands are available.
5. Obtain the appropriate permissions and an approved test scope before connecting to a server or export.

Review the available command-line options with:

```bash
nfspy --help
```

## Practical usage

The source example identifies an NFS server at `192.168.1.124` with a `/home` export. The export list is first inspected with:

```bash
showmount -e 192.168.1.124
```

The example then mounts the export through NfSpy:

```bash
sudo nfspy -o server=192.168.1.124:/home,hide,allow_other,ro,intr /mnt
```

The options shown in the example have several relevant effects:

- `server=192.168.1.124:/home` identifies the target server and export.
- `hide` immediately unmounts the resource in the server's normal mount view while retaining the acquired file descriptor, reducing visibility through commands such as `showmount -a`.
- `allow_other` allows other local users to access the mounted filesystem.
- `ro` requests read-only access.
- `intr` enables interrupt handling for the mounted filesystem.
- `sudo` permits binding to a privileged source port, which may be relevant when `nfs_portmon` restricts accepted source ports.

After mounting, normal file utilities can be used:

```bash
cd /mnt
ls -l
```

Because `hide` preserves access through an already acquired descriptor while removing the resource from the ordinary mounted view, it is particularly suitable for controlled assessments in which operational visibility should be minimized. The example remains a legacy NFS test and should be applied only to systems and exports covered by explicit authorization.

## Interactive access with nfspysh

`nfspysh` offers a second workflow for systems where mounting through FUSE is unsuitable. Its FTP-like shell supports direct exploration of an NFS export without requiring a local Linux mount. The supplied source does not include the complete command syntax, so the exact connection arguments should be taken from the installed tool's help output rather than inferred.

## Security controls worth testing

NfSpy is useful for validating whether compensating controls adequately limit legacy NFS identity spoofing.

### `root_squash`

With `root_squash`, requests claiming UID or GID 0 are treated as `nobody` or an equivalent account. This reduces the value of impersonating root, but it does not prevent the assertion of other UID/GID combinations.

### `nfs_portmon`

`nfs_portmon` rejects requests that originate from source ports outside 513-1024. This makes it harder for an unprivileged local user on a trusted machine to operate a custom spoofing client. It does not stop a malicious host, a user with `su` rights, or an attacker who already controls a root-level client.

### Export restrictions

NFS exports can be restricted by IP address, IP prefix, host name, host list, or `everyone`. The source describes host lists as the most restrictive option because the server returns the list name instead of disclosing its members. Individual IP addresses and host names are described as harder to spoof than broad prefixes, while prefixes and `everyone` provide little meaningful restriction.

These controls should be evaluated as layers rather than treated as complete substitutes for authenticated access control.

## Comparing the two client modes

NfSpy's two modes support different assessment scenarios:

| Feature | `nfspy` | `nfspysh` |
|---|---|---|
| Primary interface | FUSE-mounted filesystem | FTP-like interactive shell |
| Platform requirement | Linux | Can run on non-Linux platforms |
| Familiar file utilities | Supports tools such as `grep` and `find` | Designed for direct interactive exploration |
| Useful when | Local workflow compatibility matters | FUSE is unavailable or inconvenient |

The supplied context does not compare NfSpy with other NFS security tools. The meaningful practical distinction established by the sources is between a conventional FUSE mount and an interactive shell that removes the FUSE dependency.

## Defensive use and detection

NfSpy should be used to test whether legacy NFS services can be accessed with an asserted identity that differs from the expected host or user. Results should be compared with the export's stated authorization model, particularly when IP addresses or hostnames are treated as the primary trust boundary.

Relevant defensive controls include:

- Preferring NFS version 4 or later where operationally feasible
- Keeping `root_squash` and source-port restrictions enabled where supported
- Restricting network access to required NFS clients
- Scoping export rules narrowly
- Using read-only exports when writes are unnecessary
- Reviewing ownership and permissions for sensitive data
- Auditing NFS access for unusual UID/GID assertions or unexpected source hosts
- Validating whether normal mount discovery reflects the full scope of active client access

The security significance of NfSpy is therefore operational: it lowers the effort required to test a known weakness in legacy NFS identity assumptions, making the quality of server-side authorization and compensating controls easier to evaluate.

[Full story](https://bolbolabadi.ir/en/tool.php?slug=nfspy-legacy-nfs-identity-spoofing-client-for-security-assessmen-ca0279)

#NfSpy #NFS_security #penetration_testing #FUSE #cybersecurity_tools