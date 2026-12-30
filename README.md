# Windows Server 2025 CIS

## Configure a Windows Server 2025 machine to be [CIS](https://www.cisecurity.org/cis-benchmarks/) compliant

### Based on [CIS Microsoft Windows Server 2025 Benchmark v1.0.0](https://www.cisecurity.org/cis-benchmarks/)

Remediation role for Windows Server 2025 member servers, domain controllers and standalone servers, with an optional [syver](https://github.com/krameff/syver) based audit that runs before and after remediation.

---

## Contents

- [Status](#status)
- [Caution(s)](#cautions)
- [Requirements](#requirements)
- [Quick Start](#quick-start)
- [Customising the Role](#customising-the-role)
- [Deviations from the benchmark](#deviations-from-the-benchmark)
- [Domain Members](#domain-members)
- [Next Generation Windows Security profile](#next-generation-windows-security-profile)
- [Stand-alone Servers](#stand-alone-servers)
- [Group Policy Objects](#group-policy-objects)
- [Audit switches and results (beta)](#audit-switches-and-results-beta)
- [Auditing](#auditing)
- [Documentation](#documentation)
- [Looking for support?](#looking-for-support)
- [Testing](#testing)
- [Credits and Thanks](#credits-and-thanks)

---

## Status

### Public Repository

![Org Stars](https://img.shields.io/github/stars/ansible-lockdown?label=Org%20Stars&style=social)
![Stars](https://img.shields.io/github/stars/ansible-lockdown/Windows-2025-CIS?label=Repo%20Stars&style=social)
![Forks](https://img.shields.io/github/forks/ansible-lockdown/Windows-2025-CIS?style=social)
![Followers](https://img.shields.io/github/followers/ansible-lockdown?style=social)
[![X URL](https://img.shields.io/twitter/url/https/x.com/AnsibleLockdown.svg?style=social&label=Follow%20%40AnsibleLockdown)](https://x.com/AnsibleLockdown)
![Discord Badge](https://img.shields.io/discord/925818806838919229?logo=discord)
![License](https://img.shields.io/github/license/ansible-lockdown/Windows-2025-CIS?label=License)

### Lint & Pre-Commit Tools

![YamlLint](https://img.shields.io/badge/yamllint-Present-brightgreen?style=flat&logo=yaml&logoColor=white)
![Ansible-Lint](https://img.shields.io/badge/ansible--lint-Present-brightgreen?style=flat&logo=ansible&logoColor=white)

### Community Release Information

![Release Branch](https://img.shields.io/badge/Release%20Branch-Main-brightgreen)
![Release Tag](https://img.shields.io/github/v/tag/ansible-lockdown/Windows-2025-CIS?label=Release%20Tag&&color=success)
![Main Release Date](https://img.shields.io/github/release-date/ansible-lockdown/Windows-2025-CIS?label=Release%20Date)
![Benchmark Version Main](https://img.shields.io/badge/dynamic/yaml?url=https://raw.githubusercontent.com/ansible-lockdown/Windows-2025-CIS/main/defaults/main/main.yml&query=$.benchmark_version&label=Benchmark%20Version%20Main)
![Benchmark Version Devel](https://img.shields.io/badge/dynamic/yaml?url=https://raw.githubusercontent.com/ansible-lockdown/Windows-2025-CIS/devel/defaults/main/main.yml&query=$.benchmark_version&label=Benchmark%20Version%20Devel)

[![Main Pipeline Status](https://img.shields.io/endpoint?url=https://ansible-lockdown.github.io/github_windows_IaC/badges/Windows-2025-CIS/pipeline-main.json)](https://github.com/ansible-lockdown/Windows-2025-CIS/actions/workflows/lockdown_workflow.yml)
[![Devel Pipeline Status](https://img.shields.io/endpoint?url=https://ansible-lockdown.github.io/github_windows_IaC/badges/Windows-2025-CIS/pipeline-devel.json)](https://github.com/ansible-lockdown/Windows-2025-CIS/actions/workflows/lockdown_workflow.yml)

![Devel Commits](https://img.shields.io/github/commit-activity/m/ansible-lockdown/Windows-2025-CIS/devel?color=dark%20green&label=Devel%20Branch%20Commits)
![Open Issues](https://img.shields.io/github/issues-raw/ansible-lockdown/Windows-2025-CIS?label=Open%20Issues)
![Closed Issues](https://img.shields.io/github/issues-closed-raw/ansible-lockdown/Windows-2025-CIS?label=Closed%20Issues&&color=success)
![Pull Requests](https://img.shields.io/github/issues-pr/ansible-lockdown/Windows-2025-CIS?label=Pull%20Requests)

### Subscriber Release Information

![Private Release Branch](https://img.shields.io/endpoint?url=https://ansible-lockdown.github.io/github_windows_IaC/badges/Private-Windows-2025-CIS/release-branch.json)
![Private Benchmark Version](https://img.shields.io/endpoint?url=https://ansible-lockdown.github.io/github_windows_IaC/badges/Private-Windows-2025-CIS/benchmark-version.json)
[![Private Remediate Pipeline](https://img.shields.io/endpoint?url=https://ansible-lockdown.github.io/github_windows_IaC/badges/Private-Windows-2025-CIS/pipeline-benchmark_v1.0.0.json)](https://github.com/ansible-lockdown/Private-Windows-2025-CIS/actions/workflows/lockdown_workflow.yml)
![Private Pull Requests](https://img.shields.io/endpoint?url=https://ansible-lockdown.github.io/github_windows_IaC/badges/Private-Windows-2025-CIS/prs.json)
![Private Closed Issues](https://img.shields.io/endpoint?url=https://ansible-lockdown.github.io/github_windows_IaC/badges/Private-Windows-2025-CIS/issues-closed.json)

---

## Caution(s)

This role **will make changes to the system** which may have unintended consequences. This is not an auditing tool but
rather a remediation tool to be used after an audit has been conducted.

- Testing is the most important thing you can do. Did we mention testing?
- Check mode is not supported. The role will complete in check mode without errors, but use it with caution.
- This role was developed against a clean install of the operating system. If you are applying it to an existing system,
  review the role for any site specific changes that are needed.
- To use a release version, point to the main branch and the release for the benchmark you wish to work with.
- `win_skip_for_test` defaults to `true` and skips the controls that cut off remote administration: 2.2.3, 2.2.22, 2.2.26, 2.2.27, 2.3.1.3, 9.3.4, 18.10.89.x and 18.10.90.1. Each skipped control adds a warning to the run summary, and the audit reports it as skipped. Set it to `false` only once you have another way onto the host. Before enabling 9.3.4, list the management ports to keep open in `win25cis_firewall_policy_mgmt_ports`.
- A `--check` run reports what the role would change; it does not tell you whether the host meets the benchmark. Use the audit for that.

---

## Requirements

**General:**

- Basic knowledge of Ansible. If you are unfamiliar with Ansible, these links help get started:
  - [Main Ansible documentation page](https://docs.ansible.com)
  - [Ansible Getting Started](https://docs.ansible.com/ansible/latest/user_guide/intro_getting_started.html)
  - [Ansible Community Info](https://docs.ansible.com/ansible/latest/community/index.html)
- A functioning Ansible installation (or AWX / Automation Controller), configured and able to reach the target hosts.
- Read through the tasks in this role to understand what each control does. Some tasks are disruptive and can have
  unintended consequences on a live production system. Also familiarise yourself with the variables in
  `defaults/main/main.yml`.

**Technical Dependencies:**

- Windows Server 2025 (build 26100) - other versions are not supported
- ansible-core 2.16.1 or newer
- Collections listed in [collections/requirements.yml](collections/requirements.yml): `ansible.windows`, `community.windows`
- If using the audit: access to download or add the syver binary and audit content to the system (other options are
  available for getting the content onto the host)
- pywinrm or pypsrp on the controller
- passlib on the controller

---

## Quick Start

Install the collections, then point a playbook at the role:

```sh
ansible-galaxy collection install -r collections/requirements.yml
```

```yaml
- name: Apply CIS hardening
  hosts: windows2025_hosts
  roles:
    - role: Windows-2025-CIS
```

The repository includes a ready made `site.yml` that targets `all` hosts, or the hosts passed in the `hosts` variable:

```sh
ansible-playbook -i inventory site.yml -e hosts=windows2025_hosts
```

To run the audit before and after remediation, set `setup_audit: true` and `run_audit: true` (see [Auditing](#auditing)).

---

## Customising the Role

This role is designed so that the end user should not have to edit the tasks themselves. All customising should be done
by overriding variables from `defaults/main/main.yml` (remediation) and `defaults/main/audit.yml` (audit), for example
in `group_vars`, `host_vars` or with extra vars in the project, job or workflow.

- Every control has a toggle named after its ID, for example `win25cis_rule_1_1_1`, so individual controls can be
  switched off.
- Each section can be switched off with `win25cis_section01` to `win25cis_section19`.

### Matching a Security Level

It is possible to only run level 1 or level 2 controls for CIS. This is managed using tags:

- level1-domaincontroller
- level1-memberserver
- level2-domaincontroller
- level2-memberserver
- ngws-domaincontroller
- ngws-memberserver

Select a level with `--tags`, for example `--tags level1-domaincontroller`.

The level variables in `defaults/main/audit.yml` also need to reflect this, as they control the testing that takes place if
you are using the audit component.

### Tags

There are many tags available for added control precision. Each control has its own set of tags noting what level, what
OS element it relates to, whether it is a patch or audit, and the rule number. NIST references follow a specific
conversion format for consistency and clarity.

Below is an example of the tag section from a control within this role. Using this example, if you set your run to skip
all controls with the tag `password`, this task will be skipped. The opposite can also happen where you run only controls
tagged with `password`.

```yaml
  tags:
    - level1-domaincontroller
    - level1-memberserver
    - automated
    - rule_1.1.1
    - patch
    - password
    - NIST800-171_3.5.2
    - NIST800-53R5_IA-5_1
```

**Conversion format for NIST references:**

1. Standard prefix: all references are prefixed with "NIST".
2. Standard types:
   - "800-53" references are formatted as NIST800-53.
   - "800-53r5" references are formatted as NIST800-53R5 (with 'R' capitalised).
   - "800-171" references are formatted as NIST800-171.
3. Details:
   - Section and subsection numbers use periods (.) for numeric separators.
   - Parenthetical elements are separated by underscores (_), e.g., IA-5(1)(d) becomes IA-5_1_d.
   - Subsection letters (e.g., "b") are appended with an underscore.

---
## Deviations from the benchmark

- **2.2.31 Generate security audits** is set to `LOCAL SERVICE, NETWORK SERVICE, RESTRICTED SERVICES\PrintSpoolerService`,
  not the v1.0.0 value of `LOCAL SERVICE, NETWORK SERVICE`. The Print Spooler service grants this right to its
  own account every time it starts, so the v1.0.0 value only holds until the next service start or reboot. CIS
  corrected the recommendation in v2.1.0 (control 2.2.30); this role applies that value, and the audit asserts
  the same three accounts. On a host with IIS or ADFS installed, CIS notes 2 and 3 require an exception, so the
  role skips 2.2.31 there with a warning and the audit reports it as skipped. Set
  `win25cis_apply_generate_security_audits_on_iis_adfs: true` to apply the baseline on those hosts anyway.

---
## Domain Members

Account Policy is domain scoped. On a domain joined host the Default Domain Policy overwrites local
`[System Access]` at every Group Policy refresh, so section 1 cannot hold there. That is CIS's own position - on
a member server, Account Policies belong in the Default Domain Policy.

Measured on a member server after joining the domain:

| setting | applied by the role | after the domain refresh |
|---|---|---|
| MinimumPasswordLength | 14 | 7 |
| MaximumPasswordAge | 365 | 42 |
| LockoutBadCount | 5 | 0 (`net accounts`: Never) |
| LockoutDuration | 15 | removed |
| ResetLockoutCount | 15 | removed |

All 11 section 1 controls revert. The role detects a domain joined host and skips them with a warning instead.
Only the secedit backed controls are affected - registry backed controls hold.

### Controls the domain overrides

On any host that is not standalone - a member server or a domain controller - these are set by domain policy,
so the role does not apply them and the audit reports them as skipped, with the reason as the test's
`skip_reason`. Both decide from the host itself: the role from its prelim facts, the audit from
`run_audit.ps1`, which reads `Win32_ComputerSystem.DomainRole` and passes `win25cis_system_role` inline.

| Control | Setting | Why the domain wins | Role | Audit |
|---|---|---|---|---|
| 1.1.1 - 1.1.5, 1.1.7 | Password policy | Default Domain Policy sets `[System Access]` | Skipped, with a warning | Skipped, with the reason |
| 1.2.1 - 1.2.4 | Account lockout policy (1.2.3 member server only) | Default Domain Policy sets `[System Access]` | Skipped, with a warning | Skipped, with the reason |
| 2.3.11.6 | Force logoff when logon hours expire | Default Domain Policy sets `ForceLogoffWhenHourExpire = 0` | Skipped, with a warning | Skipped, with the reason |
| 2.3.5.4 | LDAP server signing (domain controller only) | Default Domain Controllers Policy sets `LDAPServerIntegrity = 1`, reverted at the next refresh | Applied, with a warning | Expected to fail on a DC |
| 1.1.6 | Relax minimum password length limits (member server only) | Not overridden - a registry value, not account policy | Applied | Asserted |

Set the skipped controls in the Default Domain Policy, and 2.3.5.4 in the Default Domain Controllers Policy. On a
standalone server every one of them is applied and asserted as normal.

### Tags describe the CIS profile, not where the task runs

A control's `level1-memberserver` / `level1-domaincontroller` tags come straight from its Profile Applicability
in the benchmark, and they never change with the host. The `when` decides whether the task can do anything on
this host. 1.2.3 is the clearest case: CIS scopes it to Level 1 Member Server, but it is an
`AllowAdministratorLockout` value in `[System Access]`, so it only holds on a standalone server and its `when`
restricts it to one. Retagging it to match the `when` would misreport the benchmark.

### What the role enforces on each target type

The benchmark has 462 recommendations. The role holds a task for every one of them, but CIS scopes many to a
single profile, and Windows scopes Account Policy to the domain. Counting only the host facts the prelim sets
and the profile defaults - not the per rule toggles - a default run enforces:

| Target | Enforced by this role | Skipped: not applicable to this target | Skipped: NGWS profile off | Skipped: externally managed |
|---|---|---|---|---|
| Standalone server | 411 | 44 | 7 | 0 |
| Domain member server | 413 | 31 | 7 | 11 |
| Domain controller | 409 | 36 | 7 | 10 |

"Not applicable" means the benchmark does not apply the control to that target - the 31 skipped on a member
server are the Level 1 Domain Controller controls, and the DC skips the Member Server ones. A standalone server
also skips the Member Server controls that would cut off its remote administration or need a domain; see
Stand-alone Servers below.

"Externally managed" is the set the role cannot make stick locally. On a member server that is 1.1.1 - 1.1.5,
1.1.7, 1.2.1 - 1.2.4 and 2.3.11.6. A domain controller is the same list less 1.2.3, which CIS scopes to member
servers only. A clean run against a domain controller is not evidence that those ten controls are enforced; it
reports them as skipped, with the reason, and the audit does the same.

---
## Next Generation Windows Security profile

Next Generation Windows Security (NGWS) is an optional CIS profile, not a third level. Its controls - 18.9.5.x
Device Guard and Credential Guard, and 18.9.26.2 LSA protection - run only when `win25cis_ngws` is true (default
false, in `defaults/main/main.yml`), and the audit asserts them on the same switch, so the two always agree.
They need virtualization based security support on the host, so turn it on deliberately. The ngws tags select
within the profile; they do not enable it on their own.

---
## Stand-alone Servers

The benchmark is written for domain joined servers and says it is not intended for standalone or workgroup
systems. This role still runs on one, and treats it as a member server wherever that is safe: most of the
member server (MS only) controls apply to any server that is not a domain controller.

These stay domain member only:

- 2.2.22 and 2.2.27 deny network and Remote Desktop logon for local accounts. On a standalone server every
  account is local, so applying them cuts off remote administration - the benchmark carries that caution.
- 18.4.1 applies UAC restrictions to local accounts on network logons. On a standalone server that strips
  administrator rights from every remote session, including the one Ansible uses.
- LAPS (18.9.25.x) and the Netlogon secure channel (2.3.6.1, 2.3.6.2) need a domain to mean anything.

Section 1 account policy is applied on a standalone server only; on a domain member the Default Domain Policy
owns it.

---
## Group Policy Objects

This role applies the benchmark directly to the host it runs against. It does not create Group Policy Objects.

GPOs are built by the separate Lockdown Enterprise Windows CIS GPO playbook, one data-driven playbook for
Windows Server 2022, Windows Server 2025 and Windows 11. It reads the same `win25cis_` rule toggles and value
variables as this role, so settings carry over unchanged; its own behaviour is set by `gpo_` variables
(`gpo_action`, `gpo_benchmark`, `gpo_link` and others).

GPO creation used to live in this role behind `win25cis_create_gpos`. That switch, `win25cis_ansible_remediation`
and the `*_gpo`, `*_gpo_name`, domain creation and GPO backup variables are no longer read; leaving them set is
harmless.

If you harden a domain, run both: this role against each member server and domain controller for the host
scoped controls, and the GPO playbook against a domain controller for the Account Policy controls this one
reports as skipped.

---
## Audit switches and results (beta)

**The audit component is in beta while we gather feedback.** It is usable and its results are meaningful, and we
would like to hear how it behaves on your estate. Please raise an issue, or come and talk to us on the
[Discord Server](https://www.lockdownenterprise.com/discord). Remediation is unaffected - `run_audit` and
`setup_audit` both default to `false`, so none of this runs unless you ask for it.

The audit is a set of syver specs generated from this role, so it asserts what the role actually does rather
than a separately maintained restatement of it.

### Switches

| Variable | Default | Effect |
|---|---|---|
| `setup_audit` | `false` | Place the syver binary and the audit content on the host |
| `run_audit` | `false` | Run the audit before and after remediation |
| `audit_only` | `false` | Run the pre-remediation audit, then stop without remediating |
| `fetch_audit_output` | `false` | Collect the result files after the run |

```bash
# stage the binary and content, remediate nothing
ansible-playbook site.yml -e setup_audit=true

# audit the host and stop
ansible-playbook site.yml -e run_audit=true -e audit_only=true

# remediate with a before and after audit
ansible-playbook site.yml -e run_audit=true
```

### The audit binary

`syver.exe` is never committed to this repository. The default `get_audit_binary_method: download` fetches it
from the public release named in `audit_bin_version` and verifies the published SHA256. Keep that digest set:
`win_get_url` checks it, and that check is what stands between a compromised mirror and every audited host
running someone else's binary elevated. A mirror behind basic authentication takes `audit_bin_url_username`
and `audit_bin_url_password`.

To supply your own build instead, set `get_audit_binary_method: copy` and point `audit_bin_copy_location` at it;
it defaults to `syver-windows-amd64.exe` in this role directory.

The audit content is downloaded from the `Windows-2025-CIS-Audit` repository (`audit_content: get_url`). To
test local audit changes, set `audit_content: copy` and point `audit_conf_source` at the sibling checkout.

---

## Auditing

This can be turned on or off with the variables `setup_audit` and `run_audit` in `defaults/main/audit.yml`. The value
is false by default, please refer to the wiki for more details. The role passes its variables to the audit, so only the
controls that are enabled in the role are checked.

The audit uses a small go binary called [syver](https://github.com/krameff/syver), the continuation of
[goss](https://github.com/krameff/goss), along with the relevant configurations to check, without the need for
infrastructure or other tooling. It is a quick, lightweight check of both
the configuration and the live/running settings, which aims to remove
[false positives](https://www.mindpointgroup.com/blog/is-compliance-scanning-still-relevant/) in the process.

Syver replaces goss as it is a signed fork that is regularly updated, and it reads the same goss audit content unchanged.

Refer to [Windows-2025-CIS-Audit](https://github.com/ansible-lockdown/Windows-2025-CIS-Audit).

---

## Documentation

- [Read The Docs](https://ansible-lockdown.readthedocs.io/en/latest/)
- [Getting Started](https://www.lockdownenterprise.com/docs/getting-started-with-lockdown#GH_AL_WINDOWS_2025_cis)
- [Customizing Roles](https://www.lockdownenterprise.com/docs/customizing-lockdown-enterprise#GH_AL_WINDOWS_2025_cis)
- [Per-Host Configuration](https://www.lockdownenterprise.com/docs/per-host-lockdown-enterprise-configuration#GH_AL_WINDOWS_2025_cis)
- [Getting the Most Out of the Role](https://www.lockdownenterprise.com/docs/get-the-most-out-of-lockdown-enterprise#GH_AL_WINDOWS_2025_cis)
- [Changelog](./ChangeLog.md)

---

## Looking for support?

[Lockdown Enterprise](https://www.lockdownenterprise.com#GH_AL_WINDOWS_2025_cis)

[Ansible support](https://www.mindpointgroup.com/cybersecurity-products/ansible-counselor#GH_AL_WINDOWS_2025_cis)

### Community

On our [Discord Server](https://www.lockdownenterprise.com/discord) to ask questions, discuss features, or just chat with other Ansible-Lockdown users

### Contributing

Bug reports and feature requests are welcome from everyone, please raise an issue.

Pull requests are accepted from approved contributors only. To be onboarded, join the [Discord Server](https://www.lockdownenterprise.com/discord) and request contributor access. See [CONTRIBUTING.md](CONTRIBUTING.md) for the full process.

---

## Testing

### Pipeline Testing

Automated tests run on pull requests into devel:

- self-hosted runners using OpenTofu
- ansible collections pulled at the latest version from the requirements file
- the audit runs using the devel branch

---

## Credits and Thanks

Massive thanks to the fantastic community and all its members.

This includes a huge thanks and credit to the original authors and maintainers.

Mark Bolwell, George Nalen, Steve Williams, Fred Witty
