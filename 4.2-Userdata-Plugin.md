**VERALTET! Userdate wurde entfernt und durch Data ersetzt. Wird bei Zeiten aktualisiert. Weitere Informationen über das Info-Plugin verfügbar.**

## Beschreibung
Das userdata Plugin stellt jedem Benutzer einen Speicher zur Verfügung den er oder ein Programm nach belieben befüllen kann. Ein Datensatz wird folgendermaßen adressiert:
- Container
  - Die Container sollten so unterteilt werden, wie man auch Datenbanken eines DBMS unterteilen würde.
- Schlüsselname
- Hidden Flanke
  - Die Hidden Flanke gibt an ob der Datensatz im Hidden Storage gespeichert werden soll.
  - Standardmäßig hat der Benutzer keinen Zugriff auf den Speicher und ist für Plugins die zB. Sicherheitskritische Daten speichern konzipiert worden.

## Requests
### Schreiben eines Datensatzes
Neue Container und Schlüssel müssen nicht vorher deklariert und Bestehende werden überschrieben.

`POST /userdata/{container_name}`
```json
{
    "some_key": "i am the value",
    "another_key": 3
}
```

### Lesen eines oder mehrerer Datensätze
Das Suchkritierium unterstützt auch Wildcards.  
Beispiel:  
`GET /userdata/test_container/test_*`  
Dieser Request würde im Container `test_container` alle Schlüssel auflisten, die mit `test_` anfangen.

`GET /userdata/{container_name}/{key_search_critieria}`

### Löschen eines oder mehrerer Datensätze
Sobald ein Container keine Datensätze mehr enthält, wird der Container gelöscht.

`DELETE /userdata/{container_name}/{key_search_critieria}`

### Alle Container auflisten
`GET /userdata/list`

### Alle Schlüssel eines Containers auflisten
`GET /userdata/{container_name}/list`

## Konfiguration (Sektion `userdata`)
_Keine Konfiguration nötig und möglich._

# Entwicklerinfos
## Allgemein
- Dateiname: **userdata.py**
- Pluginname: **userdata**
- Essenziell: **Nein**

## Abhängigkeiten
- auth (erforderlich)

## Events
- check
  - Prüft ob die vom `install` Event erstellten Tabellen existieren.
- install
  - Erstellung von Tabellen
    - user_data
  - Erstellung von Constraints
  - Standardberechtigungen werden gesetzt
- uninstall
  - Löschen der Tabellen

## Schnittstellen
### Daten schreiben
```python3
def e_write_data(username, container_name, data, hidden = 0)
```
Parameter:
- `username [string]`: Benutzername
- `container_name [string]`: Containername
- `data [dict]`: Daten.
- `hidden [bool`: Hidden-Flanke.

Rückgabewert: `int` Anzahl betroffener Datensätze.  
Typ: Extern  
Beschreibung: Schreibt Daten in den persönlichen Speicher.

### Daten löschen
```python3
def e_delete_data(username, container_name, key_name, hidden = 0)
```
Parameter:
- `username [string]`: Benutzername
- `container_name [string]`: Containername
- `key_name [dict]`: Name des Schlüssels. (Wildcards unterstützt)
- `hidden [bool`: Hidden-Flanke.

Rückgabewert: `int` Anzahl betroffener Datensätze.  
Typ: Extern  
Beschreibung: Löscht Daten aus dem persönlichen Speicher.

### Daten auslesen
```python3
def e_get_data(username, container_name, key_name, hidden = 0)
```
Parameter:
- `username [string]`: Benutzername
- `container_name [string]`: Containername
- `key_name [dict]`: Name des Schlüssels. (Wildcards unterstützt)
- `hidden [bool`: Hidden-Flanke.

Rückgabewert: `dict`  
Typ: Extern  
Beschreibung: Liest Daten aus dem persönlichen Speicher.

### Container auflisten
```python3
def e_list_containers(username, hidden = 0)
```
Parameter:
- `username [string]`: Benutzername
- `hidden [bool`: Hidden-Flanke.

Rückgabewert: `list`  
Typ: Extern  
Beschreibung: Listet alle vorhandenen Container auf.

### Schlüssel eines Containers auflisten
```python3
def e_list_keys_of_container(username, container_name, hidden = 0)
```
Parameter:
- `username [string]`: Benutzername
- `container_name [string]`: Containername
- `hidden [bool`: Hidden-Flanke.

Rückgabewert: `list`  
Typ: Extern  
Beschreibung: Listet alle Schlüssel in einem Container auf.