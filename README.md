# RadiantOne How-To Library

### Practical guides for identity integration, configuration, and troubleshooting

Welcome. This library provides step-by-step resources to help customer engineers understand, configure, and validate RadiantOne solutions. Guides are organized by task so you can find the instructions you need and confirm the outcome.

**Maintained by Rod Castillo**  
Senior Customer Enablement Consultant – Federal | Radiant Logic

---

## Start here

1. Find your topic in the guide index below.
2. Check the guide's tested version, prerequisites, and environment assumptions.
3. Follow the steps and complete the validation checks before applying the procedure more broadly.

**3 tutorials currently available.** Additional technical how-to guides will be added as they are published. Planned topics below are placeholders, not links to completed guides.

## Guide index

| Topic | What you will find | Publication status |
| --- | --- | --- |
| Getting started | Lab setup, navigation, and basic configuration | Planned |
| Active Directory integration | Backend connections, LDAPS, certificate trust, and connectivity | Planned |
| Identity aggregation and lineage | Source mapping, correlation, account classification, and consumer views | Planned |
| Context Builder and schema modeling | [Creating and Using Schema Synonyms in Context Builder](guides/radiantone-schema-synonyms-lab.md) — create an HDAP employee directory, configure two logical schema objects with independent primary keys, and publish and validate a virtual view | Published |
| Virtual views and computed attributes | View configuration, derived attributes, and validation | Planned |
| Groups and memberships | Nested groups, tokenGroups, and membership troubleshooting | Planned |
| Monitoring and Splunk | Log collection, dashboard configuration, and health checks | Planned |
| Persistent cache and replication | [Persistent Cache with HDAP — Hands-On Lab](guides/radiantone-persistent-cache-hdap-lab.md) — build an HDAP source and Raw Layer view, initialize persistent cache, test synchronization, and troubleshoot logs | Published |
| Troubleshooting | Common symptoms, diagnostic steps, and resolution checks | Planned |
| REST API and automation | [Querying RadiantOne ADAP with PowerShell](https://github.com/castillorm/radiantone-how-to/blob/main/guides/powershell-adap-queries.md) — authenticate, validate a bind, and perform read-only namespace searches | Published |

## Planned hands-on guides

Each guide is a standalone exercise focused on a specific RadiantOne capability. Examples will use independent fictional scenarios and synthetic data; no previous exercise is required unless explicitly stated in the guide.

| Planned guide | Skills covered | Status |
| --- | --- | --- |
| Creating Hierarchical Directory Namespaces | Root naming contexts, labels, and backend mounting | Planned |
| Creating Virtual Views of Active Directory | LDAP data sources, schema extraction, content nodes, and source search boundaries | Planned |
| Customizing Primary Keys and Relative Distinguished Names | Unique identifiers, RDN configuration, and collision detection | Planned |
| Creating Multiple Content Branches in a Virtual View | Independent labels, content nodes, and attribute mappings | Planned |
| Filtering Virtual Directory Content Using LDAP Filters | Selection criteria, compound filters, and incremental validation | Planned |
| Deriving Attributes Using Computed Expressions | String manipulation, conditional expressions, and missing-value handling | Planned |
| Constructing Distinguished Names Using Computed Attributes | DN construction, escaping, and reference validation | Planned |
| Enriching Virtual Objects Using Regular Joins | Join keys, secondary searches, LEFT joins, and one-to-many relationships | Planned |
| Returning Multi-Valued Attributes from LDAP Joins | Attribute mapping, cardinality, and completeness checks | Planned |
| Indexing and Refreshing Persistent Caches | Equality indexes, refresh strategies, and change propagation | Planned |
| Troubleshooting Virtual Views Using Runtime Preview | Source filters, attribute visibility, RDNs, and join diagnostics | Planned |

## What to expect from each guide

- A clear objective and expected result.
- Product version and platform details.
- Required access, prerequisites, and example values.
- Numbered configuration steps.
- Validation, troubleshooting, and rollback guidance where applicable.

Examples use synthetic identities and sanitized configuration values. Replace example values with the settings appropriate to your environment.

## Questions or feedback

For questions about these guides or to suggest a topic, contact [rcastilloc@radiantlogic.com](mailto:rcastilloc@radiantlogic.com). Include the guide title, product version, and a sanitized description of the issue.

Use your established support channel for customer-specific incidents. Share logs and environment details through the appropriate private channel.

## About this library

This is a personally maintained technical resource. It supplements official Radiant Logic documentation and support; it is not an official product documentation or support portal. Procedures may vary by version and deployment architecture.

## Contributing

To suggest a guide or correction, use the feedback contact above. A separate contribution guide and publication checklist are planned.
