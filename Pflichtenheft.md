**Projekt:** IReM

# Inhaltsverzeichnis

- [Zielbestimmung](#zielbestimmung)
    - [Musskriterien](#musskriterien)
    - [Wunschkriterien](#wunschkriterien)
    - [Abgrenzungskriterien](#abgrenzungskriterien)
- [Produkteinsatz](#produkteinsatz)
    - [Anwendungsbereich](#anwendungsbereich)
    - [Glossar](#glossar)
    - [Zielgruppen](#zielgruppen)
    - [Betriebsbedingungen](#betriebsbedingungen)
- [Funktionale Anforderungen](#funktionale-anforderungen)
    - [Übersicht](#übersicht)
    - [Detailbeschreibung Use-Cases](#detailbeschreibung-use-cases)
    - [Offene Punkte](#offene-punkte)
- [Produkteigenschaften](#produkteigenschaften)
    - [Systemumgebung](#systemumgebung)
    - [Benutzbarkeit](#benutzbarkeit)
    - [Effizienz](#effizienz)
    - [Wartbarkeit und Portierung](#wartbarkeit-und-portierung)
    - [Sicherheitsanforderungen](#sicherheitsanforderungen)
    - [Normen und gesetzliche Anforderungen](#normen-und-gesetzliche-anforderungen)
- [Produktdaten](#produktdaten)
- [Ergänzungen](#ergänzungen)

# Zielbestimmung

## Musskriterien

Hier werden alle Kriterien beschreiben, die das Produkt können muss,
damit es für den vorgegebenen Einsatzzweck verwendet werden kann.

## Wunschkriterien
Hier werden alle Kriterien beschrieben, die das Produkt können sollte,
um die Wünsche an das zu entwickelnde Produkt so gut wie möglich zu erfüllen.

## Abgrenzungskriterien

Folgende Ziele werden bei dem neuen Produkt bewusst **nicht** verfolgt:

# Produkteinsatz

## Anwendungsbereich

## Glossar

## Zielgruppen

## Betriebsbedingungen

# Funktionale Anforderungen

## Übersicht

Im nachfolgenden Diagramm sind alle Use Cases, Nutzer und Beziehungen zwischen diesen abgebildet.

## Detailbeschreibung Use-Cases

# /UC01.1/ Incident erstellen

## Übersicht

  |||
 ---------------|---------------------------------------------------------------
  Ziel          | Erstellen eines Incident, damit alle Daten, die zu einem Incident Response dazu gehören gemanaged werden können
  Vorbedingung  | Der Nutzer ist angemeldet
  Resultat      | Ein Incident ist erstellt und eingestellt
  Nutzer        | Incident Owner
  Auslöser      | Funktion "Create Incident" ausgewählt
  ------------------------------------------------------------------------------

## Detailbeschreibung

**Kurzbeschreibung**: Ein Incident Owner kann ein Incident erstellen und Basis Einstellungen während des Erstellungsvorgangs einstellen.

**Akteure**:
* Angemeldeter User
* Web API

**Eingehende Daten**:
* Nutzer der den Incident erstellt
* Name für den Incident
* Teilnehmer
* Auslöser
* Kunde
* Optionale Beschreibung

**Essentielle Schritte**:
1. Nutzer wählt Funktion "Create Incident" aus
2. Dialog für das Erstellen eines Incidents wird angezeigt
3. Nutzer gibt erforderliche Daten ein und bestätigt
4. Daten werden in die Datenbank gespeichert und ein Incident wird erstellt

**Ausnahmen**:
- zu 3.) (a) Falls die Daten fehlerhaft sind, wird eine Fehlermeldung angezeigt (b) Weitere Schritte werden abgebrochen

**Änderungshistorie**
* 24.04.2021; Korkmatik; Use Case angelegt
* 25.04.2021; Korkmatik; Case zu Incident umbenannt

# /UC01.2/ Incident löschen

## Übersicht

  |||
 ---------------|---------------------------------------------------------------
  Ziel          | Löschen eines Incidents
  Vorbedingung  | Der Nutzer ist angemeldet und ein Incident wurde erstellt
  Resultat      | Ein Incident zuvor erstellter Incident wird von der Datenbank gelöscht
  Nutzer        | Incident Owner
  Auslöser      | Funktion "Delete Incident" ausgewählt
  ------------------------------------------------------------------------------

## Detailbeschreibung

**Kurzbeschreibung**: Ein Incident Owner kann ein bereits erstelltes Incident wieder löschen

**Akteure**:
* Angemeldeter User
* Web API

**Eingehende Daten**:
* Incident ID
* Nutzerdaten

**Essentielle Schritte**:
1. Nutzer wählt das Incident aus
2. Nutzer geht in die Projekt Einstellungen
3. Nutzer wählt "Delete Incident" aus
4. Das System zeigt ein confirmation dialog
5. Nutzer bestätigt, dass er den Incident löschen möchte
6. Incident Daten werden aus der Datenbank gelöscht

**Ausnahmen**:
- zu 5.) (a) Falls Nutzer dies nicht bestätigt, werden alle folgenden Schritte abgebrochen.

**Änderungshistorie**
* 24.04.2021; Korkmatik; Use Case angelegt
* 25.04.2021; Korkmatik; Case zu Incident umbenannt

# /UC01.3/ Incident bearbeiten

## Übersicht

  |||
 ---------------|---------------------------------------------------------------
  Ziel          | Bearbeiten der Einstellungen eines Incidents
  Vorbedingung  | Der Nutzer ist angemeldet und ein Incident wurde erstellt
  Resultat      | Ein Incident hat neue Einstellungen
  Nutzer        | Incident Owner
  Auslöser      | Funktion "Settings" ausgewählt
  ------------------------------------------------------------------------------

## Detailbeschreibung

**Kurzbeschreibung**: Ein Incident Owner kann Einstellungen eines bereits erstellten Incidents wieder ändern.

**Akteure**:
* Angemeldeter User
* Web API

**Eingehende Daten**:
* Incident ID
* Incident Settings
* Nutzer ID

**Essentielle Schritte**:
1. Nutzer wählt das Incident aus
2. Nutzer geht in die Projekt Einstellungen
3. Nutzer ändert die Einstellungen
4. Nutzer speichert die Einstellungen
5. Neue Incident Einstellungen werden in der Datenbank gespeichert

**Ausnahmen**:
- zu 4.) (a) Falls die eingegebenen Daten ungültig sind, wird eine Fehlermeldung angezeigt (b) Weitere Schritte werden abgebrochen

**Änderungshistorie**
* 24.04.2021; Korkmatik; Use Case angelegt
* 25.04.2021; Korkmatik; Case zu Incident umbenannt

# /UC01.4/ Incidents anzeigen

## Übersicht

  |||
 ---------------|---------------------------------------------------------------
  Ziel          | Incidents zu dem ein Nutzer zugeteilt wurde, werden auf der Home Page angezeigt
  Vorbedingung  | Der Nutzer ist angemeldet und ist auf der Home Page
  Resultat      | Nutzer sieht seine Incidents
  Nutzer        | Angemeldeter User
  Auslöser      | Funktion "Show Home Page" ausgewählt
  ------------------------------------------------------------------------------

## Detailbeschreibung

**Kurzbeschreibung**: Ein Nutzer kann auf seiner Home Page sehen, zu welchen Incidents er zugeteilt wurde.

**Akteure**:
* Angemeldeter User
* Web API

**Eingehende Daten**:
* Nutzer ID

**Essentielle Schritte**:
1. Nutzer öffnet die "Home Page"
2. Incidents werden in kompakter Darstellung aufgelistet

**Ausnahmen**:

**Änderungshistorie**
* 24.04.2021; Korkmatik; Use Case angelegt
* 25.04.2021; Korkmatik; Case zu Incident umbenannt

# /UC02.1/ Kunde erstellen

## Übersicht

  |||
 ---------------|---------------------------------------------------------------
  Ziel          | Hinzufügen eines Kunden
  Vorbedingung  | Der Nutzer ist angemeldet
  Resultat      | Ein Kunde ist erstellt
  Nutzer        | Angemeldeter User mit Admin Rolle
  Auslöser      | Funktion "Create Customer" ausgewählt
  ------------------------------------------------------------------------------

## Detailbeschreibung

**Kurzbeschreibung**: Ein Admin kann ein Kunde erstellen

**Akteure**:
* Admin
* Web API

**Eingehende Daten**:
* NutzerId
* Kunden Name
* Addresse des Kunden
* Kontaktperson/-daten: Email, Ansprechpartner

**Essentielle Schritte**:
1. Nutzer wählt Funktion "Create Customer" aus
2. Dialog für das Erstellen eines Kunden wird angezeigt
3. Nutzer gibt erforderliche Daten ein und bestätigt
4. Daten werden in die Datenbank gespeichert und ein Kunde wird erstellt

**Ausnahmen**:
- zu 3.) (a) Falls die Daten fehlerhaft sind, wird eine Fehlermeldung angezeigt (b) Weitere Schritte werden abgebrochen

**Änderungshistorie**
* 25.04.2021; Korkmatik; Use Case angelegt

# /UC02.2/ Kunde löschen

## Übersicht

  |||
 ---------------|---------------------------------------------------------------
  Ziel          | Löschen eines Kunden und alle Daten des Kunden
  Vorbedingung  | Der Nutzer ist als Admin angemeldet
  Resultat      | Sämtliche Daten die zu dem spezifizierten Kunden gehören werden gelöscht
  Nutzer        | Admin User
  Auslöser      | Funktion "Delete Customer" ausgewählt
  ------------------------------------------------------------------------------

## Detailbeschreibung

**Kurzbeschreibung**: Ein Admin kann ein bereits erstellten Kunden wieder löschen

**Akteure**:
* Angemeldeter User
* Web API

**Eingehende Daten**:
* Customer ID
* Nutzer ID

**Essentielle Schritte**:
1. Nutzer wählt das Kunde aus
2. Nutzer wählt "Delete Incident" aus
3. Das System zeigt ein confirmation dialog
4. Nutzer bestätigt, dass er den Kunden und alle dazugehörigen Daten löschen möchte
5. Kunde und dazugehörige Daten, z.B. Incidents werden gelöscht

**Ausnahmen**:
- zu 4.) (a) Falls Nutzer dies nicht bestätigt, werden alle folgenden Schritte abgebrochen.

**Änderungshistorie**
* 25.04.2021; Korkmatik; Use Case angelegt

# /UC02.3/ Kunde bearbeiten

## Übersicht

  |||
 ---------------|---------------------------------------------------------------
  Ziel          | Bearbeiten der Kundendaten
  Vorbedingung  | Der Nutzer ist als Admin angemeldet
  Resultat      | Kundendaten wurden aktualisiert
  Nutzer        | Admin
  Auslöser      | Funktion "Customer Settings" ausgewählt
  ------------------------------------------------------------------------------

## Detailbeschreibung

**Kurzbeschreibung**: Ein Admin kann Daten eines Kunden ändern

**Akteure**:
* Admin
* Web API

**Eingehende Daten**:
* Customer ID
* Neue Daten
* Nutzer ID

**Essentielle Schritte**:
1. Nutzer wählt einen Kunden aus
2. Nutzer geht in die Projekt Einstellungen
3. Nutzer ändert die Einstellungen
4. Nutzer speichert die Einstellungen
5. Neue Kundendaten werden in der Datenbank gespeichert

**Ausnahmen**:
- zu 4.) (a) Falls die eingegebenen Daten ungültig sind, wird eine Fehlermeldung angezeigt (b) Weitere Schritte werden abgebrochen

**Änderungshistorie**
* 25.04.2021; Korkmatik; Use Case angelegt

# /UC02.4/ Kunde anzeigen

## Übersicht

  |||
 ---------------|---------------------------------------------------------------
  Ziel          | Kunden werden aufgelistet mit zugehörigen Daten
  Vorbedingung  | Der Nutzer ist angemeldet und ist auf der Home Page
  Resultat      | Nutzer sieht Kundendetails
  Nutzer        | Angemeldeter User
  Auslöser      | Funktion "Show Customers" ausgewählt
  ------------------------------------------------------------------------------

## Detailbeschreibung

**Kurzbeschreibung**: Ein Nutzer kann sämtliche Kunden und Kundedetails einsehen

**Akteure**:
* Angemeldeter User
* Web API

**Eingehende Daten**:
* Nutzer ID

**Essentielle Schritte**:
1. Nutzer öffnet die "Customers" Seite
2. Kundendaten werden angezeigt. Durch klicken auf den Kunden, werden Details angezeigt, z.B. Incidents

**Ausnahmen**:

**Änderungshistorie**
* 25.04.2021; Korkmatik; Use Case angelegt

# /UC03.1/ User erstellen

## Übersicht

  |||
 ---------------|---------------------------------------------------------------
  Ziel          | Hinzufügen eines Users
  Vorbedingung  | Der Nutzer ist als Admin angemeldet
  Resultat      | Ein User ist erstellt
  Nutzer        | Angemeldeter User mit Admin Rolle
  Auslöser      | Funktion "Create User" in den Einstellungen ausgewählt
  ------------------------------------------------------------------------------

## Detailbeschreibung

**Kurzbeschreibung**: Ein Admin kann einen User hinzufügen

**Akteure**:
* Admin
* Web API

**Eingehende Daten**:
* NutzerId
* Userdaten: Vorname, Nachname, Email, Rolle

**Essentielle Schritte**:
1. Nutzer wählt Funktion "Add User" aus
2. Dialog für das Erstellen eines Users wird angezeigt
3. Nutzer gibt erforderliche Daten ein und bestätigt
4. Daten werden in die Datenbank gespeichert und ein User wird erstellt

**Ausnahmen**:
- zu 3.) (a) Falls die Daten fehlerhaft sind, wird eine Fehlermeldung angezeigt (b) Weitere Schritte werden abgebrochen

**Änderungshistorie**
* 25.04.2021; Korkmatik; Use Case angelegt

# /UC02.2/ User löschen

## Übersicht

  |||
 ---------------|---------------------------------------------------------------
  Ziel          | Löschen eines Users
  Vorbedingung  | Der Nutzer ist als Admin angemeldet
  Resultat      | Benutzer wird gelöscht
  Nutzer        | Admin User
  Auslöser      | Funktion "Delete User" ausgewählt
  ------------------------------------------------------------------------------

## Detailbeschreibung

**Kurzbeschreibung**: Ein Admin kann ein bereits erstellten User wieder löschen

**Akteure**:
* Angemeldeter User
* Web API

**Eingehende Daten**:
* User ID
* Nutzer ID

**Essentielle Schritte**:
1. Nutzer geht in die Einstellungen
2. Nutzer wählt "Show Users" aus
3. Das System zeigt alle User an
4. Der Nutzer wählt "Delete User" aus
5. Das System zeigt ein Confirmation Dialog
6. Nutzer bestätigt, dass er den Benutzer löschen möchte
7. Benutzer wird gelöscht 

**Ausnahmen**:
- zu 5.) (a) Falls Nutzer dies nicht bestätigt, werden alle folgenden Schritte abgebrochen.

**Änderungshistorie**
* 25.04.2021; Korkmatik; Use Case angelegt

# /UC03.3/ User bearbeiten

## Übersicht

  |||
 ---------------|---------------------------------------------------------------
  Ziel          | Bearbeiten des Bentuzerdaten
  Vorbedingung  | Der Nutzer ist als Admin angemeldet oder geht in seine Benutzereinstellungen
  Resultat      | Benutzerdaten wurden aktualisiert
  Nutzer        | Admin, Angemeldeter User
  Auslöser      | Funktion "User Settings" ausgewählt
  ------------------------------------------------------------------------------

## Detailbeschreibung

**Kurzbeschreibung**: Ein Admin kann Daten eines Users ändern. Ein angemeldeter User kann seine eigenen Daten ändern.

**Akteure**:
* Admin
* Web API

**Eingehende Daten**:
* User ID
* Neue Daten
* Nutzer ID

**Essentielle Schritte**:
1. Admin wählt einen User aus oder ein User geht in seine eigenen Benutzereinstellungen
2. Neue Daten werden eingegeben
3. Nutzer speichert die Einstellungen
4. Neue Kundendaten werden in der Datenbank gespeichert

**Ausnahmen**:
- zu 3.) (a) Falls die eingegebenen Daten ungültig sind, wird eine Fehlermeldung angezeigt (b) Weitere Schritte werden abgebrochen

**Änderungshistorie**
* 25.04.2021; Korkmatik; Use Case angelegt

# /UC03.4/ Benutzer anzeigen

## Übersicht

  |||
 ---------------|---------------------------------------------------------------
  Ziel          | Admin kann alle User auflisten
  Vorbedingung  | Der Nutzer ist als Admin angemeldet
  Resultat      | Nutzer sieht User
  Nutzer        | Admin
  Auslöser      | Funktion "Show Users" ausgewählt
  ------------------------------------------------------------------------------

## Detailbeschreibung

**Kurzbeschreibung**: Ein Admin kann alle Users einsehen

**Akteure**:
* Angemeldeter User
* Web API

**Eingehende Daten**:
* Nutzer ID

**Essentielle Schritte**:
1. Nutzer öffnet die "Show Users" Seite
2. User werden angezeigt

**Ausnahmen**:

**Änderungshistorie**
* 25.04.2021; Korkmatik; Use Case angelegt

## Offene Punkte

&lt; *Hier werden alle offenen Fragen gesammelt. In der Final-Version
darf hier nichts mehr stehen!* &gt;

# Produkteigenschaften

## Systemumgebung

Hardwareumgebung

Softwareumgebung

# Nicht-funktionale Anforderungen

## Portability:
## Maintainability:
## Reliability:

## Benutzbarkeit

## Effizienz

## Wartbarkeit und Portierung

## Sicherheitsanforderungen

## Normen und gesetzliche Anforderungen

# Produktdaten
Welche Benutzerdaten speichert das System?

# Ergänzungen