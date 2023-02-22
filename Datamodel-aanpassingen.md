
* Flinkelijst
* Grote lijst hoor


```json
{
    "hallo": "world"
} 

```

Copy-paste uit word:

Nieuwe energy assets 

Elektrolyser 

Curtailer 

Nieuwe assets buurtelektrificatie? ElectricHOB, GasHOB 

Nieuwe assets TVW? TransportBuffer bij GridNodeHeat? 

 

Contracten 

Nieuwe structuur; delivery, connection, transport en tax contracten, met elk eigen attributen 

 

Aanpassingen actoren (attributen) 

Attribuut parentActor vervalt 

‘Type’ wordt 'group’ (voor actor-groepen in kostenmodule) -> dit is eigenlijk een enum, maar wel met verschillende opties per case. Waar vast te leggen? 

Optioneel attribuut ‘subgroup’ toevoegen aan actor. (voor actor-kosten module) 

 

ETM-opschalings parameters? Onderdeel datamodel? 

 

Wijzigingen datamodel 

  

Vanaf hier toevoegingen Jorrit: 

-Extra production asset type (heat producer asset) met delivery temperature, 

-Extra consumption asset Electric Hob, 

-DieselVehicle 

-Gridnodes met energy assets. 

  

-Enums: 

-Conversion asset types: 

-diesel_vehicle = "DIESEL_VEHICLE" 

-methane_chp = "METHANE_CHP" 

-heat_pump_water = "HEAT_PUMP_WATER" 

  

-AmbientTempTypeEnum 

    -water = "WATER" 

  

-Production asset type 

    -residualheatHT = "RESIDUALHEATHT" 

    -residualheatLT = "RESIDUALHEATLT" 

  

-Consumption asset type: 

-electric_hob = "ELECTRIC_HOB" 

  

  

-HeatGridTypeEnum 

-lt = "LT" 

(-mt = "MT") 

  

  

-HeatingTypeEnum: 

-gasfired_CHPpeak = "GASFIRED_CHPPEAK" 

-lt_residual_heatpump_gaspeak = "LT_RESIDUAL_HEATPUMP_GASPEAK" 

  

  

-HousingTypeEnum(Enum): 

highrise = "HIGHRISE" 

  

-housegridconnection:  

     -smart_assets = SmartAssetsEnum.false 

     -pricelevel_low_dif_from_avg_eurpkWh = 0.02 

     -pricelevel_high_dif_from_avg_eurpkWh = 0.01 

  

-ProductionCategoryEnum: 

-residualheat = "RESIDUALHEAT" 

 