# RadiantOne Hands-On Tutorial: One-to-Many LDAP Joins and Multi-Valued Attributes

**Technical Skills Library | RadiantOne 7.4.x | Version 1.0**

**Audience:** Directory administrators and identity engineers  
**Estimated duration:** 75–120 minutes  
**Difficulty:** Intermediate to advanced

## 1. Purpose

Use a regular LDAP join to enrich a primary virtual object with values from multiple secondary entries. Configure a LEFT join, a parameterized LDAP filter, a secondary search scope, attribute mapping and a result limit. Validate zero, one and multiple matches without duplicating primary entries.

## 2. Fictional business scenario

An equipment inventory records which staff member is assigned each device. A directory application needs a list of equipment serial numbers on each staff entry. Staff with no equipment must remain visible.

```text
HDAP o=equipment_source
  ou=Personnel (3)       ou=Inventory (5)
          |                      |
          +-- equipment_lookup --+
              regular LEFT join
              employeeNumber -> description
                        |
              o=equipment_lookup
                ou=Staff (3 entries)
                  assignedAssets (0, 1 or 3 values)
```

## 3. Concepts and prerequisites

A regular join uses the current primary entry's attribute value to search a secondary LDAP source. The secondary search can return multiple entries. Selected attributes can be merged onto the primary entry; the expected output is a multi-valued LDAP attribute, not multiple primary DNs. LEFT join retains a primary entry with no matches; an INNER join normally excludes it.

Use an isolated RadiantOne 7.4.x lab, administrative access, Context Builder and an LDAP client. No external server, synonym or persistent cache is needed. For this exercise only, the device `description` stores its assigned employee number and `ou` stores equipment category; production should use purpose-specific attributes. `serialNumber` is the returned asset identifier.

| Parameter | Value |
|---|---|
| HDAP root / source connection | `o=equipment_source` / `equipment_source` |
| ORX / DVX | `equipment_lookup.orx` / `equipment_lookup.dvx` |
| Published root | `o=equipment_lookup` |
| Join profile | `AssignedEquipment` |
| Output attribute | `assignedAssets` |

## 4. Prepare the LDAP source directory

1. In Main Control Panel, open **Directory Namespace** and start the new root naming context wizard.
2. Enter `o=equipment_source` and select **RadiantOne Directory (HDAP) Store**. Finish and apply the configuration.
3. Verify the store is active. Retain schema checking and verify the object classes and attributes below are supported. If the root already exists from store creation, omit only that root record from the import. Do not reuse a production namespace.
4. Save the following complete synthetic LDIF as `equipment_source.ldif` (UTF-8 plain text).

```ldif
dn: o=equipment_source
objectClass: top
objectClass: organization
o: equipment_source

dn: ou=Personnel,o=equipment_source
objectClass: top
objectClass: organizationalUnit
ou: Personnel

dn: ou=Inventory,o=equipment_source
objectClass: top
objectClass: organizationalUnit
ou: Inventory

dn: uid=e01,ou=Personnel,o=equipment_source
objectClass: top
objectClass: person
objectClass: organizationalPerson
objectClass: inetOrgPerson
uid: e01
cn: Noel Birch
sn: Birch
employeeNumber: E701

dn: uid=e02,ou=Personnel,o=equipment_source
objectClass: top
objectClass: person
objectClass: organizationalPerson
objectClass: inetOrgPerson
uid: e02
cn: Sky Vale
sn: Vale
employeeNumber: E702

dn: uid=e03,ou=Personnel,o=equipment_source
objectClass: top
objectClass: person
objectClass: organizationalPerson
objectClass: inetOrgPerson
uid: e03
cn: Ren Moss
sn: Moss
employeeNumber: E703

dn: cn=EQ-101,ou=Inventory,o=equipment_source
objectClass: top
objectClass: device
cn: EQ-101
serialNumber: EQ-101
description: E701
ou: Laptop

dn: cn=EQ-102,ou=Inventory,o=equipment_source
objectClass: top
objectClass: device
cn: EQ-102
serialNumber: EQ-102
description: E701
ou: Monitor

dn: cn=EQ-103,ou=Inventory,o=equipment_source
objectClass: top
objectClass: device
cn: EQ-103
serialNumber: EQ-103
description: E701
ou: Tablet

dn: cn=EQ-104,ou=Inventory,o=equipment_source
objectClass: top
objectClass: device
cn: EQ-104
serialNumber: EQ-104
description: E702
ou: Laptop

dn: cn=EQ-105,ou=Inventory,o=equipment_source
objectClass: top
objectClass: device
cn: EQ-105
serialNumber: EQ-105
description: E999
ou: Unmatched device
```

5. Connect an LDAP client such as Apache Directory Studio to RadiantOne using an authorized lab write identity. Select **Import > LDIF Import**, choose the file and verify the target connection. Import parent entries before children. Review errors rather than enabling overwrite.
6. Alternatively, from a host with OpenLDAP tools, run the following local-lab example (adjust listener and bind DN):

```bash
ldapadd -x -H ldap://localhost:2389 -D "cn=Directory Manager" -W -f equipment_source.ldif
```

7. Refresh Directory Browser and expand the source root. Confirm every expected child exists.
8. Open **Settings > Server Backend > LDAP Data Sources**. Create a generic LDAP data source named `equipment_source` pointing to the local RadiantOne listener (localhost in a single-node lab), with base DN `o=equipment_source` if requested. Configure an authorized read identity, password and TLS trust settings. Test and save. Verify it can read both the entries and schema metadata.

Use a trusted TLS endpoint for remote connections. The examples use a local default LDAP port and prompt for passwords; never embed credentials in the files. Do not point the source connection at the published view.
## 5. Validate the source and join keys

Use One Level scope in your LDAP client. Verify primary `employeeNumber` is present and unique, and each inventory entry has a unique `serialNumber`.

| Base | Filter | Expected |
|---|---|---|
| `ou=Personnel,o=equipment_source` | `(objectClass=inetOrgPerson)` | 3 |
| `ou=Inventory,o=equipment_source` | `(objectClass=device)` | 5 |
| `ou=Inventory,o=equipment_source` | `(description=E701)` | 3 |
| `ou=Inventory,o=equipment_source` | `(description=E702)` | 1 |
| `ou=Inventory,o=equipment_source` | `(description=E703)` | 0 |
| `ou=Inventory,o=equipment_source` | `(description=E999)` | 1 |

E999 intentionally has no primary record. Stop if results differ. The matching field is not a unique key on inventory: several devices can share an owner.

## 6. Create the ORX schema

1. Launch **Context Builder > Schema Manager > LDAP Schemas**.
2. Start a new LDAP schema extraction, choose `equipment_source`, and name the schema `equipment_lookup`.
3. Select the object classes below if the wizard offers a selection. Complete extraction and save `equipment_lookup.orx`. (PRO TIP: If you are using Context Builder, sort the list by modified to bring the .orx file that you just created to the top).
4. Expand each object and its Fields. Verify the listed attributes exist. If missing, check source schema and extraction permissions; do not invent attributes in metadata that the source cannot return.
5. Right-click each object and select **Edit Primary Key**. Remove the previous key and select the indicated key as the sole primary key. Apply.
6. Use **Edit RDN** to set the RDN name and identifying value to the indicated key. Save.

| Object | Key | Fields |
|---|---|---|
| `inetOrgPerson` | `uid` | uid, cn, sn, employeeNumber, objectClass |
| `device` | `cn` | cn, serialNumber, description, objectClass |

The ORX describes metadata; it does not copy records or calculate attributes. No synonym is required in this exercise.
## 7. Build the primary virtual view

1. Open **Context Builder > View Designer** and create a new view definition named `equipment_lookup`.
2. Select `equipment_lookup.orx` as the LDAP schema and save `equipment_lookup.dvx`.
3. For this exercise create only one branch, `ou=Staff`, using `inetOrgPerson`. Set RDN name and value to `uid`; source base `ou=Personnel,o=equipment_source`; filter `(objectClass=inetOrgPerson)`; expose `uid`, `cn`, `sn`, `employeeNumber`, `objectClass`. Select the design-time root (typically `dv=equipment_lookup`). Choose **New Label**, set RDN attribute `ou` and the label value specified below. Use `organizationalUnit` if prompted.
4. Select the label and choose **New Content**, then select the indicated schema object. Repeat from the root for each sibling branch.
5. Select each dynamic content node (not its label). Under **Node Properties > RDN Settings**, verify the RDN name and source value. Under **Attributes**, expose the listed fields. Under **Advanced Settings > Configuration Parameters / Parent DN Settings**, set the source base. Use One Level if configurable. Under **Advanced Settings > LDAP Filter > Assist**, set the indicated filter, preserving any required generated object-class constraint. Note that the LDAP Filter is case-sensitive.


Save and use Runtime Preview. Expect three entries: e01, e02, e03. Verify their employee numbers E701, E702 and E703 respectively. The inventory is queried directly through the source connection; no secondary virtual branch is necessary.

## 8. Configure the regular join

### 8.1 Create the profile

1. Select the Staff content node (not the label).
2. Open **Node Properties > Object > Join Profiles** and click **New**. Choose **Regular Join** and continue.
3. Choose an LDAP secondary source and select `equipment_source`. If the wizard asks for schema/object, select the device metadata from `equipment_lookup.orx`. Use the LDAP source option rather than a recursive reference to the primary view.
4. Set the secondary base DN to `ou=Inventory,o=equipment_source` and scope to One Level.
5. Configure the LDAP join condition in the filter/condition editor:

```ldap
(&(objectClass=device)(description=@[employeeNumber:varchar]))
```

The placeholder references the primary `employeeNumber` attribute, not the secondary attribute. If the wizard generates the object-class constraint separately, enter the equality condition `(description=@[employeeNumber:varchar])` and preserve the generated constraint. Use the wizard's attribute substitution selector if available.

For e01 the effective secondary filter is:

```ldap
(&(objectClass=device)(description=E701))
```

6. Select LEFT join behavior. Set the profile name to `AssignedEquipment` and finish. Enable/activate the profile if necessary.

### 8.2 Select and map the returned attribute

1. In the secondary attribute selection page (or edit the saved join profile), select only `serialNumber`.
2. Use the joined-attribute alias/output-name control to map `serialNumber` to `assignedAssets`. If the editor exposes a mapping list, set source `serialNumber`, destination `assignedAssets` and retain all values. Do not map it to a primary field or use `firstValue()`.
3. Verify the output attribute is exposed in the primary content node. If schema registration is required, register `assignedAssets` as a multi-valued string attribute using an allocated OID and appropriate output object class. Do not mark it SINGLE-VALUE.
4. If the alias control is unavailable in your release, first validate the join using the original `serialNumber` output name. Then use the supported attribute mapping/alias editor to rename it and retest cardinality. Do not assume a scalar computed expression will preserve the list.

### 8.3 Configure limits and review

Set the secondary search size limit to 20 for this small lab, if configurable. This is above the maximum expected three matches. Do not enable reverse joins. Save and apply.

| Property | Expected setting |
|---|---|
| Profile | AssignedEquipment, active |
| Type | Regular / LEFT |
| Secondary source | equipment_source |
| Base / scope | ou=Inventory,o=equipment_source / One Level |
| Condition | `(description=@[employeeNumber:varchar])` plus device constraint |
| Returned attribute / alias | serialNumber / assignedAssets |
| Size limit | 20 |
| Reverse join | None |

The effective configuration is the acceptance criterion; wizard labels and the order of screens may differ. A result limit can cause incomplete aggregation or a size-limit error, depending on runtime behavior. Never assume a partial list is complete.

## 9. Preview and publish

Refresh Runtime Preview and inspect e01, e02 and e03. Request `assignedAssets` explicitly if the browser supports attribute selection. Verify the counts below before publishing. If the join is missing, inspect the saved profile and verify that the secondary query works with the same bind identity.

1. Save the DVX. In **Directory Namespace**, create a new root naming context `o=equipment_lookup`.
2. Select **Virtual Tree**, choose the option to use an existing virtual view, and select `equipment_lookup.dvx`.
3. Finish, save and apply. Refresh Directory Browser and expand the published root. Do not create an HDAP store at this output root.
4. Confirm the published DNs match the expected structure. Runtime Preview may use a design-time root instead of the published root.
## 10. Validate the joined results

Use base `ou=Staff,o=equipment_lookup`, One Level scope, filter `(objectClass=inetOrgPerson)`, requesting `uid,employeeNumber,assignedAssets`. Expect exactly three entries.

| Primary | Expected values (unordered) |
|---|---|
| e01 | EQ-101, EQ-102, EQ-103 |
| e02 | EQ-104 |
| e03 | No assignedAssets values; entry remains visible |

Example local LDAP search:

```bash
ldapsearch -LLL -x -H ldap://localhost:2389 -D "cn=Directory Manager" -W \
  -b "ou=Staff,o=equipment_lookup" -s one \
  '(employeeNumber=E701)' uid employeeNumber assignedAssets
```

Expected result (attribute order is not significant):

```ldif
dn: uid=e01,ou=Staff,o=equipment_lookup
uid: e01
employeeNumber: E701
assignedAssets: EQ-101
assignedAssets: EQ-102
assignedAssets: EQ-103
```

A multi-valued attribute contains separate LDAP values, not a comma-delimited string. E999's EQ-105 must not appear on any staff entry. Reconcile the four matched inventory entries against the four returned values, and report the unmatched inventory entry separately.

## 11. Hands-on experiments

### Reassign a device

Modify the source `description` of `cn=EQ-103,ou=Inventory,o=equipment_source` from E701 to E703. Refresh and repeat the searches. Expected counts: e01=2, e02=1, e03=1. Restore E701 and verify the baseline.

### Compare LEFT and INNER joins

In this isolated lab, temporarily change join behavior to INNER, save and query all staff. The expected semantic result is two matched primary entries; verify actual release behavior. Restore LEFT and confirm all three return.

### Test result limits

Temporarily set the join size limit to 2 and query e01. Record whether the runtime returns a truncated list or an error. Restore 20 and confirm all three values return. Never use a reduced limit as a production optimization without testing completeness.

### Optional extension: return DN references

If a consumer needs navigable LDAP references rather than serial numbers, a secondary virtual view can expose a computed DN attribute and the same join can return that attribute instead. First verify each secondary reference resolves, then target that published secondary branch and map the returned attribute to a multi-valued output. Keep the secondary view independent of the primary view; do not introduce an outbound join back to the primary. This extension is conceptual, not required for the lab.

## 12. Troubleshooting and operational considerations

| Symptom | Check |
|---|---|
| No primary entries | Primary source base, filter, RDN and connection; disable join temporarily to isolate |
| No joined values | Secondary base/scope, bind permissions, substitution name and actual employee number |
| Only one value | Join limit, alias mapping, single-valued schema or scalar expression |
| Primary with no matches disappears | LEFT behavior and primary filter |
| Unexpected extra values | Nonunique primary key or overly broad secondary filter |
| Slow or hanging searches | Secondary query latency, indexes, concurrent internal searches and circular dependencies |

Use access logs to compare primary and secondary searches and server logs for join errors. Avoid leaving debug logging enabled. Index the secondary matching attribute for larger datasets, and test realistic cardinality and concurrency. This dynamic lab does not establish persistent cache change propagation or production scalability. Filter substitutions should use supported escaping for arbitrary input; the synthetic employee numbers contain only safe alphanumeric characters.

## 13. Completion checklist

- [ ] Three primary and five secondary source entries validated.
- [ ] Three unique primary DNs published.
- [ ] LEFT join retains the zero-match entry.
- [ ] e01 returns three separate values; e02 returns one.
- [ ] Unmatched inventory record is not attached to any staff entry.
- [ ] Reassignment and limit tests completed; baseline restored.
- [ ] No reverse or recursive join configured.

## 14. Cleanup

Remove the published naming context, then remove the lab DVX and ORX if unused. Remove the dedicated source connection and finally the dedicated HDAP store after confirming no other lab depends on it. Do not delete shared resources. Retain the synthetic LDIF for repeatability.

## References

- [RadiantOne 7.4 Context Builder documentation](https://developer.radiantlogic.com/idm/v7.4/context-builder-guide/)
- [RadiantOne 7.4 Namespace Configuration Guide](https://developer.radiantlogic.com/idm/v7.4/namespace-configuration-guide/)
- [RFC 4514: LDAP Distinguished Names](https://www.rfc-editor.org/rfc/rfc4514)
- [RFC 4515: LDAP Search Filters](https://www.rfc-editor.org/rfc/rfc4515)

**Lab status:** Configuration walkthrough; not runtime-tested. UI labels and available mapping controls may vary by maintenance release. Validate each checkpoint before proceeding.
