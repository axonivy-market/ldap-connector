# Active Directory Connector

**Active Directory (AD)** ist ein von Microsoft für Windows-Domänennetzwerke
entwickelter Verzeichnisdienst, der eine zentralisierte Verwaltung und
Authentifizierung von Benutzern, Computern und anderen Ressourcen innerhalb des
Netzwerks ermöglicht. Er verwendet das **Lightweight Directory Access Protocol
(LDAP)** als zugrunde liegendes Protokoll, um Verzeichnisinformationen
abzufragen und zu verwalten. LDAP ist das Standardprotokoll, das AD zur
Authentifizierung und Autorisierung von Benutzern und Ressourcen innerhalb eines
Netzwerks verwendet.

Der Active Directory-** -Konnektor „ **” von Axon Ivy hilft Ihnen dabei,
Initiativen zur Prozessautomatisierung zu beschleunigen, indem er Active
Directory-Objekte in Ihrem Geschäftsprozess abfragt und schreibt. Dieser
Konnektor:

- Ermöglicht Ihnen die einfache Abfrage Ihrer Active Directory-Einträge.
- Bietet Ihnen die Möglichkeit, Attribute von Active Directory-Objekten zu
  ändern.
- Ermöglicht die Erstellung und Hinzufügung neuer Active Directory-Einträge.
- Ermöglicht das Löschen von Active Directory-Objekten
- Bietet eine Demo Implementierung.

## Demo
### Abfrage-Demo
![LDAP Query Demo: root object, object scope, and filter](images/queryDemo.png
"LDAP Query Demo")

The query demo connects to the LDAP server using the Jndi Server Configuration
(provider, URL, user, and password). Enter a **Root Object** (the distinguished
name to search from), choose a **Scope**, and enter a **Filter**. This example
searches `cn=Dino,ou=Users,dc=zugtstdomain,dc=wan` with **Object Scope** and
filter `(objectClass=*)`. The result table lists each returned attribute and its
value.

### Attribute Filter
![LDAP Attribute Filter tab with selected attributes sn and
objectClass](images/defineAttributeForFilter.png "Attribute Filter")

Use the **Attribute Filter** tab to choose which attributes appear in the
result. Add attribute names such as `sn` or `objectClass`, then run the query.
If the list is empty, all attributes are returned. In this example, only
`objectClass` and `sn` are shown.

### Demo ändern
![LDAP Modify Demo: distinguished name, attribute name and value, and
result](images/modifyDemo.png "LDAP Modify Demo")

Enter the **Distinguished Name** of an existing entry, then click **Show
Object** to load its attributes. Enter an attribute name and value, and choose
**Add Attribute**, **Replace Attribute**, or **Remove Attribute**. This example
adds `description` with the value `object description` to
`cn=Dino,ou=Users,dc=zugtstdomain,dc=wan`. The result table then shows the
updated attributes.

## Security and Safe Usage

This is a library component — it executes whatever LDAP filter your code builds.
The connector does not expose raw user input directly to LDAP operations.

**Risk:** LDAP injection can occur if your application concatenates untrusted
input (form fields, URL parameters, etc.) into a filter string without escaping.

**Impact:** Attackers could enumerate the directory, bypass authentication
logic, or disclose sensitive attributes.

### How to Stay Safe
1. **Escape each user-supplied value** before putting it into a filter, using
   `LdapFilterUtil.escapeLdapFilterValue()`. Example:
   `"(uid=" + LdapFilterUtil.escapeLdapFilterValue(userInput) + ")"`. This
   prevents special characters from being interpreted as part of the LDAP query
   syntax. The `LdapConnector.EscapeUserInput` variable is a different setting.
   When it is `true`, the connector escapes the **entire filter string**,
   including the parentheses. Keep it `false` if your filter is already built
   correctly, and do not use it as a substitute for escaping values in code.
2. **Use allowlists** for known identifiers (e.g., validate username format).
3. **Use minimal permissions** for the LDAP service account.

## Setup

### Einrichten einer Active Directory-Instanz
- If an existing Active Directory instance is unavailable, you can start a test
  OpenLDAP server with Docker. The sample Compose file is at
  `ldap-connector-demo/docker/docker-compose.yaml`. It pins
  `osixia/openldap:1.5.0` and uses a fixed demo admin password (`admin`). It is
  for demonstration and testing only. If port 389 is already in use (for
  example, by another LDAP server), change the host port mapping before starting
  it. To start the container, run:

```
cd ldap-connector-demo/docker
docker compose up -d
```

The sample LDAP server uses the base DN `dc=zugtstdomain,dc=wan` and the admin
DN `cn=admin,dc=zugtstdomain,dc=wan`. The demo dialogs take the URL, bind user,
and password as input. Use `ldap://localhost:389` for the local server.

- If docker is not available in your local machine, an online LDAP test server
  can be used as a read-only instance [Forumsys Online LDAP Test
  Server](https://www.forumsys.com/2022/05/10/online-ldap-test-server/)

**Aktualisieren Sie die Active Directory-Verbindungsvariable „** “. Um dieses
Produkt nutzen zu können, müssen Sie mehrere Variablen konfigurieren. Fügen Sie
den folgenden Block zu Ihrer Datei „
`config/variables.yaml“ hinzu, die sich im Verzeichnis „` “ unseres
Hauptgeschäftsprojekts befindet, das dieses Produkt nutzen wird:

```
@variables.yaml@
```
