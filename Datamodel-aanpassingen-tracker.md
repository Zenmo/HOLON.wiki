## Nieuwe energy assets 

### Extra production asset type (heat producer asset) met delivery temperature:
**Seth:**
1. Heat producer asset bestond al! (alleen veld temp toegevoegd)

### Lijst conversion assets uitgebreid
**Seth:**
1. Done

### ElectricHOB en GasHOB
**Seth:**
1. `ELECTRIC_HOB` en `GAS_PIT` zijn nieuwe types? Komen niet overeen met `ELECTRIC_HEATER` of `GAS_BURNER`.
2. `ELECTRIC_HOB` heeft de velden van `ElectricCoversionAsset`
3. Gekozen om een nieuw model toe te voegen `CookingConversionAsset` die beide velden heeft e/h maar valideert op basis van het type

```python
class CookingConversionAssetTypes(models.TextChoices):
    ELECTRIC_HOB = "ELECTRIC_HOB"
    GAS_PIT = "GAS_PIT"

class CookingConversionAsset(ConversionAsset):
    type = models.CharField(max_length=255, choices=CookingConversionAssetTypes.choices)
    capacityHeat_kW = models.FloatField(blank=True, null=True)
    capacityElectricity_kW = models.FloatField(blank=True, null=True)

    def clean(self) -> None:
        if self.type is CookingConversionAssetTypes.GAS_PIT and (self.capacityHeat_kW is None or self.capacityElectricity_kW is not None):
            raise ValueError("Type 'GAS_PIT' only works with capacityHeat_kW")
        if self.type is CookingConversionAssetTypes.ELECTRIC_HOB and (self.capacityElectricity_kW is None or self.capacityHeat_kW is not None):
            raise ValueError("Type 'ELECTRIC_HOB' only works with capacityElectricity_kW")

        return super().clean()

```


### Diesel_vehicle
**Seth:**
1. Ik weet niet waarom dit belangrijk was, maar het heeft echt tot gezeik geleid. Heb het op kunnen lossen.

### Heatmodel en heatbuffer

> Heatmodellen en heatbuffers zijn in het datamodel niet nieuwe assets. Het zijn beiden assets van het bestaande type STORAGE_HEAT. Maar wat nieuw is, is dat de input JSON nu input voor deze assets verwacht.

**Seth:** Het is een variant op de class `HeatStorageAsset` bedoel je? Daarnaast zie ik een nieuw veld: 
1. `initial_temperature_degC`   
Correct is dat
2. `initialTemperature_degC`

En heeft het niet de volgende velden:
1. `setTemp_degC`
2. `ambientTempType`

Die heb allemaal als conditioneel verplicht aangenomen voor `HeatStorageAsset` o.b.v. types. Daarnaast `HEATMODEL` toegevoegd als `type` optie voor de keuzes. 

Totaal wordt dan: 

```python
class HeatStorageAsset(StorageAsset):
    capacityHeat_kW = models.FloatField()
    minTemp_degC = models.IntegerField()
    maxTemp_degC = models.IntegerField()
    setTemp_degC = models.IntegerField(null=True, blank=True)
    initialTemperature_degC = models.IntegerField(null=True, blank=True)
    lossFactor_WpK = models.FloatField()
    heatCapacity_JpK = models.FloatField()
    ambientTempType = models.CharField(max_length=100,null=True, blank=True)

    def clean(self) -> None:

        if self.type == StorageAssetType.HEATMODEL:
            if self.initial_temperature_degC is None:
                raise ValidationError(f"Must supply 'initial_temperature_degC' for type '{self.type}'")

        if self.type == StorageAssetType.STORAGE_HEAT:
            if self.setTemp_degC is None or self.ambientTempType is None:
                raise ValidationError(f"Must supply 'setTemp_degC' and 'ambientTempType' for type '{self.type}'")

        return super().clean()
``` 

> Gridconnections van het type huishouden **moeten** een heatmodel hebben, gebouwen kunnen een heatmodel hebben. Gridconnections kunnen ook een heatbuffer hebben als ze een warmtepomp hebben. Bij huishoudens komen deze alsvolgt in de JSON terug:

**Seth:** Dit heb ik nu niet kunnen implementeren. Als dat belangrijk is moeten we hier later een issue van maken.


## Extra velden in objecten

### Gridnodes met energy assets. 
datamodel\gridnodes.py:

```python
class HeatGridNode(GridNode):
    type: HeatGridTypeEnum
    category = "HEAT"
    assets = []  ## --> nieuw!
```

**Seth:** Dus ook heatgridnodes kunnen nu? Geïmplementeerd voor iedere asset (want het is een many-to-one relatie voor de gridnode/gridconnection; dus de verwijzing is vanaf de one naar de many [foreign key bij de energy asset])
  
```python
class EnergyAsset(PolymorphicModel):
    gridconnection = models.ForeignKey(
        GridConnection, on_delete=models.SET_NULL, null=True, blank=True
    )
    gridnode = models.ForeignKey(GridNode, on_delete=models.SET_NULL, null=True, blank=True)
    name = models.CharField(max_length=255)
    wildcard_JSON = models.JSONField(
        blank=True,
        null=True,
        help_text=_(
            "Use this field to define parameters that are not currently available in the datamodel."
        ),
    )

    def clean(self):
        not_connected = self.gridconnection is None and self.gridnode is None
        connected_twice = self.gridconnection is not None and self.gridnode is not None

        if not_connected or connected_twice:
            raise ValidationError(
                "Asset should be connected to either a grid node or a grid connection!"
            )
```

### housegridconnection:  
in gridconnections.py, extra **optionele** attributen:

```python
smart_assets = SmartAssetsEnum.false  ## --> nieuw!
temp_setpoint_night_degC: 14.0 ## --> uniform distrubtion e.g. 13-18   
temp_setpoint_night_start_hr: 22.5 ## --> uniform distribution e.g. 21-23.5
temp_setpoint_day_degC: 20.0 ## -->uniform distribution e.g. 18-23
temp_setpoint_day_start_hr: 6.0 ## -->uniform distribution e.g. 6.5-9.0
pricelevel_low_dif_from_avg_eurpkWh: 0.05 ## -->uniform distribution
pricelevel_high_dif_from_avg_eurpkWh: 0.03 ## -->uniform distribution with dependency on the pricelevel_low
```

**Seth:** aangenomen dat dit alleen op het niveau van huishouden is, dus `HouseGridConnection`. LETOP: wel met correcte keys en als **optional**:
```Python
tempSetpointNight_degC = models.FloatField(blank=True, null=True)
tempSetpointNight_start_hr = models.FloatField(blank=True, null=True)
tempSetpointDay_degC = models.FloatField(blank=True, null=True)
tempSetpointDay_start_hr = models.FloatField(blank=True, null=True)
pricelevelLowDifFromAvg_eurpkWh = models.FloatField(blank=True, null=True)
pricelevelHighDifFromAvg_eurpkWh = models.FloatField(blank=True, null=True)
```


## Contracten 
**Seth:** 

1. Alles geimplementeerd. 
2. Er was geen relatie tussen contracten en actoren in dit model, maar wel in ons bestaande model. Die heb ik gelaten. Heeft misschien te maken met het verschil tussen de one-to-many logica in `Pydantic` vs `Django`.

## Aanpassingen actoren (attributen) 

```python
class Actor(BaseModel, extra=Extra.forbid):
    category: ActorTypeEnum
    group: str
    subgroup = ""
    id: str
    contracts = []  # Optional[List[Contract]]
```
**Seth:**
1. Dit hadden we al besproken. O.b.v. dat uitgewerkt. 
2. Wat bedoel je met ID? Dat is zoals je het wilt ontvangen als `payload/JSON` toch, niet hoe je het wil configureren?
3. `ActorType` zijn zoals besproken, zie hieronder:

```python
class ActorType(models.TextChoices):
    OPERATORGRID = "OPERATORGRID"
    GOVHOLON = "GOVHOLON"
    HOLONENERGY = "HOLONENERGY"
    CONNECTIONOWNER = "CONNECTIONOWNER"
    SUPPLIERENERGY = "SUPPLIERENERGY"


class Group(models.TextChoices):
    COMMERCIAL = "COMMERCIAL"
    HOUSEHOLD = "HOUSEHOLD"


class SubGroup(models.TextChoices):
    RICH = "RICH"
    POOR = "POOR"
    REGULAR = "REGULAR"
```
## ETM-opschalings parameters? Onderdeel datamodel? 

**Seth**: 
1. Heeft dit betekenis voor AnyLogic?
2. Zo niet, een losse configuratie voor, dat hoeft niet in dit datamodel!
3. Zo ja,  laat het me wete; dan kan ik die info ook meesturen naar AnyLogic evt

## Enums

### ChargingModeEnum

**Seth** Done. Zit nog wel in `GridConnection`, hoort het daar?

### AmbientTempTypeEnum 

> -water = "WATER" 

**Seth**: :white_check_mark:

### Production asset type 
> -residualheatHT = "RESIDUALHEATHT"   
> -residualheatLT = "RESIDUALHEATLT" 

**Seth**: :white_check_mark:

### Conversion asset type: 
> -electric_hob = "ELECTRIC_HOB"   
> -gas_pit = "GAS_PIT"

**Seth**: :white_check_mark:

### HeatGridTypeEnum 

-lt = "LT" 
(-mt = "MT") 
**Seth**: Heeft nu HT, MT en LT

### HeatingTypeEnum: 

-gasfired_CHPpeak = "GASFIRED_CHPPEAK" 
-lt_residual_heatpump_gaspeak = "LT_RESIDUAL_HEATPUMP_GASPEAK" 

**Seth**: :white_check_mark:


### HousingTypeEnum(Enum): 

highrise = "HIGHRISE" 

 **Seth**: :white_check_mark:


### ProductionCategoryEnum: 

-residualheat = "RESIDUALHEAT" 
**Seth**: :white_check_mark:

 