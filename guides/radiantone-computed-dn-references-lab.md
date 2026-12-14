# RadiantOne Hands-On Tutorial: Constructing Distinguished Names Using Computed Attributes

**Technical Skills Library | RadiantOne 7.4.x | Version 1.0**

**Audience:** Directory administrators and identity engineers  
**Estimated duration:** 60–90 minutes  
**Difficulty:** Intermediate

## 1. Purpose

Create a computed attribute that contains the published LDAP distinguished name (DN) of another directory entry. Learn to distinguish source DNs from virtual DNs, concatenate strings, and verify references using base-level LDAP searches.

## 2. Fictional business scenario

A facilities directory publishes staff and campus location records. Each staff member has an office code. A directory application needs a navigable reference to the corresponding published site entry, without changing source records.

```text
o=office_source (HDAP)
  ou=Staff (3) / ou=Sites (2)
          |
  office_lookup.orx / office_lookup.dvx
          |
o=office_lookup
  ou=Staff: uid=l01, l02, l03 (officeRef)
  ou=Sites: cn=NORTH, cn=SOUTH
```

## 3. Concepts and prerequisites

A DN identifies an entry in a particular namespace. An RDN identifies it relative to its parent. A computed attribute is evaluated from the current virtual object's data; a string containing a DN is not automatically a validated foreign key. This lab uses simple uppercase office codes that need no DN escaping. `device` represents a site marker in this synthetic directory, not a production facilities schema.

Use an isolated RadiantOne 7.4.x lab, administrative access, Context Builder and an LDAP client. Confirm all names are unused. No external LDAP server, join or cache is required.

| Parameter | Value |
|---|---|
| Source root / data source | `o=office_source` / `office_source` |
| ORX / DVX | `office_lookup.orx` / `office_lookup.dvx` |
| Published root | `o=office_lookup` |
| Computed attribute | `officeRef` |

## 4. Prepare the LDAP source directory

1. In Main Control Panel, open **Directory Namespace** and start the new root naming context wizard.
2. Enter `o=office_source` and select **RadiantOne Directory (HDAP) Store**. Finish and apply the configuration.
3. Verify the store is active. Retain schema checking and verify the object classes and attributes below are supported. If the root already exists from store creation, omit only that root record from the import. Do not reuse a production namespace.
4. Save the following complete synthetic LDIF as `office_source.ldif` (UTF-8 plain text).

```ldif
dn: o=office_source
objectClass: top
objectClass: organization
o: office_source

dn: ou=Staff,o=office_source
objectClass: top
objectClass: organizationalUnit
ou: Staff

dn: ou=Sites,o=office_source
objectClass: top
objectClass: organizationalUnit
ou: Sites

dn: uid=l01,ou=Staff,o=office_source
objectClass: top
objectClass: person
objectClass: organizationalPerson
objectClass: inetOrgPerson
uid: l01
cn: Sam Finch
sn: Finch
physicalDeliveryOfficeName: NORTH

dn: uid=l02,ou=Staff,o=office_source
objectClass: top
objectClass: person
objectClass: organizationalPerson
objectClass: inetOrgPerson
uid: l02
cn: Lee Rowan
sn: Rowan
physicalDeliveryOfficeName: SOUTH

dn: uid=l03,ou=Staff,o=office_source
objectClass: top
objectClass: person
objectClass: organizationalPerson
objectClass: inetOrgPerson
uid: l03
cn: Kit Marsh
sn: Marsh
physicalDeliveryOfficeName: NORTH

dn: cn=NORTH,ou=Sites,o=office_source
objectClass: top
objectClass: device
cn: NORTH
description: North campus

dn: cn=SOUTH,ou=Sites,o=office_source
objectClass: top
objectClass: device
cn: SOUTH
description: South campus
```

5. Connect an LDAP client such as Apache Directory Studio to RadiantOne using an authorized lab write identity. Select **Import > LDIF Import**, choose the file and verify the target connection. Import parent entries before children. Review errors rather than enabling overwrite.
6. Alternatively, from a host with OpenLDAP tools, run the following local-lab example (adjust listener and bind DN):

```bash
ldapadd -x -H ldap://localhost:2389 -D "cn=Directory Manager" -W -f office_source.ldif
```

7. Refresh Directory Browser and expand the source root. Confirm every expected child exists.
8. Open **Settings > Server Backend > LDAP Data Sources**. Create a generic LDAP data source named `office_source` pointing to the local RadiantOne listener (localhost in a single-node lab), with base DN `o=office_source` if requested. Configure an authorized read identity, password and TLS trust settings. Test and save. Verify it can read both the entries and schema metadata.

Use a trusted TLS endpoint for remote connections. The examples use a local default LDAP port and prompt for passwords; never embed credentials in the files. Do not point the source connection at the published view.
## 5. Validate the source

Use One Level searches and request the indicated attributes.

| Base | Filter | Expected |
|---|---|---|
| `ou=Staff,o=office_source` | `(objectClass=inetOrgPerson)` | 3 |
| `ou=Staff,o=office_source` | `(physicalDeliveryOfficeName=NORTH)` | 2 |
| `ou=Sites,o=office_source` | `(objectClass=device)` | 2 |
| `ou=Sites,o=office_source` | `(cn=NORTH)` | 1 |

Verify staff `uid`, `cn`, `physicalDeliveryOfficeName` and site `cn`, `description`. Stop if counts differ.

## 6. Create the ORX schema

1. Launch **Context Builder > Schema Manager > LDAP Schemas**.
2. Start a new LDAP schema extraction, choose `office_source`, and name the schema `office_lookup`.
3. Select the object classes below if the wizard offers a selection. Complete extraction and save `office_lookup.orx`.
4. Expand each object and its Fields. Verify the listed attributes exist. If missing, check source schema and extraction permissions; do not invent attributes in metadata that the source cannot return.
5. Right-click each object and select **Edit Primary Key**. Remove the previous key and select the indicated key as the sole primary key. Apply.
6. Use **Edit RDN** to set the RDN name and identifying value to the indicated key. Save.

| Object | Key | Fields |
|---|---|---|
| `inetOrgPerson` | `uid` | uid, cn, sn, physicalDeliveryOfficeName, objectClass |
| `device` | `cn` | cn, description, objectClass |

The ORX describes metadata; it does not copy records or calculate attributes. No synonym is required in this exercise.
## 7. Build the virtual view

1. Open **Context Builder > View Designer** and create a new view definition named `office_lookup`.
2. Select `office_lookup.orx` as the LDAP schema and save `office_lookup.dvx`.
3. Select the design-time root (typically `dv=office_lookup`). Choose **New Label**, set RDN attribute `ou` and the label value specified below. Use `organizationalUnit` if prompted.
4. Select the label and choose **New Content**, then select the indicated schema object. Repeat from the root for each sibling branch.
5. Select each dynamic content node (not its label). Under **Node Properties > RDN Settings**, verify the RDN name and source value. Under **Attributes**, expose the listed fields. Under **Advanced Settings > Configuration Parameters / Parent DN Settings**, set the source base. Use One Level if configurable. Under **Advanced Settings > LDAP Filter > Assist**, set the indicated filter, preserving any required generated object-class constraint.
| Setting | Staff | Sites |
|---|---|---|
| Label | `ou=Staff` | `ou=Sites` |
| Object | `inetOrgPerson` | `device` |
| RDN | uid | cn |
| Source base | `ou=Staff,o=office_source` | `ou=Sites,o=office_source` |
| Filter | `(objectClass=inetOrgPerson)` | `(objectClass=device)` |
| Attributes | uid, cn, sn, physicalDeliveryOfficeName, objectClass | cn, description, objectClass |

Save and open Runtime Preview. Verify three staff and two sites before adding the computed attribute.

## 8. Define the computed DN attribute

1. Select the Staff content node in View Designer.
2. Open **Node Properties > Object > Define Computed Attributes > Edit**. Add a new attribute named `officeRef`.
3. In the expression field enter the following (if the editor accepts a full assignment, prefix it with `officeRef=`):

```java
"cn=" + firstValue(this.physicalDeliveryOfficeName) + ",ou=Sites,o=office_lookup"
```

4. Apply, ensure `officeRef` is exposed in the output attributes, and save. If your release requires LDAP schema registration, define a single-valued directory string or DN-syntax attribute using your organization's allocated OID and permit it on the output object; do not change standard schema definitions.
5. Refresh Runtime Preview and select `uid=l01`. Expect `officeRef: cn=NORTH,ou=Sites,o=office_lookup`.

`firstValue()` retrieves one value from the current entry. Concatenation adds the target RDN name and the fixed published parent DN. The source office code is single-valued in this lab. The expression does not query the Sites branch or confirm that the target exists.

## 9. Publish the view

1. Save the DVX. In **Directory Namespace**, create a new root naming context `o=office_lookup`.
2. Select **Virtual Tree**, choose the option to use an existing virtual view, and select `office_lookup.dvx`.
3. Finish, save and apply. Refresh Directory Browser and expand the published root. Do not create an HDAP store at this output root.
4. Confirm the published DNs match the expected structure. Runtime Preview may use a design-time root instead of the published root.
## 10. Validate the published references

| Base | Scope | Filter | Expected |
|---|---|---|---|
| `ou=Staff,o=office_lookup` | One | `(objectClass=inetOrgPerson)` | 3 |
| `ou=Sites,o=office_lookup` | One | `(objectClass=device)` | 2 |
| `uid=l01,ou=Staff,o=office_lookup` | Base | `(objectClass=*)` | 1, officeRef NORTH |
| `cn=NORTH,ou=Sites,o=office_lookup` | Base | `(objectClass=*)` | 1 |

Request `uid,physicalDeliveryOfficeName,officeRef` explicitly on staff searches. Expected example:

```ldif
dn: uid=l01,ou=Staff,o=office_lookup
uid: l01
physicalDeliveryOfficeName: NORTH
officeRef: cn=NORTH,ou=Sites,o=office_lookup
```

Copy each returned reference and perform a Base search using `(objectClass=*)`. Expected mappings: l01 → NORTH, l02 → SOUTH, l03 → NORTH. All three references must resolve. Do not compare only the displayed labels; compare actual DNs using LDAP DN semantics.

## 11. Hands-on experiments

- Change l01's source office code to SOUTH using the LDAP client. Refresh and confirm the reference changes; restore NORTH.
- Change it to UNKNOWN. The computed string may still be returned, but the target base search fails. Restore NORTH. This demonstrates that computation is not referential integrity.
- Remove the office code from a test entry and observe the expression's behavior. Restore it. For production, explicitly handle absent or multiple source values; do not publish malformed references. A simple lab filter requiring `(physicalDeliveryOfficeName=*)` can exclude missing values, but also removes those staff entries, so use only if policy permits.

For arbitrary RDN values, use a supported DN escaping function or validated input. RFC 4514 requires escaping special characters such as commas, plus signs, backslashes and leading/trailing spaces as applicable. LDAP filter escaping is different. Avoid hardcoded suffixes in reusable production views unless deployment configuration controls them.

## 12. Troubleshooting

| Symptom | Check |
|---|---|
| No staff or sites | Source base, object class, connection and scope |
| Missing officeRef | Computed attribute editor, source field exposure and output mapping |
| Incorrect suffix | Actual published root and label spelling |
| Reference fails base search | Target RDN, missing site, permissions or escaping |
| Stale reference | Client refresh; if caching was added, cache refresh policy |

## 13. Completion checklist

- [ ] Source contains three staff and two sites.
- [ ] Both virtual branches return expected entries.
- [ ] Every staff entry has the correct officeRef.
- [ ] Every reference resolves through a base search.
- [ ] Source change and invalid-reference experiments completed and restored.

## 14. Cleanup

Remove the published virtual naming context first, then the lab DVX and ORX if no other view uses them. Remove the dedicated LDAP data source and finally the lab HDAP store only after confirming it contains no unrelated data. Never delete shared resources. Keep the LDIF for repeatability.

## References

- [RadiantOne 7.4 Context Builder documentation](https://developer.radiantlogic.com/idm/v7.4/context-builder-guide/)
- [RadiantOne 7.4 Namespace Configuration Guide](https://developer.radiantlogic.com/idm/v7.4/namespace-configuration-guide/)
- [RFC 4514: LDAP Distinguished Names](https://www.rfc-editor.org/rfc/rfc4514)
- [RFC 4515: LDAP Search Filters](https://www.rfc-editor.org/rfc/rfc4515)

**Lab status:** Configuration walkthrough; not runtime-tested. UI labels and available mapping controls may vary by maintenance release. Validate each checkpoint before proceeding.
