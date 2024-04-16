## Summary
LDAP over TLS is a protocol used to securely access directory information services over the Transport Control Protocol (TCP).

## Detailed Overview
Functions:
- uses TCP port 636
- TLS protocol negotiates secure communications between client and server prior to data transmission.
- open source, vendor-neutral

## Example
- LDAP over TLS can be used to emulate role-based access controls on external applications (e.g., github) by querying distributed directory services (e.g., Windows Active Directory) for users and groups and assigning permissions to those users and groups. This replicates the Active Directory structure on the external application and simplifies access controls.
