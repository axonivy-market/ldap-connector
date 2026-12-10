# Active Directory Konnektor
**Active Directory (AD)** ist ein von Microsoft entwickelter Verzeichnisdienst für Windows-Domänennetzwerke, der die zentrale Verwaltung und Authentifizierung von Benutzern, Computern und anderen Ressourcen im Netzwerk ermöglicht. Es verwendet das **Lightweight Directory Access Protocol (LDAP)** als zugrunde liegendes Protokoll, um Verzeichnisinformationen zu lesen und zu verwalten. LDAP ist das Standardprotokoll, das AD zur Authentifizierung und Autorisierung von Benutzern und Ressourcen im Netzwerk verwendet.

Der **Active Directory**-Konnektor von Axon Ivy liest, erstellt und bearbeitet Active Directory-Objekte wie Benutzerkonten, Drucker oder Freigaben für deine Geschäftsprozessen. 

Dieser Konnektor:
- ermöglicht es dir, Active Directory-Einträge zu lesen
- gibt dir die Möglichkeit, Attribute von Active Directory-Objekten zu ändern
- ermöglicht die Erstellung neuer Active Directory-Einträge
- lässt dich Active Directory-Objekte löschen
- unterstützt dich mit einer Demo-Implementierung, die einfach in eine Axon Ivy Applikation zu integrieren ist.

## Demo
### Query-Demo
![LDAP Query-Demo: Root-Objekt, Suchbereich und Filter](images/queryDemo.png "LDAP Query-Demo")

Die Query-Demo verbindet sich über die Jndi-Serverkonfiguration (Provider, URL, Benutzer und Passwort) mit dem LDAP-Server. Gib ein **Root Object** (den Distinguished Name, ab dem gesucht wird), einen **Scope** und einen **Filter** ein. Dieses Beispiel sucht `cn=Dino,ou=Users,dc=zugtstdomain,dc=wan` mit **Object Scope** und dem Filter `(objectClass=*)`. Die Ergebnistabelle zeigt jedes gefundene Attribut und seinen Wert.

### Attributfilter
![LDAP Attributfilter-Tab mit ausgewählten Attributen sn und objectClass](images/defineAttributeForFilter.png "Attributfilter")

Über den Tab **Attribute Filter** legst du fest, welche Attribute im Ergebnis erscheinen. Füge Attributnamen wie `sn` oder `objectClass` hinzu und führe die Abfrage aus. Ist die Liste leer, werden alle Attribute angezeigt. In diesem Beispiel werden nur `objectClass` und `sn` angezeigt.

### Modify-Demo
![LDAP Modify-Demo: Distinguished Name, Attributname und -wert sowie Ergebnis](images/modifyDemo.png "LDAP Modify-Demo")

Gib den **Distinguished Name** eines bestehenden Eintrags ein und klicke auf **Show Object**, um seine Attribute zu laden. Gib einen Attributnamen und -wert ein und wähle **Add Attribute**, **Replace Attribute** oder **Remove Attribute**. Dieses Beispiel fügt `cn=Dino,ou=Users,dc=zugtstdomain,dc=wan` das Attribut `description` mit dem Wert `object description` hinzu. Die Ergebnistabelle zeigt danach die aktualisierten Attribute.

## Sicherheit und sichere Verwendung
Dieser Konnektor ist eine Bibliothek: Er führt jeden LDAP-Filter aus, den dein Code erstellt. Rohe Benutzereingaben gelangen nicht direkt in LDAP-Operationen.

**Risiko:** LDAP-Injection kann entstehen, wenn unvertrauenswürdige Eingaben (Formularfelder, URL-Parameter usw.) ohne Escaping in einen Filter eingefügt werden.

**Auswirkung:** Angreifer könnten das Verzeichnis auslesen, Authentifizierungslogik umgehen oder sensible Attribute offenlegen.

### So bleibst du sicher
1. **Escape jeden benutzerseitig gelieferten Wert** vor dem Einfügen in einen Filter mit `LdapFilterUtil.escapeLdapFilterValue()`. Beispiel: `"(uid=" + LdapFilterUtil.escapeLdapFilterValue(userInput) + ")"`. So werden Sonderzeichen nicht als Teil der LDAP-Abfragesyntax interpretiert.
   Die Variable `LdapConnector.EscapeUserInput` ist eine andere Einstellung. Ist sie `true`, escaped der Konnektor den **gesamten Filter**, einschließlich der Klammern. Lass sie auf `false`, wenn dein Filter bereits korrekt aufgebaut ist, und verwende sie nicht als Ersatz für das Escaping einzelner Werte im Code.
2. **Verwende Allowlists** für bekannte Kennungen (z. B. Validierung des Benutzernamenformats).
3. **Verwende minimale Berechtigungen** für das LDAP-Dienstkonto.

## Einrichtung

### Active-Directory-Instanz einrichten
- Wenn keine bestehende Active-Directory-Instanz verfügbar ist, kannst du mit Docker schnell einen Test-OpenLDAP-Server starten. Die Beispiel-Compose-Datei liegt unter `ldap-connector-demo/docker/docker-compose.yaml`. Sie verwendet `osixia/openldap:1.5.0` und ein festes Demo-Admin-Passwort (`admin`). Sie dient nur zu Demonstrations- und Testzwecken. Ist Port 389 bereits belegt (z. B. durch einen anderen LDAP-Server), ändere vor dem Start die Port-Zuordnung des Hosts. Um den Container zu starten, führe aus:

```
cd ldap-connector-demo/docker
docker compose up -d
```

Der Beispiel-LDAP-Server verwendet die Basis-DN `dc=zugtstdomain,dc=wan` und die Admin-DN `cn=admin,dc=zugtstdomain,dc=wan`. Die Demo-Dialoge erwarten URL, Bind-Benutzer und Passwort als Eingabe. Für den lokalen Server verwende `ldap://localhost:389`.

- Wenn Docker auf deinem Rechner nicht verfügbar ist, kann ein Online-LDAP-Testserver als schreibgeschützte Instanz verwendet werden:
[Forumsys Online LDAP Test Server](https://www.forumsys.com/2022/05/10/online-ldap-test-server/)

**Active-Directory-Verbindungsvariablen aktualisieren**
Für dieses Produkt musst du mehrere Variablen konfigurieren.
Füge den folgenden Block in die Datei `config/variables.yaml` deines Geschäftsprojekts ein, das dieses Produkt verwendet:

```
@variables.yaml@
```
