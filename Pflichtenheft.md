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