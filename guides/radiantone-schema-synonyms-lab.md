# RadiantOne Hands-On Tutorial: Creating and Using Schema Synonyms in Context Builder

**Technical Skills Library | RadiantOne 7.4.x | Version 1.1**

**Audience:** Directory administrators and identity engineers  
**Estimated duration:** 60–90 minutes, including source preparation  
**Difficulty:** Intermediate

## 1. Purpose

This exercise demonstrates how to create two logical representations of the same LDAP object using Schema Manager and publish them through a single virtual view. One representation identifies employees by employee number; the other identifies them by email address. Neither requires a second physical copy of the source directory.

### Learning objectives

- Explain the relationship between an LDAP source, an ORX schema and a DVX view.
- Create a schema synonym and assign it an independent primary key.
- Configure label nodes, content nodes and relative distinguished names (RDNs).
- Publish a virtual view and validate its entries with LDAP searches.

## 2. Fictional business scenario

A fictional organization maintains an employee directory. An internal payroll application identifies employees by employee number, while a collaboration application identifies them by email address. Both applications need access to the same employee information through LDAP.

The exercise publishes two alternative namespaces without changing the source objects or their original DNs.

```text
Existing LDAP employee directory
              |
      employee_lab.orx
       /             \
  inetOrgPerson    employee_by_email (synonym)
  PK: employeeNumber  PK: mail
       \             /
      employee_lookup.dvx
              |
      o=employee_lookup
       /             \
 ou=ByNumber       ou=ByEmail
```

## 3. Technical concepts

| Concept | Meaning |
|---|---|
| Data source | Connection to the existing LDAP directory. |
| ORX | Context Builder metadata describing source objects, attributes and keys. |
| Schema synonym | Alternative logical representation of an existing schema object, with independently configurable metadata. |
| Primary key | Attribute or combination of attributes used to identify an object in the logical model. |
| DVX | Virtual view definition describing hierarchy, content, mappings and other runtime behavior. |
| Label node | Static organizational node. |
| Content node | Dynamic node that retrieves source entries. |
| RDN | Naming component that identifies an entry relative to its parent. |
| DN | Full LDAP path identifying an entry. |

A synonym does not create an LDAP object class, duplicate source records, or automatically aggregate entries. It allows the same source object to be used with different logical keys. A key must be populated and unique within the intended population. Changing ORX metadata does not enforce uniqueness in the source.

## 4. Prerequisites and configuration worksheet

Use a nonproduction RadiantOne 7.4.x instance and administrative access to Context Builder, Directory Namespace and LDAP data source configuration. This lab creates its own writable HDAP source directory; no external LDAP server is required. The RadiantOne LDAP data source must have read access to the sample entries. Use a separate lab naming context; do not overwrite an existing view or store.

| Parameter | Example value |
|---|---|
| HDAP root naming context | `dc=example,dc=test` |
| LDAP data source | `employee_source` |
| Source base DN | `ou=Staff,dc=example,dc=test` |
| Source object class | `inetOrgPerson` |
| Schema | `employee_lab.orx` |
| Original schema object | `inetOrgPerson` |
| Synonym | `employee_by_email` |
| Virtual view | `employee_lookup.dvx` |
| Published root | `o=employee_lookup` |
| Number branch | `ou=ByNumber` |
| Email branch | `ou=ByEmail` |

Substitute your actual source connection and base DN consistently. The example assumes a standard LDAP schema supporting inetOrgPerson. For an AD source, extract `user` instead and use the actual populated employee identifier attribute; AD deployments commonly use `employeeID`. Do not assume that the two schemas are interchangeable.

## 5. Create the LDAP employee directory

### 5.1 Understand the source directory

RadiantOne Directory (HDAP) provides a local LDAP-accessible directory. In this exercise it acts as the physical source of the employee records. The later virtual view reads those records through a separate LDAP connection to the same RadiantOne service. No persistent cache or external directory is required.

```text
RadiantOne HDAP source
  dc=example,dc=test
    ou=Staff
      uid=areed
      uid=mellis
      uid=clane
           |
  LDAP data source: employee_source
           |
  Context Builder (ORX and DVX)
           |
  o=employee_lookup (separate virtual naming context)
```

### 5.2 Create the HDAP naming context

1. Sign in to the RadiantOne Main Control Panel with an administrative account.
2. Open **Directory Namespace** and review the existing root naming contexts.
3. Confirm that `dc=example,dc=test` is not already in use. If it is, choose a dedicated alternative suffix and substitute it throughout this exercise; never overwrite an existing store.
4. Start the wizard to create a new root naming context.
5. Enter `dc=example,dc=test` as the naming context.
6. Select **RadiantOne Directory (HDAP) Store** as the backend type (not Virtual Tree or Persistent Cache).
7. Complete the wizard, save and apply the configuration as required by your release.
8. Select the new store and verify that it is active. Retain schema checking and verify that the LDAP schema supports `domain`, `organizationalUnit`, `inetOrgPerson`, `employeeNumber` and `mail`. If necessary, consult the directory schema configuration before importing records.
9. Review indexed attributes. For this small exercise, defaults are sufficient; for larger populations, equality indexes on `employeeNumber` and `mail` are useful.
10. Open **Directory Browser** and check whether the root entry already exists. A configured naming context and an actual LDAP root entry are distinct concepts. Do not import a duplicate root entry.

### 5.3 Prepare the synthetic employee records

Use the following entirely synthetic population. Both keys are deliberately unique and single-valued.

| Name | Employee number | Email |
|---|---|---|
| Avery Reed | E1001 | avery.reed@example.test |
| Morgan Ellis | E1002 | morgan.ellis@example.test |
| Casey Lane | E1003 | casey.lane@example.test |

Save the following LDIF as `employee_source.ldif` in a local lab working directory. If the source suffix differs, replace it in every DN. Remove the first record if the HDAP root entry already exists, and omit any other parent record that already exists. No passwords are needed for these demonstration records.

```ldif
dn: dc=example,dc=test
objectClass: top
objectClass: domain
dc: example

dn: ou=Staff,dc=example,dc=test
objectClass: top
objectClass: organizationalUnit
ou: Staff

dn: uid=areed,ou=Staff,dc=example,dc=test
objectClass: top
objectClass: person
objectClass: organizationalPerson
objectClass: inetOrgPerson
uid: areed
cn: Avery Reed
sn: Reed
givenName: Avery
employeeNumber: E1001
mail: avery.reed@example.test

dn: uid=mellis,ou=Staff,dc=example,dc=test
objectClass: top
objectClass: person
objectClass: organizationalPerson
objectClass: inetOrgPerson
uid: mellis
cn: Morgan Ellis
sn: Ellis
givenName: Morgan
employeeNumber: E1002
mail: morgan.ellis@example.test

dn: uid=clane,ou=Staff,dc=example,dc=test
objectClass: top
objectClass: person
objectClass: organizationalPerson
objectClass: inetOrgPerson
uid: clane
cn: Casey Lane
sn: Lane
givenName: Casey
employeeNumber: E1003
mail: casey.lane@example.test
```

### 5.4 Import the employee directory

Use an LDAP client with LDIF import capability, such as Apache Directory Studio, to add the records to the HDAP store.

1. Create an LDAP connection to your RadiantOne server using its configured LDAP or LDAPS endpoint. The common default LDAP port is 2389; verify the actual port in your installation.
2. Authenticate with an authorized lab administrator or an account permitted to add entries to the new HDAP store. Use TLS where credentials would otherwise traverse an untrusted network.
3. Browse the root naming context and confirm which parent entries already exist.
4. In Apache Directory Studio, select the connection and use **Import > LDIF Import** (the exact menu location may vary). Select `employee_source.ldif` and the connection to RadiantOne.
5. Run the import and inspect the results for errors. Entries must be added in parent-before-child order. If an entry already exists, inspect it before retrying; do not enable overwrite or delete existing entries to resolve an import error.
6. Refresh Directory Browser and expand the new naming context.

Expected directory structure:

```text
dc=example,dc=test
  ou=Staff
    uid=areed
    uid=mellis
    uid=clane
```

Alternatively, if OpenLDAP command-line utilities are installed, use the following example from a trusted lab host (replace the hostname, port and bind DN as appropriate):

```bash
ldapadd -x -H ldap://localhost:2389 -D "cn=Directory Manager" -W -f employee_source.ldif
```

This example assumes local execution and a configured LDAP listener. For remote access use an appropriately configured TLS endpoint. The `-W` option prompts for the password rather than placing it in the command line.

### 5.5 Configure the LDAP data source

Context Builder needs an LDAP data source to extract the source schema and retrieve employee records. Although the HDAP store is hosted by RadiantOne itself, configure a dedicated connection for this exercise.

1. In Main Control Panel, navigate to **Settings > Server Backend > LDAP Data Sources** (menu names may vary by release).
2. Add a new LDAP data source named `employee_source`. If that name is already in use, choose a new name and update the worksheet and later steps.
3. Select the generic LDAP directory type where requested.
4. Enter the following connection settings, substituting your actual endpoint and authorized bind identity.

| Setting | Example value |
|---|---|
| Data source name | `employee_source` |
| Host | `localhost` (when connecting to the same RadiantOne instance) |
| Port | `2389` (verify configured port) |
| Base DN | `dc=example,dc=test` |
| Bind DN | Authorized lab read account; lab administrator only if necessary |
| Password | Enter securely in the configuration UI |
| TLS | Match the configured listener and trust settings |

5. Test the connection and save the data source.
6. Verify the bind identity can search the Staff branch and read both key attributes. Schema extraction also requires access to the source schema metadata.

The connection must target the HDAP source, not the virtual naming context created later. This prevents a circular dependency. In a clustered environment use an approved reachable endpoint and verify the connection from the relevant nodes.

### 5.6 Validate the source directory

Using an LDAP client connected to the source, perform the following search:

| Search parameter | Value |
|---|---|
| Base DN | `ou=Staff,dc=example,dc=test` |
| Scope | One Level (or Subtree) |
| Filter | `(objectClass=inetOrgPerson)` |
| Attributes | `uid,cn,employeeNumber,mail` |

Expected: exactly three entries. Verify both key attributes are present exactly once on each entry and that neither key repeats across entries.

Run two additional searches at the same base and scope:

| Filter | Expected result |
|---|---|
| `(employeeNumber=E1001)` | Avery Reed only |
| `(mail=avery.reed@example.test)` | Avery Reed only |

Both searches must return the same source DN: `uid=areed,ou=Staff,dc=example,dc=test`.

If the connection fails, check the listener, port, TLS and bind credentials. If the search returns no entries, check the base DN, scope, import results and access permissions. If a schema violation occurs during import, verify the supported object classes and attributes rather than disabling schema checking indiscriminately.

### 5.7 Source preparation completion checklist

- [ ] Dedicated HDAP naming context is active.
- [ ] Staff organizational unit and all three employee records exist.
- [ ] LDAP data source `employee_source` connects successfully.
- [ ] Both key attributes are populated, single-valued and unique.
- [ ] Employee-number and email searches return the same source record.

Do not proceed to Schema Manager until these checks pass.

## 6. Create the ORX schema

### 6.1 Extract LDAP metadata

1. Launch Context Builder from the RadiantOne Main Control Panel.
2. Open Schema Manager and select the LDAP schemas area.
3. Start a new LDAP schema extraction using the new/extract schema action.
4. Select `employee_source` as the LDAP data source.
5. Supply the source base DN if requested by the extraction dialog.
6. Name the schema `employee_lab` and complete the extraction.
7. Open the resulting `employee_lab.orx` schema and locate `inetOrgPerson` under Tables.
8. Expand its Fields and verify `employeeNumber`, `mail`, `cn`, `sn`, `givenName` and `uid` are available.

If an attribute is missing, verify that it is supported and exposed by the source. Refresh the extraction or use the schema object's Add New Attribute action to define the missing metadata with an appropriate string type. Adding metadata does not populate a source attribute.

### 6.2 Configure the original object's primary key

1. Right-click `inetOrgPerson` and select **Edit Primary Key**.
2. Remove the existing selected key from the primary-key list.
3. Select `employeeNumber` from the available attributes and move it into the primary-key list.
4. Apply the change.
5. Right-click the object and open **Edit RDN**. Configure the naming attribute/display to use `employeeNumber` where supported.
6. Verify the object properties show `employeeNumber` as the primary key.

The source DN remains unchanged. This configuration describes how the object will be identified in a virtual view.

### 6.3 Create the synonym

1. Right-click the original `inetOrgPerson` object.
2. Select **Define Synonym**.
3. Enter `employee_by_email` as the synonym name and confirm.
4. Locate the new object, typically under Views in Schema Manager.
5. Expand its Fields and verify that the employee attributes were copied.
6. Right-click `employee_by_email` and select **Edit Primary Key**.
7. Remove any inherited primary key and select `mail` as the only primary key.
8. Apply the change. Use **Edit RDN** to set the naming display to `mail` where supported; the final RDN can also be configured in View Designer.
9. Verify the synonym's Base Table is `inetOrgPerson` and its LDAP object class remains the original source class.
10. Save the ORX.

### 6.4 Validate the completed metadata

| Property | Original | Synonym |
|---|---|---|
| Object name | inetOrgPerson | employee_by_email |
| Primary key | employeeNumber | mail |
| Base Table | Empty | inetOrgPerson |
| LDAP object class | inetOrgPerson | inetOrgPerson |
| Source | employee_source | employee_source |

The source LDAP object class may display its full inherited hierarchy. The synonym name is not a new LDAP object class. Both objects must retain both key attributes.

## 7. Create the DVX virtual view

### 7.1 Create the view definition

1. Open Context Builder > View Designer.
2. Start a new view definition using the New View action.
3. Name the view `employee_lookup` and select `employee_lab.orx` as its LDAP schema.
4. Confirm creation and select the design-time root (typically `dv=employee_lookup`).
5. Save the view as `employee_lookup.dvx`.

### 7.2 Build the employee-number branch

1. Select the design-time root and choose **New Label**.
2. Set the RDN attribute to `ou` and value to `ByNumber`; use organizationalUnit for the label if prompted.
3. Select the new label and choose **New Content**.
4. Select the original `inetOrgPerson` schema object.
5. Select the content node and open **Node Properties > RDN Settings**.
6. Set the RDN name to `employeeNumber` and retain `employeeNumber` as the source value. Confirm the generated RDN display reflects that mapping.
7. In the Attributes area, expose `objectClass`, `employeeNumber`, `mail`, `uid`, `cn`, `sn` and `givenName`.
8. In Advanced Settings, locate Configuration Parameters / Parent DN Settings and set the LDAP starting point to `ou=Staff,dc=example,dc=test`. Use one-level scope if configurable, since the sample entries are direct children.
9. In the LDAP Filter settings, configure:

```ldap
(&(objectClass=inetOrgPerson)(employeeNumber=*)(mail=*))
```

10. Save the view and open Runtime Preview. Expand `ou=ByNumber` and verify three entries with employee-number RDNs.

### 7.3 Build the email branch

1. Return to the design tree and select the root, not the existing label.
2. Create a second label with RDN `ou=ByEmail`.
3. Select that label and choose **New Content**.
4. Select `employee_by_email`, the synonym created in Schema Manager.
5. In RDN Settings, set the RDN name to `mail` and retain `mail` as its source value.
6. Expose the same attributes as the first branch.
7. Configure the same LDAP source starting point and search scope as the first branch.
8. Apply the same LDAP filter used in Section 7.2. Do not filter on `objectClass=employee_by_email`; that is a logical metadata name, not a source LDAP class.
9. Save the DVX and refresh Runtime Preview.

Expected design tree:

```text
dv=employee_lookup
  ou=ByNumber                 [label]
    inetOrgPerson             [content: employeeNumber]
  ou=ByEmail                  [label]
    employee_by_email         [content: mail]
```

Both branches should return three entries. Runtime Preview may display the design-time root rather than the final published suffix.

## 8. Publish the virtual view

1. In Main Control Panel, open Directory Namespace.
2. Create a new root naming context `o=employee_lookup`.
3. Select Virtual Tree as the backend type and choose the option to use an existing virtual view.
4. Select `employee_lookup.dvx`, complete the wizard, and save/apply the configuration.
5. Open Directory Browser and refresh the tree.
6. Expand the published root and both child branches.

Expected published directory:

```text
o=employee_lookup
  ou=ByNumber
    employeeNumber=E1001
    employeeNumber=E1002
    employeeNumber=E1003
  ou=ByEmail
    mail=avery.reed@example.test
    mail=morgan.ellis@example.test
    mail=casey.lane@example.test
```

There are six published employee entries across the two branches, representing three underlying source records. This exercise uses dynamic virtualization; persistent caching and joins are not required.

## 9. Validate the implementation

Run the following searches against RadiantOne using Directory Browser or an LDAP client. Request `cn,uid,employeeNumber,mail` for each search. Use a bind identity authorized to read the lab namespace.

| Test | Base DN | Scope | Filter | Expected |
|---|---|---|---|---|
| Number population | `ou=ByNumber,o=employee_lookup` | One level | `(objectClass=*)` | 3 |
| Email population | `ou=ByEmail,o=employee_lookup` | One level | `(objectClass=*)` | 3 |
| Number lookup | `ou=ByNumber,o=employee_lookup` | One level | `(employeeNumber=E1001)` | 1 |
| Email lookup | `ou=ByEmail,o=employee_lookup` | One level | `(mail=avery.reed@example.test)` | 1 |
| Number DN | `employeeNumber=E1001,ou=ByNumber,o=employee_lookup` | Base | `(objectClass=*)` | 1 |
| Email DN | `mail=avery.reed@example.test,ou=ByEmail,o=employee_lookup` | Base | `(objectClass=*)` | 1 |
| Unknown key | `ou=ByNumber,o=employee_lookup` | One level | `(employeeNumber=E9999)` | 0 |

The two base-level lookups should return equivalent employee information:

```ldif
dn: employeeNumber=E1001,ou=ByNumber,o=employee_lookup
cn: Avery Reed
uid: areed
employeeNumber: E1001
mail: avery.reed@example.test
```

```ldif
dn: mail=avery.reed@example.test,ou=ByEmail,o=employee_lookup
cn: Avery Reed
uid: areed
employeeNumber: E1001
mail: avery.reed@example.test
```

Compare all three employee numbers and emails across both branches. Verify that each pair refers to the same source uid and that all six published DNs are unique.

### Optional change test

In the isolated test source, change Avery's `mail` to `avery.new@example.test`. Refresh the virtual view and verify the number-based DN remains unchanged, the email-based DN changes, and the old email-based DN no longer resolves. Restore the original value afterward. This illustrates why a mutable attribute may be unsuitable as a long-term production identifier. Account for any configured caching before interpreting results.

## 10. Troubleshooting

| Symptom | Checks and corrective actions |
|---|---|
| Synonym not available in View Designer | Save the ORX; verify the selected schema and reopen or refresh View Designer. |
| Both branches empty | Test the LDAP connection, source base, scope, bind permissions and filter directly against the source. |
| Only one branch empty | Compare content-node source settings, key mapping and exposed attributes. Check the synonym Base Table and source class. |
| Entries missing | Verify both keys exist on each source entry; the lab filter requires both. |
| Unexpected RDN name | Review the content node RDN Settings and inherited schema RDN display. |
| Duplicate DNs | Check for duplicate or multivalued key attributes. Do not assume a primary key declaration deduplicates records. |
| Preview works but published search fails | Verify the root mapping, applied configuration, LDAP endpoint and access controls. |
| Base lookup fails despite listing | Compare the exact published DN, primary key and RDN mapping; check DN escaping and logs. |

If a branch is empty, first test `(objectClass=inetOrgPerson)` directly against the source, then add `(employeeNumber=*)` and `(mail=*)` one at a time. Avoid broadening a published filter until you understand whether the resulting entries have valid unique keys.

## 11. Completion checklist

- [ ] Source contains three synthetic employees with unique, populated keys.
- [ ] Original schema object uses employeeNumber as its primary key.
- [ ] Synonym uses mail as its primary key and references the original Base Table.
- [ ] Both objects expose the required source attributes.
- [ ] DVX contains two sibling labels and the correct content object under each.
- [ ] Runtime Preview returns three entries per branch.
- [ ] Published naming context is accessible through LDAP.
- [ ] Both base-level lookup tests return the same underlying employee information.
- [ ] All published DNs are unique.

## 12. Cleanup and design considerations

When finished, remove only the dedicated published lab naming context if no longer needed, then remove the lab DVX and ORX if they are not referenced elsewhere. Remove the dedicated employee_source connection and HDAP source store only after confirming they were created solely for this exercise and are no longer referenced. Remove synthetic source entries only if they were created specifically for this exercise. Do not delete shared data sources or existing source suffixes.

For production, select keys based on uniqueness, stability, cardinality and consumer requirements. Email addresses may change or be shared. Restrict published attributes and configure appropriate access controls. A synonym is a metadata reuse mechanism, not a security boundary or a physical database view.

## 13. References and lab notes

- [RadiantOne 7.4 Context Builder Guide – Schema Manager](https://developer.radiantlogic.com/idm/v7.4/context-builder-guide/schema-manager/)
- [RadiantOne 7.4 Context Builder Guide – View Designer](https://developer.radiantlogic.com/idm/v7.4/context-builder-guide/view-designer/)
- [RadiantOne 7.4 Namespace Configuration Guide](https://developer.radiantlogic.com/idm/v7.4/namespace-configuration-guide/)

Menu names and wizard layouts can vary by maintenance release. The configuration values and expected LDAP results are the acceptance criteria. This exercise is an illustrative lab design; it has not been executed against a running RadiantOne instance, and the reference links and exact UI labels have not been independently checked for the installed maintenance release.

---

**End of tutorial**
