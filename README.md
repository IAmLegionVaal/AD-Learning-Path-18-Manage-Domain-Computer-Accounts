# AD Learning Path 18 — Manage Domain Computer Accounts

## Objective
Create, prestage, move, disable, enable, reset, and safely remove AD computer accounts while understanding their secure-channel role.

## Prerequisites
- Workstations and Servers OUs
- ActiveDirectory PowerShell module
- At least one joined client

## Setup
1. Inspect `CL01` attributes including DNS name, operating system, password last set, and last logon date.
2. Prestage `CL02` in the Workstations OU.
3. Move an existing account between valid OUs and verify policy scope.
4. Practice disable/enable and account reset only on a disposable client.
5. Remove stale objects only after confirming endpoint decommissioning.

```powershell
$DomainDN = (Get-ADDomain).DistinguishedName
New-ADComputer -Name 'CL02' -SamAccountName 'CL02$' `
    -Path "OU=Workstations,$DomainDN" -Enabled $true

Get-ADComputer CL01 -Properties DNSHostName,OperatingSystem,PasswordLastSet,LastLogonDate,Enabled
Move-ADObject -Identity (Get-ADComputer CL01).DistinguishedName `
    -TargetPath "OU=Workstations,$DomainDN"
Disable-ADAccount -Identity (Get-ADComputer CL02)
Enable-ADAccount -Identity (Get-ADComputer CL02)
```

## Validation
```powershell
Get-ADComputer -Filter * -SearchBase 'OU=Workstations,DC=corp,DC=lab' `
    -Properties DNSHostName,OperatingSystem,PasswordLastSet,LastLogonDate,Enabled |
    Select-Object Name,DNSHostName,OperatingSystem,PasswordLastSet,LastLogonDate,Enabled
Test-ComputerSecureChannel -Verbose
```

## Evidence
Store computer inventory, prestage result, OU move, enabled/disabled state, secure-channel test, stale-account decision record, troubleshooting, and final pass/fail status under `evidence/`.

## Troubleshooting
- Reset breaks trust: repair the secure channel from the endpoint with authorized credentials.
- Object cannot move: check destination permissions and deletion protection.
- Duplicate name: investigate DNS and existing endpoints before reuse.

## Security notes
Computer accounts have rotating passwords and authentication rights. Do not delete them based only on `LastLogonDate`; correlate inventory, DNS, DHCP, and management data.

## Cleanup
Remove only disposable `CL02` and return `CL01` to its intended OU.

## References
- Microsoft Learn: `New-ADComputer`
- Microsoft Learn: Secure channel troubleshooting

## Next activity
`AD-Learning-Path-19-Delegate-Password-Reset-Permissions`
