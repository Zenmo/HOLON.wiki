# Voorgestelde aanpassingen datamodel n.a.v. integratietests met AnyLogic

## Aanpassing Cooking conversion assets: meegegeven Category klopt niet
-> GAS_PIT (en waarschijnlijk ook EHOB) asset **Category** = **CONVERSION** i.p.v. **GENERIC**

## Kleine aanpassing enum Gridconnection Category:
Gridconnection category: "DISTRICT_HEATING", bestaat niet in het model, daar heet het DISTRICTHEATING (net zoals RESIDUALHEAT zonder undercore)

## Alle subtypen Heat Conversion assets: veldnaam aanpassing
"deliveryTemp_degc" in de json-file -> "deliveryTemp_degC"

Anders pakt het model het niet op, en inconsistent met andere xTemp_degC's-velden.