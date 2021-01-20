# Milsymbol generator wiki
The pages on this wiki describe the functionality and content of the Milsymbol generator as extended by the Military Tactical Graphics Czechia. Some information is valid for the original Milsymbol generator created by spatialillusions as well.

**Contents**
- [Milsymbol generator wiki](#milsymbol-generator-wiki)
  * [Documentation of used standards](#documentation-of-used-standards)
  * [Symbol generation](#symbol-generation)
    + [Table of sample symbols](#table-of-sample-symbols)
    + [SIDC ("sidc") ID code specification](#sidc---sidc---id-code-specification)
    + [General GeoJSON syntax](#general-geojson-syntax)
<!-- <small><i><a href='http://ecotrust-canada.github.io/markdown-toc/'>Table of contents generated with markdown-toc</a></i></small> -->

## Documentation of used standards
In this project, we are using the MIL-STD-2525C standard for military symbols, specifically the Military Operation Tactical Graphics section. The relevant specification of this standard can be found on pages 329 - 761 in the following document: http://www.mapsymbs.com/ms2525c.pdf

## Symbol generation
The generator uses a form which prompts the user to input necessary attributes.  Here are some examples of GeoJSON and the corresponding symbols they generate:

### Table of sample symbols

| Image|JSON file      | Description  | Parametres  |
| -------------- |:-------------:| :-----:|:-----:|
|![GFGPGPRS----](https://raw.githubusercontent.com/Military-Tactical-Graphics/milsymbol-generator/master/docs/wiki/examples-stage1/png/GFGPGPRS----.png)|[Special point](https://github.com/Military-Tactical-Graphics/milsymbol-generator/blob/master/docs/wiki/examples-stage1/Json/special_point.json)  | A single placed point to map using GeoJson. <br /> Specifically, it is a "Special point" created in the unitgenerator, <br /> with FunctionID: `GENERAL - POINTS - REFERENCE POINT - SPECIAL POINT` |  <ul><li>Parameters</li><ul><li>`"sidc"`: ID specifying diagram type</li><li>`"distance"`: the size of the space on the map</li></ul><li>Coordinates</li><ul><li>Longitude</li><li>Latitude</li></ul>|
|![GFGPGPUYA---](https://raw.githubusercontent.com/Military-Tactical-Graphics/milsymbol-generator/master/docs/wiki/examples-stage1/png/GFGPGPUYA---.png)| [Under sea](https://github.com/Military-Tactical-Graphics/milsymbol-generator/blob/master/docs/wiki/examples-stage1/Json/under_sea.json)   |  S single placed point to map using GeoJson. Specifically, it is an "ANM" created in the unitgenerator, <br />FunctionID: `GENERAL - POINTS - UNDER SEA WARFARE - SONOBUOY`|  <ul><li>Parameters</li><ul><li>`"sidc"`: ID specifying diagram type</li><li>`"distance"`: the size of the space on the map</li></ul><li>Coordinates</li><ul><li>Longitude</li><li>Latitude</li></ul>|
|![GFGPGPWG----](https://github.com/Military-Tactical-Graphics/milsymbol-generator/blob/master/docs/wiki/examples-stage1/png/GFGPGPWG----.png?raw=true)| [Ground zero / ambush](https://github.com/Military-Tactical-Graphics/milsymbol-generator/blob/master/docs/wiki/examples-stage1/Json/ground_zero_ambush.json)   | Combination of two objects, point Ground zero and ambush. Used just as example, not as a real visualization. Multiple coordinations are used for specification anchor points described in [Nato Documentation](https://github.com/Military-Tactical-Graphics/milsymbol-generator/blob/master/docs/assignment%20materials/NATO%20interface%20standard%20documentation.pdf),<br />FunctionID: `GENERAL - POINTS - WEAPON - GROUND ZERO`|<ul><li>Parameters</li><ul><li>`"sidc"`: ID specifying diagram type</li><li>`"size"`: attribute specifying the size of the marker on the map</li></ul><li>Coordinates</li><ul><li>Longitude</li><li>Latitude</li></ul>|
|![GFMPBCB-----](https://github.com/Military-Tactical-Graphics/milsymbol-generator/blob/master/docs/wiki/examples-stage1/png/GFMPBCB-----.png?raw=true)| [Canalize / bridge](https://github.com/Military-Tactical-Graphics/milsymbol-generator/blob/master/docs/wiki/examples-stage1/Json/canalize_bridge.json)   | Combination of two objects, point Bridge and LineString Canalize. Used just as example, not as a real visualization. Multiple coordinations are used for specification anchor points described in [Nato Documentation](https://github.com/Military-Tactical-Graphics/milsymbol-generator/blob/master/docs/assignment%20materials/NATO%20interface%20standard%20documentation.pdf),<br /> FunctionID: `CROSSING SITE/WATER CROSSING - BRIDGE OR GAP`|<ul><li>Parameters</li><ul><li>`"sidc"`: ID specifying diagram type</li><li>`"size"`: attribute specifying the size of the marker on the map</li></ul><li>Coordinates</li><ul><li>Longitude</li><li>Latitude</li></ul>|
|![GFTPD-------](https://github.com/Military-Tactical-Graphics/milsymbol-generator/blob/master/docs/wiki/examples-stage1/png/GFTPD-------.png?raw=true )| [CFF zone / destroy](https://github.com/Military-Tactical-Graphics/milsymbol-generator/blob/master/docs/wiki/examples-stage1/Json/cff_zone_destroy.json)   | Combination of two objects, point Call for fire zine and destroy. Used just as example, not as a real visualization. Multiple coordinations are used for specification anchor points described in [Nato Documentation](https://github.com/Military-Tactical-Graphics/milsymbol-generator/blob/master/docs/assignment%20materials/NATO%20interface%20standard%20documentation.pdf), <br /> FunctionID: `DESTROY`|<ul><li>Parameters</li><ul><li>`"sidc"`: ID specifying diagram type</li><li>`"distance"`: the size of the space on the map</li><li>`"uniqueDestination"`: ID specifying exact location on the map </li></ul><li>Coordinates</li><ul><li>Longitude</li><li>Latitude</li></ul>|

### SIDC ("sidc") ID code specification
The SIDC codes are 12 character long identifiers of each feature in the generated diagrams. Detailed information on the codes is available in the [relevant documentation](), but the general classifications may be abstracted using the keys in the following table:

| Character number | Type | Value |
| --- | --- | --- |
| 1 | en: Coding scheme <br> cz: Druh operace | S - Warfighting <br> I - Intelligence <br> O - Stability Operations <br> E - Emergency |
| 2 | en: Affiliation <br> cz: Příslušnost | P - Pending <br> U - Unknown <br> A - Assumed Friend <br> F - Friend <br> N - Neutral <br> S - Suspect <br> H - Hostile <br> G - Exercise Pending <br> W - Exercise Unknown <br> D - Exercise Friend <br> L - Exercise Neutral <br> M - Exercise Assumed Friend <br> J - Joker <br> K - Faker <br> O - None Specified |
| 3 | en: Battle Dimension  <br> cz: Druh sil | **If** **_Coding scheme_** **is S or I:** <br> P - Space <br> A - Air <br> G - Ground <br> S - Sea  Surface <br> U - Sea SubsurfaceF - Special Operations Forces <br>  <br> **If** _**Coding scheme**_ **is O:**  <br> V - Violent Activities <br> L - Locations <br> O - OperationsI - Items <br> P - Individual <br> G - Nonmilitary Group or Organization <br> R – Rape <br>  <br> **If** _**Coding scheme**_ **is E:**  <br> I - Incident <br> N - Natural Events <br> O - Operations <br> F - Infrastructure |
| 4 | en: Status <br> cz: Status | A - Anticipated/Planned <br> P - Present <br> C - Present/Fully Capable <br> D - Present/Damaged <br> X - Present/Destroyed <br> F - Present/Full to Capacity |
| 5-10 | en: Function ID <br> cz: Druh vojska | (Hundreds of options) |
| 11 | en: Symbol Modifier 1 <br> cz: Bližší upřesnění typu | A - Headquarters <br> B - Task Force HQ <br> C - Feint Dummy HQ <br> D - Feint Dummy/Task Force HQ <br> E - Task Force <br> F - Feint Dummy <br> G - Feint Dummy/Task Force <br> H - InstallationM - Mobility <br> N - Towed Array |
| 12 | en: Symbol Modifier 2 <br> cz: Úroveň C2 | A - Team/Crew <br> B - Squad <br> C - Section <br> D - Platoon/Detachment <br> E - Company/Battery/Troop <br> F - Battalion/Squadron <br> G - Regiment/Group <br> H - Brigade <br> I - Division <br> J - Corps/Mef <br> K - Army <br> L - Army Group/Front <br> M - Region <br> N – Command <br>  <br> **If** _**Symbol Modifier 1**_ **is M:** <br> O - Wheeled/Limited <br> P - Wheeled <br> Q - Tracked <br> R - Wheeled and Tracked <br> S - Towed <br> T - Rail <br> U - Over the Snow <br> V - Sled <br> W - Pack Animals <br> Y - Barge <br> Z – Amphibious <br>  <br> **If** _**Symbol Modifier 1**_ **is N:**  <br> S - Towed Array (Short) <br> L - Towed Array (Long) |

### General GeoJSON syntax
The outermost tag for all diagrams is a `FeatureCollection`, which contains individual features with properties and geometry. A Feature collection may include only one feature, as seen on this abstract example:
```
{
    "type": "FeatureCollection",
    "features": [
        {
            "type": "Feature",
            "properties": {
                "sidc": xxxxxxxxxxxx,
                "property 1": xxx,
                "property 2": xxx,
                ...
            },
            "geometry": {
                "type": "Point",
                "coordinates": [
                        longitude,
                        latitude
                ]
            }
        }
    ]
}
```
Or it could be a combination of several features, like in this abstract example with two features:
```{
    "type": "FeatureCollection",
    "features": 
    [
            {
            "type": "Feature",
            "properties": {
                "sidc": xxxxxxxxxxxx,
                "property 1": xxx,
                "property 2": xxx,
                ...
            },
            "geometry": {
                    "type": "LineString",
                    "coordinates": [
                        [
                            longitude,
                            latitude
                        ],
                        [
                            longitude,
                            latitude
                        ],
                        [
                            longitude,
                            latitude
                        ]
                    ]
                }
            },
            {
                "type": "Feature",
                "properties": {
                    "sidc": xxxxxxxxxxxx,
                    "property 1": xxx,
                    "property 2": xxx,
                    ...
                },
                "geometry": {
                    "type": "Point",
                    "coordinates": [
                            longitude,
                            latitude
                    ]
                }
            }
        

    ]
}
```