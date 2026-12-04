# EU CNW Known Exploited Vulnerabilities (EU KEV)

The EU CNW KEV is noting *confirmed* exploitation activity controlled by EU CSIRTs network members and ENISA. 
It assembles a *validated listing of vulnerabilities knowingly exploited during attacks targeting entities within the EU*.

## EU KEV format and description of fields:

| Name                    | Status   | Description |
| --------                | -------- | --------    |
| cveID                   | required | CVE ID of the vulnerability |
| euvdID                  | required | EUVD ID of the vulnerability |
| vendorProject           | required | Vendor or project name for the vulnerability |
| product                 | required | The vulnerable product |
| vulnerabilityName       | optional | Name of the vulnerability |
| dateReported            | required | Date the vulnerability exploitation was reported in the format YYYY/MM/DD |
| patchedSince            | optional | Date the vulnerability was patched in the format YYYY/MM/DD |
| originCNW               | conditional | List of CNW team names if vulnerability exploitation is reported by one or multiple CNW members |
| originCTI               | conditional | List of CTI team names if vulnerability exploitation is reported by one or multiple CTI teams |
| originSupplier          | conditional | `true` (boolean) if active exploitation is reported directly by the vendor or maintainer |
| shortDescription        | required | Short description of the vulnerability |
| exploitationType        | required | 'Ransomware' if known to have been used by a ransomware group; 'APT' if known to have been used by an unspecific state-nexus groups; 'unknown' if the reporting party lacks confirmation that the vulnerability has been utilized by a specific entity |
| threatActorsExploiting  | optional | List of Threat Actors known for exploiting the vulnerability |
| cwes                    | optional | Common Weakness Enumeration (CWE) codes associated with this vulnerability. CWEs are in the format CWE-NNNN; note that the number portion can have any number of digits |
| notes                   | optional | Additional notes related to the vulnerability |

Each entry carries at least one of `originCNW`, `originCTI` or `originSupplier`.

The EU KEV list is ordered by `dateReported` and new entries are added at the top of the list. By default, the list is appended only.
The fields 'dateReported' and 'patchedSince' are dependent on the time zone of the reporting entity. When provided by a CNW member / via ENISA both fields are UTC based.

## EU KEV Publication
### Public repository

Public version (JSON format): [https://github.com/enisaeu/CNW/blob/main/eukev/eukev.json](https://github.com/enisaeu/CNW/blob/main/eukev/eukev.json)

### Schema versions

| Version | File | Published | Change |
| -------- | -------- | -------- | -------- |
| v2 | [schemas/v2/schema.json](schemas/v2/schema.json) | 2026-12-04 | `originSource` replaced by `originCNW`, `originCTI` and `originSupplier` |
| v1 | [schemas/v1/schema.json](schemas/v1/schema.json) | 2026-08-13 | first published schema |

### EUVD Integration

Monitored vulnerability exploitation provided via EU KEV is added to the European Vulnerability Database (EUVD) in the following format:

```Added to EU KEV: YYYY-MM-DD```

### Vulnerability-Lookup integration of EU KEV 

A [feeder has been implemented](https://github.com/vulnerability-lookup/vulnerability-lookup/commit/bd4dc2b7394fc99e22c0ced16d261f6605c8c2b0) making listings available in Vulnerability-Lookup. 


For more information about the EU CSIRTs network, its members and how to get in contact please visit https://csirtsnetwork.eu/
