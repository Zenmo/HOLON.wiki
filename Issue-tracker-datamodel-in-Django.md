### Actor-attribuut 'group'
[] waar kan ik de choice-list uitbreiden? Met velden als GridOperators,EnergySuppliers,EnergyHolons,AdministrativeHolons, etc.?
-> Seth gaat nieuwe group labels mogelijk maken.


### Grid connections
De nfATO-attributen van de grid connection agents zijn obsolete! Mogen dus weg, want dit is verwarrend.

De categorien "Grid Battery grid connection", "Wind Farm grid connection" missen!
In de JSON moeten dit gridconnections worden met de attributen:


``` python
...
"category": "GRIDBATTERY"
...
```

en

``` python
...
"category": "WINDFARM"
...
```
-> Gebruik production grid connection.

### non firm actor 
Dit is geen ding meer, mag weg!

### heat conversion asset
Het veld 'capacityHeat_kW' mist! Wordt deze nu default ingevuld? -> Gebruik chemical conversion asset.

### Contract scope
Als ik nu een contract aanmaak en bij scope een actor kies, bijvoorbeeld actor3 (SUPPLIERENERGY), dan komt er in de json te staan:
``` python
 "contractScope": 3,
```

Terwijl de id van die actor "sup3" is, niet alleen maar "3". Dit matcht dus niet, en geeft fouten in anylogic!