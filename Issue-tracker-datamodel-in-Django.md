### Actor-attribuut 'group'
[] waar kan ik de choice-list uitbreiden? Met velden als GridOperators,EnergySuppliers,EnergyHolons,AdministrativeHolons, etc.?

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

### non firm actor 
Dit is geen ding meer, mag weg!

### heat conversion asset
Het veld 'capacityHeat_kW' mist! Wordt deze nu default ingevuld?