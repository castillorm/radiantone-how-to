# RadiantOne Hands-On Tutorial: Filtering Virtual Directory Content Using LDAP Filters

**Technical Skills Library | RadiantOne 7.4.x | Version 1.0**

**Audience:** Directory administrators and identity engineers  
**Estimated duration:** 60–90 minutes, including source preparation  
**Difficulty:** Intermediate

## 1. Purpose

Learn how to configure LDAP filters on virtual view content nodes so that different branches expose different subsets of a common source directory. This standalone exercise requires no external LDAP server or previous lab.

### Learning objectives

- Create and populate an LDAP-accessible HDAP source.
- Use equality, presence, substring, AND, OR and NOT filters.
- Configure independent filters on content nodes in View Designer.
- Validate source searches before publishing a virtual view.
- Diagnose empty branches and overlapping populations.

## 2. Fictional business scenario

A fictional workforce directory contains permanent staff and contractors, some of whom are inactive. An internal directory application needs three distinct browsing categories: active employees, active contractors and inactive personnel. The source records must remain unchanged.

```text
HDAP: o=workforce_source
  ou=Personnel (10 records)
          |
  workforce_source (LDAP data source)
          |
  workforce_filter.orx (inetOrgPerson, key: uid)
          |
  workforce_filter.dvx
          |
  o=workforce_filter
    +-- ou=Employees   (5)
    +-- ou=Contractors (3)
    +-- ou=Inactive    (2)
```

## 3. Technical concepts

A content node retrieves entries from a source. Its configured LDAP filter restricts the population eligible to appear in that node. A label provides a static parent DN; it does not select records. A client search filter further restricts the published population and should not be able to broaden it beyond the content node selection.

| Filter | Meaning |
|---|---|
| `(employeeType=PERMANENT)` | Equality |
| `(employeeType=*)` | Presence |
| `(uid=w0*)` | Substring (prefix) |
| `(&(employeeType=PERMANENT)(description=ACTIVE))` | Both conditions |
| `(|(employeeType=PERMANENT)(employeeType=CONTRACTOR))` | Either condition |
| `(!(description=INACTIVE))` | Not matching inactive |

LDAP filters use prefix notation: operators precede their operands. Attribute matching depends on schema matching rules; do not assume every attribute is case-sensitive or case-insensitive. Escape literal filter characters `*`, `(`, `)`, backslash and NUL using RFC 4515 escapes (`\2a`, `\28`, `\29`, `\5c`, `\00`). DN escaping is a different operation.

**Important:** Filtering is not an authorization boundary. Configure access controls separately. A NOT filter may include entries with a missing attribute; use explicit positive status criteria when defining active populations. Filters do not enforce uniqueness or change source records.

## 4. Prerequisites and configuration worksheet

Use a nonproduction RadiantOne 7.4.x instance with administrative access to Directory Namespace, Context Builder and LDAP data source configuration. Use Directory Browser and an LDAP client such as Apache Directory Studio. Confirm that the following names are unused; otherwise choose unique alternatives and substitute them throughout.

| Parameter | Lab value |
|---|---|
| HDAP root | `o=workforce_source` |
| Source search base | `ou=Personnel,o=workforce_source` |
| LDAP data source | `workforce_source` |
| Object class | `inetOrgPerson` |
| Primary key / RDN | `uid` |
| ORX | `workforce_filter.orx` |
| DVX | `workforce_filter.dvx` |
| Published root | `o=workforce_filter` |

No synonym, computed attribute, join or persistent cache is required. For this lab only, `description` stores the status ACTIVE or INACTIVE and `employeeType` stores the employment category. In a real directory, use authoritative status and classification attributes instead.

## 5. Create the LDAP workforce directory

### 5.1 Create the HDAP store

1. Sign in to Main Control Panel and open **Directory Namespace**.
2. Start the new root naming context wizard and enter `o=workforce_source`.
3. Select **RadiantOne Directory (HDAP) Store**, complete the wizard and save/apply.
4. Verify that the store is active. Retain schema checking; confirm support for organization, organizationalUnit, inetOrgPerson and the attributes used below.
5. In Directory Browser, check whether the root entry already exists. Do not import a duplicate root. Default indexes are adequate for this small lab.

### 5.2 Prepare synthetic records

| UID | Name | Type | Status | Department |
|---|---|---|---|---|
| w01 | Avery Reed | PERMANENT | ACTIVE | Operations |
| w02 | Morgan Ellis | PERMANENT | ACTIVE | Finance |
| w03 | Casey Lane | PERMANENT | ACTIVE | Operations |
| w04 | Jordan Bell | PERMANENT | ACTIVE | Engineering |
| w05 | Taylor Quinn | PERMANENT | ACTIVE | Finance |
| w06 | Riley Park | CONTRACTOR | ACTIVE | Engineering |
| w07 | Jamie West | CONTRACTOR | ACTIVE | Operations |
| w08 | Drew Stone | CONTRACTOR | ACTIVE | Finance |
| w09 | Robin Hale | PERMANENT | INACTIVE | Operations |
| w10 | Alex Gray | CONTRACTOR | INACTIVE | Engineering |

Save the following complete LDIF as `workforce_source.ldif`. Remove the root or Personnel record only if that exact entry already exists in your dedicated lab store. No credentials or real personnel data are included.

```ldif
dn: o=workforce_source
objectClass: top
objectClass: organization
o: workforce_source

dn: ou=Personnel,o=workforce_source
objectClass: top
objectClass: organizationalUnit
ou: Personnel

dn: uid=w01,ou=Personnel,o=workforce_source
objectClass: top
objectClass: person
objectClass: organizationalPerson
objectClass: inetOrgPerson
uid: w01
cn: Avery Reed
sn: Reed
givenName: Avery
employeeType: PERMANENT
description: ACTIVE
ou: Operations

dn: uid=w02,ou=Personnel,o=workforce_source
objectClass: top
objectClass: person
objectClass: organizationalPerson
objectClass: inetOrgPerson
uid: w02
cn: Morgan Ellis
sn: Ellis
givenName: Morgan
employeeType: PERMANENT
description: ACTIVE
ou: Finance

dn: uid=w03,ou=Personnel,o=workforce_source
objectClass: top
objectClass: person
objectClass: organizationalPerson
objectClass: inetOrgPerson
uid: w03
cn: Casey Lane
sn: Lane
givenName: Casey
employeeType: PERMANENT
description: ACTIVE
ou: Operations

dn: uid=w04,ou=Personnel,o=workforce_source
objectClass: top
objectClass: person
objectClass: organizationalPerson
objectClass: inetOrgPerson
uid: w04
cn: Jordan Bell
sn: Bell
givenName: Jordan
employeeType: PERMANENT
description: ACTIVE
ou: Engineering

dn: uid=w05,ou=Personnel,o=workforce_source
objectClass: top
objectClass: person
objectClass: organizationalPerson
objectClass: inetOrgPerson
uid: w05
cn: Taylor Quinn
sn: Quinn
givenName: Taylor
employeeType: PERMANENT
description: ACTIVE
ou: Finance

dn: uid=w06,ou=Personnel,o=workforce_source
objectClass: top
objectClass: person
objectClass: organizationalPerson
objectClass: inetOrgPerson
uid: w06
cn: Riley Park
sn: Park
givenName: Riley
employeeType: CONTRACTOR
description: ACTIVE
ou: Engineering

dn: uid=w07,ou=Personnel,o=workforce_source
objectClass: top
objectClass: person
objectClass: organizationalPerson
objectClass: inetOrgPerson
uid: w07
cn: Jamie West
sn: West
givenName: Jamie
employeeType: CONTRACTOR
description: ACTIVE
ou: Operations

dn: uid=w08,ou=Personnel,o=workforce_source
objectClass: top
objectClass: person
objectClass: organizationalPerson
objectClass: inetOrgPerson
uid: w08
cn: Drew Stone
sn: Stone
givenName: Drew
employeeType: CONTRACTOR
description: ACTIVE
ou: Finance

dn: uid=w09,ou=Personnel,o=workforce_source
objectClass: top
objectClass: person
objectClass: organizationalPerson
objectClass: inetOrgPerson
uid: w09
cn: Robin Hale
sn: Hale
givenName: Robin
employeeType: PERMANENT
description: INACTIVE
ou: Operations

dn: uid=w10,ou=Personnel,o=workforce_source
objectClass: top
objectClass: person
objectClass: organizationalPerson
objectClass: inetOrgPerson
uid: w10
cn: Alex Gray
sn: Gray
givenName: Alex
employeeType: CONTRACTOR
description: INACTIVE
ou: Engineering
```

### 5.3 Import the LDIF

1. Connect Apache Directory Studio to the configured RadiantOne LDAP/LDAPS endpoint using an authorized lab write account.
2. Select the connection and use **Import > LDIF Import**; select the file and confirm the target connection.
3. Import in parent-before-child order. Inspect errors rather than enabling overwrite.
4. Refresh Directory Browser and verify ten children under `ou=Personnel,o=workforce_source`.

Alternatively, with OpenLDAP utilities on the RadiantOne host (verify the local port and bind DN):

```bash
ldapadd -x -H ldap://localhost:2389 -D "cn=Directory Manager" -W -f workforce_source.ldif
```

Use a trusted TLS endpoint for remote connections. `-W` prompts for the password.

### 5.4 Configure the source connection

1. In Main Control Panel open **Settings > Server Backend > LDAP Data Sources**.
2. Add a generic LDAP data source named `workforce_source`.
3. Set the host to localhost for a single-node local lab, or an approved reachable endpoint; use the configured LDAP/LDAPS port (2389 is a common LDAP default).
4. Set the base DN to `o=workforce_source`. Supply an authorized read identity and password securely. Match TLS and trust settings to the listener.
5. Test the connection and save. Verify the identity can read the source records and LDAP schema metadata.

Do not point this connection at the published virtual root. That would introduce a circular dependency.

## 6. Validate source filters before building the view

In your LDAP client, use base `ou=Personnel,o=workforce_source`, scope One Level, and request `uid,cn,employeeType,description,ou`. Run each filter independently.

| Filter | Expected count |
|---|---:|
| `(objectClass=inetOrgPerson)` | 10 |
| `(employeeType=*)` | 10 |
| `(uid=w0*)` | 9 |
| `(employeeType=PERMANENT)` | 6 |
| `(employeeType=CONTRACTOR)` | 4 |
| `(description=ACTIVE)` | 8 |
| `(description=INACTIVE)` | 2 |
| `(|(ou=Finance)(ou=Engineering))` | 6 |
| `(&(description=*)(!(description=INACTIVE)))` | 8 |
| `(&(objectClass=inetOrgPerson)(employeeType=PERMANENT)(description=ACTIVE))` | 5 |
| `(&(objectClass=inetOrgPerson)(employeeType=CONTRACTOR)(description=ACTIVE))` | 3 |
| `(&(objectClass=inetOrgPerson)(description=INACTIVE))` | 2 |

Example command (local lab):

```bash
ldapsearch -LLL -x -H ldap://localhost:2389 -D "cn=Directory Manager" -W \
  -b "ou=Personnel,o=workforce_source" -s one \
  '(&(objectClass=inetOrgPerson)(employeeType=PERMANENT)(description=ACTIVE))' \
  uid cn employeeType description
```

The shell example uses POSIX continuation syntax. On Windows use one line or the LDAP client's search dialog. Stop here if the source counts are incorrect.

## 7. Create the ORX schema

1. Launch **Context Builder > Schema Manager > LDAP Schemas**.
2. Start a new LDAP schema extraction, select `workforce_source`, and name the schema `workforce_filter`.
3. Select `inetOrgPerson` if the wizard allows object selection. Complete extraction and save `workforce_filter.orx`.
4. Expand the object and its Fields. Verify `uid`, `cn`, `sn`, `givenName`, `employeeType`, `description` and `ou` are available. If missing, verify the source schema and extraction permissions before proceeding.
5. Right-click the object and select **Edit Primary Key**. Remove the existing key if necessary and select `uid` as the sole primary key. Apply.
6. Review **Edit RDN** and set the RDN name to `uid` with `uid` as its identifying value. Save.

All ten UIDs are unique and populated. The same logical schema object is used for all three content nodes; no synonym is necessary because all branches use the same key.

## 8. Create the DVX and configure content filters

### 8.1 Create the view

1. Open **Context Builder > View Designer** and start a new view definition.
2. Name it `workforce_filter` and select `workforce_filter.orx` as the LDAP schema.
3. Save `workforce_filter.dvx`. Select the design-time root (typically `dv=workforce_filter`).

### 8.2 Create and test the Employees branch

1. Select the root and choose **New Label**. Set the RDN to `ou=Employees` (organizationalUnit if prompted).
2. Select that label and choose **New Content**. Select `inetOrgPerson`.
3. Select the dynamic content node, not the label. In **Node Properties > RDN Settings**, verify the RDN name and value are both `uid`.
4. In **Attributes**, expose `objectClass`, `uid`, `cn`, `sn`, `givenName`, `employeeType`, `description` and `ou`.
5. In **Advanced Settings > Configuration Parameters / Parent DN Settings**, set the source starting point to `ou=Personnel,o=workforce_source`. Use One Level if configurable. Confirm the source is `workforce_source`.
6. In **Advanced Settings > LDAP Filter > Assist** (or the equivalent filter editor), enter the following filter as a single line. If the editor already supplies an object-class constraint, preserve it and add the category and status conditions rather than replacing required generated constraints.

```ldap
(&(objectClass=inetOrgPerson)(employeeType=PERMANENT)(description=ACTIVE))
```

7. Apply the filter, save the view, open **Runtime Preview**, refresh and expand Employees. Expect `uid=w01` through `uid=w05` only.

### 8.3 Create the Contractors branch

1. Return to the design tree and select the root, not Employees.
2. Create label `ou=Contractors` and add an `inetOrgPerson` content node beneath it.
3. Repeat the RDN, attributes, source base and scope settings from Employees.
4. Set this node's LDAP filter to:

```ldap
(&(objectClass=inetOrgPerson)(employeeType=CONTRACTOR)(description=ACTIVE))
```

5. Save and refresh Runtime Preview. Expect `uid=w06`, `uid=w07` and `uid=w08` only.

### 8.4 Create the Inactive branch

1. Select the root and create label `ou=Inactive`.
2. Add an `inetOrgPerson` content node and repeat the common settings.
3. Set the LDAP filter to:

```ldap
(&(objectClass=inetOrgPerson)(description=INACTIVE))
```

4. Save and refresh Runtime Preview. Expect `uid=w09` and `uid=w10` only.

The design tree should have three sibling labels, each with one dynamic content node. Preview may show a design-time suffix; the published suffix is established in the next section.

## 9. Publish the virtual view

1. In Main Control Panel > Directory Namespace, create a new root naming context `o=workforce_filter`.
2. Select Virtual Tree and the option to use an existing DVX. Select `workforce_filter.dvx`.
3. Complete the wizard, save/apply and refresh Directory Browser.
4. Confirm the following structure:

```text
o=workforce_filter
  ou=Employees
    uid=w01
    uid=w02
    uid=w03
    uid=w04
    uid=w05
  ou=Contractors
    uid=w06
    uid=w07
    uid=w08
  ou=Inactive
    uid=w09
    uid=w10
```

## 10. Validate published results

Use One Level scope for branch searches and request `uid,employeeType,description`. Run these checks using an authorized LDAP reader.

| Base DN | Filter | Expected |
|---|---|---|
| `ou=Employees,o=workforce_filter` | `(objectClass=inetOrgPerson)` | 5 |
| `ou=Contractors,o=workforce_filter` | `(objectClass=inetOrgPerson)` | 3 |
| `ou=Inactive,o=workforce_filter` | `(objectClass=inetOrgPerson)` | 2 |
| `ou=Employees,o=workforce_filter` | `(employeeType=CONTRACTOR)` | 0 |
| `ou=Contractors,o=workforce_filter` | `(description=INACTIVE)` | 0 |
| `ou=Inactive,o=workforce_filter` | `(description=ACTIVE)` | 0 |
| `ou=Employees,o=workforce_filter` | `(ou=Finance)` | 2 |

Also search `o=workforce_filter` with Subtree scope and `(objectClass=inetOrgPerson)`; expect ten entries. Compare the UID sets with the source: their union must contain all ten UIDs and their pairwise intersections must be empty. Counts alone cannot prove this.

Perform a Base scope search on `uid=w01,ou=Employees,o=workforce_filter` with `(objectClass=*)`; expect one entry. The source DN remains `uid=w01,ou=Personnel,o=workforce_source`.

## 11. Hands-on experiments

### 11.1 Diagnose an empty branch

Temporarily replace the Employees filter with `(&(objectClass=inetOrgPerson)(employeeType=PERMANENT)(description=UNKNOWN))`. Save/apply and refresh preview. Expect zero entries. Test the object class, type and status conditions separately against the source to identify the failing condition. Restore the original filter and verify five entries.

### 11.2 Demonstrate overlapping populations

Temporarily remove the ACTIVE condition from the Employees filter. Expect six entries, including w09, which also appears in Inactive. Restore the original filter. This demonstrates that separate branches do not automatically enforce mutually exclusive membership.

### 11.3 Test a source change

In the HDAP source only, modify w01's description from ACTIVE to INACTIVE using Directory Browser or an LDAP modify operation. Refresh the published view. With no persistent cache, the expected populations are 4 Employees, 3 Contractors and 3 Inactive; w01 should now appear under Inactive. Restore ACTIVE and verify 5/3/2 again. If results remain stale, check any enabled caching and refresh behavior before drawing conclusions.

## 12. Troubleshooting

| Symptom | Check / corrective action |
|---|---|
| All branches empty | Test source connection, permissions, source base and scope. |
| One branch empty | Run its exact filter against the source; add conditions one at a time. |
| Label exists but no entries | Verify a dynamic content node is beneath the label. |
| Unexpected entries | Check parentheses, OR vs AND, missing attributes and effective node filter. |
| Duplicate or missing DNs | Verify UID uniqueness, primary key and RDN mapping. |
| Source search works but preview fails | Compare node source settings, attribute metadata and bind permissions; inspect server/access logs. |
| Preview works but published view differs | Save/apply DVX changes, verify mounted file and refresh the browser. |
| Import rejects attributes | Check LDAP schema support; do not disable validation merely to hide an error. |

For diagnosis, temporarily simplify the filter to `(objectClass=inetOrgPerson)` on the affected node, then reintroduce conditions. Restore the intended filter before finishing. Review the RadiantOne server and access logs for effective search base, scope, filter and LDAP result codes. Avoid leaving debug logging enabled.

## 13. Completion checklist

- [ ] HDAP source contains exactly ten synthetic personnel entries.
- [ ] LDAP data source connects and source filters return expected counts.
- [ ] ORX uses uid as its primary key.
- [ ] DVX contains three independent filtered content nodes.
- [ ] Runtime Preview and published searches return 5/3/2 entries.
- [ ] UID sets are disjoint and cover the source population.
- [ ] Client filters cannot broaden the configured branch populations.
- [ ] Temporary filter and source changes have been restored.

## 14. Cleanup

If the lab is no longer needed, remove the published `o=workforce_filter` naming context first, then remove the lab DVX and ORX if no other views reference them. Remove the dedicated `workforce_source` data source and finally the `o=workforce_source` HDAP store only after confirming it contains solely disposable lab data. Export any configuration you want to retain. Do not remove shared resources or existing naming contexts.

## 15. References and implementation notes

- [RadiantOne 7.4 Context Builder Guide – Schema Manager](https://developer.radiantlogic.com/idm/v7.4/context-builder-guide/schema-manager/)
- [RadiantOne 7.4 Context Builder Guide – View Designer](https://developer.radiantlogic.com/idm/v7.4/context-builder-guide/view-designer/)
- [RadiantOne 7.4 Namespace Configuration Guide](https://developer.radiantlogic.com/idm/v7.4/namespace-configuration-guide/)
- [RFC 4515 – LDAP Search Filter String Representation](https://www.rfc-editor.org/rfc/rfc4515)

The data and expected results are synthetic. Menu labels may differ by maintenance release. This procedure has not been runtime-tested; validate it in a nonproduction instance before adapting it to other environments.
