Eigenlijk is het datamodel zoals dat nu in de cloudclient-repo, branch main-gillis staat de beste referentie. Maar hieronder alsnog een samenvatting van de belangrijkste veranderingen sinds de MVP.

## Nieuwe energy assets 

### Extra production asset type (heat producer asset) met delivery temperature:

```python
class ProductionAssetTypeEnum(Enum):
    photovoltaic = "PHOTOVOLTAIC"
    windmill = "WINDMILL"
    residualheatHT = "RESIDUALHEATHT"
    residualheatLT = "RESIDUALHEATLT"

class ProductionAsset(EnergyAsset):
    category = "PRODUCTION"
    type: ProductionAssetTypeEnum
    name: str


class ElectricProductionAsset(ProductionAsset):
    capacityElectricity_kW: float


class HeatProductionAsset(ProductionAsset):
    capacityHeat_kW: float
    deliveryTemp_degC: float
``` 

### Lijst conversion assets uitgebreid

```python
class ConversionAssetTypeEnum(Enum):
    electric_heater = "ELECTRIC_HEATER"
    gas_burner = "GAS_BURNER"
    heat_delivery_set = "HEAT_DELIVERY_SET"
    heat_pump_air = "HEAT_PUMP_AIR"
    heat_pump_ground = "HEAT_PUMP_GROUND"
    heat_pump_water = "HEAT_PUMP_WATER"
    hydrogen_furnace = "HYDROGEN_FURNACE"
    methane_furnace = "METHANE_FURNACE"
    # diesel_vehicle = "DIESEL_VEHICLE" # Verplaatst naar consumption-assets!
    electrolyser = "ELECTROLYSER"
    curtailer = "CURTAILER"
    methane_chp = "METHANE_CHP"
```
### ElectricHOB en GasHOB

Dit zijn beide conversion asses, ElectricHOB gebruikt de bestaande asset "ELECTRIC_HEATER", GasHOB gebruikt de bestaande asset "GAS_BURNER"

### Diesel_vehicle

Dit is een consumption-asset geworden:

```python
class DieselVehicleAsset(ConsumptionAsset):
    name : str
    energyConsumption_kWhpkm = 0.8
    type = ConsumptionAssetTypeEnum.diesel_vehicle
    vehicleScaling = 1
```

## Extra velden in objecten

### Gridnodes met energy assets. 
datamodel\gridnodes.py:

```python
class HeatGridNode(GridNode):
    type: HeatGridTypeEnum
    category = "HEAT"
    assets = []  ## --> nieuw!
```

### housegridconnection:  
in gridconnections.py:

```python
smart_assets = SmartAssetsEnum.false  ## --> nieuw!
temp_setpoint_night_degC: 14.0 ## --> uniform distrubtion e.g. 13-18   
temp_setpoint_night_start_hr: 22.5 ## --> uniform distribution e.g. 21-23.5
temp_setpoint_day_degC: 20.0 ## -->uniform distribution e.g. 18-23
temp_setpoint_day_start_hr: 6.0 ## -->uniform distribution e.g. 6.5-9.0
pricelevel_low_dif_from_avg_eurpkWh: 0.05 ## -->uniform distribution
pricelevel_high_dif_from_avg_eurpkWh: 0.03 ## -->uniform distribution with dependency on the pricelevel_low
```

## Contracten 

```python
class ContractTypeEnum(Enum):
    delivery = "DELIVERY"
    transport = "TRANSPORT"
    connection = "CONNECTION"
    tax = "TAX"


class Contract(BaseModel, extra=Extra.forbid):
    contractType: ContractTypeEnum
    contractScope: str
    energyCarrier: EnergyCarrierEnum
    annualFee_eur = 0.0


class DeliveryContractTypeEnum(Enum):
    fixed = "ELECTRICITY_FIXED"
    variable = "ELECTRICITY_VARIABLE"


class DeliveryContract(Contract):
    contractType = ContractTypeEnum.delivery
    deliveryContractType: DeliveryContractTypeEnum
    deliveryPrice_eurpkWh: float
    feedinPrice_eurpkWh: float


class ConnectionContractTypeEnum(Enum):
    default = "DEFAULT"
    nfATO = "NFATO"


class ConnectionContract(Contract):
    contractType = ContractTypeEnum.connection
    connectionContractType: ConnectionContractTypeEnum
    nfATO_capacity_kW = 0.0
    nfATO_starttime_h = 0.0
    nfATO_endtime_h = 0.0


class TaxContractTypeEnum(Enum):
    salderen = "SALDEREN"
    nietsalderen = "NIETSALDEREN"


class TaxContract(Contract):
    contractType = ContractTypeEnum.tax
    taxContractType: TaxContractTypeEnum
    taxDelivery_eurpkWh: float
    taxFeedin_eurpkWh: float
    proportionalTax_pct: float


class TransportContractTypeEnum(Enum):
    default = "DEFAULT"
    nodalpricing = "NODALPRICING"
    bandwidth = "BANDWIDTH"


class TransportContract(Contract):
    contractType = ContractTypeEnum.transport
    transportContractType: TransportContractTypeEnum
    bandwidthTreshold_kW = 0.0
    bandwidthTariff_eurpkWh = 0.0

```

## Aanpassingen actoren (attributen) 

```python
class ActorTypeEnum(Enum):
    gridoperator = "GRIDOPERATOR"
    administrativeholon = "ADMINISTRATIVEHOLON"
    energyholon = "ENERGYHOLON"
    connectionowner = "CONNECTIONOWNER"
    energysupplier = "ENERGYSUPPLIER"

class Actor(BaseModel, extra=Extra.forbid):
    category: ActorTypeEnum
    group: str
    subgroup = ""
    id: str
    contracts = []  # Optional[List[Contract]]
```

## ETM-opschalings parameters? Onderdeel datamodel? 

Op dit moment staan er een aantal opschalings-parameters in de case files, zoals voor de bedrijventerrein-case bijvoorbeeld:

```python
etm_upscale_slider_settings = {
    "share_of_electric_trucks": 100,  # Impacts costs, HV netload, sustainability and selfsufficiency
    "installed_energy_grid_battery": 0,
    "share_of_buildings_with_solar_panels": 0,
    # "fooled_you": -100,  # so you can just add any silly etm_key, it will just be ignored...
}


curve_mapping_for_upscaling = {
    "totalEHGVHourlyChargingProfile_kWh": "totalEHGVHourlyChargingProfile_kWh",
    "totalGridBatteryHourlyChargingProfile_kWh": "totalBatteryHourlyChargingProfile_kWh",
    # "haha": "totalBatteryHourlyChargingProfile_kWh", # so you can just add any silly etm_key, it will just be ignored...
}

payload = Payload(
    actors=actors,
    gridconnections=gridconnections,
    gridnodes=gridnodes,
    policies=policies,
    etm_upscale_sliders=etm_upscale_slider_settings,
    etm_upscale_curve_labels=curve_mapping_for_upscaling,
)
```
Wellicht kunnen we dit voor nu via de json-wildcards toevoegen aan een scenario?

## Enums

### AmbientTempTypeEnum 

-water = "WATER" 

### Production asset type 
-residualheatHT = "RESIDUALHEATHT" 
-residualheatLT = "RESIDUALHEATLT"   

### Conversion asset type: 
-electric_hob = "ELECTRIC_HOB" 
-gas_pit = "GAS_PIT"

### HeatGridTypeEnum 

-lt = "LT" 

(-mt = "MT") 

### HeatingTypeEnum: 

-gasfired_CHPpeak = "GASFIRED_CHPPEAK" 

-lt_residual_heatpump_gaspeak = "LT_RESIDUAL_HEATPUMP_GASPEAK" 

### HousingTypeEnum(Enum): 

highrise = "HIGHRISE" 

 

### ProductionCategoryEnum: 

-residualheat = "RESIDUALHEAT" 

 