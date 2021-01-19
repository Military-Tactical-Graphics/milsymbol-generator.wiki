# Milsymbol generator wiki
The pages on this wiki describe the functionality and content of the Milsymbol generator as extended by the Military Tactical Graphics Czechia. Some information is valid for the original Milsymbol generator created by spatialillusions as well.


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

### General GeoJSON syntax
The outernmost tag for all diagrams is a `FeatureCollection`, which contains individual features with properties and geometry. A Feature collection may include only one feature, as seen on this abstract example:
```
{
    "type": "FeatureCollection",
    "features": [
        {
            "type": "Feature",
            "properties": {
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