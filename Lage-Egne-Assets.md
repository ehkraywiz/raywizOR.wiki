# Lage egne assets
Custom assets legger du i `./model/src/main/java/org/openremote/model/custom`. Dette er bare for filstrukturens skyld.

Det viktigste å vite: en attributt / felt skal bare inneholde ett eneste datapunkt. Attributfeltene er laget for å være atomiske, altså du skal ikke kunne splitte dem (Og OR har ingen god måte å splitte dem på uansett). 

Du kan ha en attribut som array, men du får ikke brukt det til å sammenlikne noe. (Igjen, tenk at en attribut skal bare representere én verdi)

**Ordliste**
* Attribut og Felt er det samme bare backend-navnet og frontend-navnet.


## Eksempel
```java
package org.openremote.model.custom;

import jakarta.persistence.Entity;
import org.openremote.model.asset.Asset;
import org.openremote.model.asset.AssetDescriptor;
import org.openremote.model.attribute.MetaItem;
import org.openremote.model.value.AttributeDescriptor;
import org.openremote.model.value.MetaItemType;
import org.openremote.model.value.ValueType;

@Entity
public class RayWizStatisticsAsset extends Asset<RayWizStatisticsAsset> {
    public static final AssetDescriptor<RayWizStatisticsAsset> statisticsAssetAssetDescriptor = new AssetDescriptor<>("eye-circle", "85a34f", RayWizStatisticsAsset.class);

    public static final AttributeDescriptor<String> test = new AttributeDescriptor<>("Hei", ValueType.TEXT, new MetaItem<>(MetaItemType.STORE_DATA_POINTS), new MetaItem<>(MetaItemType.RULE_STATE));

}
```

`@Entity` Må være der

`RayWizStatisticsAsset extends Asset<RayWizStatisticsAsset>` Må ha samme navn som filnavn, legg merke til at den extender seg selv, også viktig.

`AssetDescriptor<>` er objektet som OR grensesnittet (web) bruker til ikon og farge til det nye assettet. Navnet på Assettet kommer fra klassenavnet, og følger reglene nevnt under. [Her](https://pictogrammers.com/library/mdi/category/cellphone-phone/) finner du koder for ikoner du kan bruke. Farge er bare hexkode. Legg også merke til at den referer til sin egen klasse på slutten. Det må følge med.


`psf AttributeDescriptor<>` definerer feltene assettet har. Du kan ha så mange du vil. Her setter du (navn, Valuetype, MetaItems[]...); NB: Navnet på feltet blir defineret av første parameter i `AttributeDescriptor<>("DetteBlirNavnet", ...)` og IKKE av variabelnavnet. Variabelnavnet har ingen funksjon så vidt jeg vet...

## For your information

### Navngivning i OR
Her er noen ting du må vite om navngiving generelt i OR (både assetnavn og feltnavn):
1. Du kan ikke ha mellomrom, ÆØÅ eller andre spesielle tegn. Tenk du er en IBM ingeniør på 70 tallet med ASCII.
2. Navn er slik at: StoreBokstaverDefinererHvorMellomromEr. (Gir "Store Bokstaver Definerer Hvor Mellomrom Er")
3. Får du en feilmelding når du bygger med en ny asset, så er det nesten alltid navn

### Datatyper
De måtte selvfølgelig lage sin egen interface for datatyper. Når du setter ValueType.{type}, så korresponderer det med en "primitive" Java datatype.
De viktigste:
* ValueType.NUMBER = Java.Double
* ValueType.TEXT = Java.String
* ValueType.DATE_AND_TIME = Java.Date (denne er litt iffy i praksis, men den lager ikke build errors)

Jeg ville bare holdt meg til disse (KISS).

### MetaItems
Metaitems er f.eks. AgentLink, "Store Datapoints", Rule State. Hvorav de to siste er de viktigste for å lagre datapunktene og bruke Rules på feltet. 

Dette må gjøres på hver eneste AttributeDescriptor<>!

## Migrering
Hvis du har lagt til en ny attributedescriptor på en asset så er det lurt å legge den til på alle nåværende assets.

F.eks. la oss si vi har lagt til en ny attributt som heter Tidstempel, og fjernet Temperatur på LidarAsset. Da går du inn på openremote -> Enheter -> Asset av typen du endret -> Modify. Der vil du se at attributten som ble fjernet i kildekoden (temperatur i dette eksempelet) har en "slett" knapp, men vit attributtet må strengt talt ikke slettes. **Du må legge til de nye attributtene for å kunne lagre assettet**. Trykk på "Add Attribute" nederst på modify-siden, trykk på feltet hvor det står Custom Attribute og i dropdown-menyen, velg den nye attributten du definerte i kildekoden.