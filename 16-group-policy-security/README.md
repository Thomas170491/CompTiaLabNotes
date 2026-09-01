# Group Policy Configuration and Validation

## Summary

This CompTIA Security+ lab validated Group Policy and Organizational Unit configuration in a Windows domain training environment. The supplied Lab on Demand score report records a **10/10 pass** in **31 minutes 44 seconds**.

Because the available artifact is the scored lab result rather than a separate technical write-up, this README only describes tasks directly evidenced by that report.

## Validated Tasks

| Task | Result |
|---|---|
| OU membership | Dani, Cam and PC10 validated as members of the `SalesClients` OU |
| Folder preparation | `C:\SalesDocs` confirmed present |
| Script-support files | `logon.txt` and `logoff.txt` contents validated |
| Command scripts | `scriptlogon.cmd` and `scriptlogoff.cmd` validated |
| GPO configuration | `SalesPolicy` logon/logoff script settings validated |
| OU/GPO relationship | Confirmed that a GPO can be linked to an OU |
| Policy scope | Confirmed that a GPO can contain settings for users, computers or both |
| `gpresult` | Identified as a tool to display GPO policies affecting the system |
| Resultant Set of Policy | Identified as the tool for displaying effective configuration after GPO application |

## Security Relevance

Group Policy is a central Windows administration and security mechanism. Correct OU structure and GPO linking enable administrators to enforce settings consistently across users and computers. Validation tools such as `gpresult` and Resultant Set of Policy help troubleshoot whether expected controls are actually reaching the target system.

## Skills Demonstrated

- Organizational Unit membership validation.
- Group Policy linking concepts.
- User/computer policy scope.
- Logon and logoff script configuration.
- Effective-policy validation with `gpresult` and RSOP.

## Evidence

The attached PDF is the original two-page Lab on Demand score report showing all ten assessed items passed.

[View the score report](./report.pdf)
