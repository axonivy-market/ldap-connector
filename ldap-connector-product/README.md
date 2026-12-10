# Active Directory Connector

**Active Directory (AD)** is a directory service developed by Microsoft for Windows domain networks, which provides centralized management and authentication of users, computers, and other resources within the network. It uses the **Lightweight Directory Access Protocol (LDAP)** as its underlying protocol to query and manage directory information. LDAP is the standard protocol that AD employs to authenticate and authorize users and resources within a network.

Axon Ivy's **Active Directory** connector helps you accelerate process automation initiatives by querying and writing Active Directory objects in your business process. This connector:

- Allows you to easily query your Active Directory entries
- Gives you the possibility to modify attributes of Active Directory objects
- Enables the creation and addition of new Active Directory entries
- Lets you delete Active Directory objects
- Supports you with a demo implementation to reduce your integration effort.

## Demo
### Query Demo
![LDAP Query Demo: root object, object scope, and filter](images/queryDemo.png "LDAP Query Demo")

The query demo connects to the LDAP server using the Jndi Server Configuration (provider, URL, user, and password). Enter a **Root Object** (the distinguished name to search from), choose a **Scope**, and enter a **Filter**. This example searches `cn=Dino,ou=Users,dc=zugtstdomain,dc=wan` with **Object Scope** and filter `(objectClass=*)`. The result table lists each returned attribute and its value.

### Attribute Filter
![LDAP Attribute Filter tab with selected attributes sn and objectClass](images/defineAttributeForFilter.png "Attribute Filter")

Use the **Attribute Filter** tab to choose which attributes appear in the result. Add attribute names such as `sn` or `objectClass`, then run the query. If the list is empty, all attributes are returned. In this example, only `objectClass` and `sn` are shown.

### Modify Demo
![LDAP Modify Demo: distinguished name, attribute name and value, and result](images/modifyDemo.png "LDAP Modify Demo")

Enter the **Distinguished Name** of an existing entry, then click **Show Object** to load its attributes. Enter an attribute name and value, and choose **Add Attribute**, **Replace Attribute**, or **Remove Attribute**. This example adds `description` with the value `object description` to `cn=Dino,ou=Users,dc=zugtstdomain,dc=wan`. The result table then shows the updated attributes.

## Security and Safe Usage

This is a library component — it executes whatever LDAP filter your code builds. The connector does not expose raw user input directly to LDAP operations.

**Risk:** LDAP injection can occur if your application concatenates untrusted input (form fields, URL parameters, etc.) into a filter string without escaping.

**Impact:** Attackers could enumerate the directory, bypass authentication logic, or disclose sensitive attributes.

### How to Stay Safe
1. **Escape each user-supplied value** before putting it into a filter, using `LdapFilterUtil.escapeLdapFilterValue()`. Example: `"(uid=" + LdapFilterUtil.escapeLdapFilterValue(userInput) + ")"`. This prevents special characters from being interpreted as part of the LDAP query syntax.
   The `LdapConnector.EscapeUserInput` variable is a different setting. When it is `true`, the connector escapes the **entire filter string**, including the parentheses. Keep it `false` if your filter is already built correctly, and do not use it as a substitute for escaping values in code.
2. **Use allowlists** for known identifiers (e.g., validate username format).
3. **Use minimal permissions** for the LDAP service account.

## Setup

### Setting Up an Active Directory Instance
- If an existing Active Directory instance is unavailable, you can start a test OpenLDAP server with Docker. The sample Compose file is at `ldap-connector-demo/docker/docker-compose.yaml`. It pins `osixia/openldap:1.5.0` and uses a fixed demo admin password (`admin`). It is for demonstration and testing only. If port 389 is already in use (for example, by another LDAP server), change the host port mapping before starting it. To start the container, run:

```
cd ldap-connector-demo/docker
docker compose up -d
```

The sample LDAP server uses the base DN `dc=zugtstdomain,dc=wan` and the admin DN `cn=admin,dc=zugtstdomain,dc=wan`. The demo dialogs take the URL, bind user, and password as input. Use `ldap://localhost:389` for the local server.

- If docker is not available in your local machine, an online LDAP test server can be used as a read-only instance
[Forumsys Online LDAP Test Server](https://www.forumsys.com/2022/05/10/online-ldap-test-server/)

**Update Active Directory connection variable**
In order to use this product you must configure multiple variables.
Add the following block to your `config/variables.yaml file` of our main Business Project that will make use of this product:

```
@variables.yaml@
```