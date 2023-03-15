## Voorgestelde aanpassingen datamodel n.a.v. integratietests met AnyLogic

Hieronder enkele wijzigingen op basis van errors in AnyLogic met jsons uit het CMS-endpoint t.g.v. datamodel.

###  Cooking conversion assets - Category
-> GAS_PIT (en waarschijnlijk ook EHOB) asset **Category** = **CONVERSION** i.p.v. **GENERIC**

### Gridconnection Category enum
Gridconnection category: "DISTRICT_HEATING", bestaat niet in het model, daar heet het DISTRICTHEATING (net zoals RESIDUALHEAT zonder undercore)

### Heat Conversion assets: veldnaam aanpassing
Geldt denk ik voor alle subtypen van heatConversion assets:
"deliveryTemp_degc" in de json-file -> "deliveryTemp_degC" (met hoofdletter C).

Anders pakt het model het niet op, en inconsistent met andere xTemp_degC's-velden.