# Milsymbol generator wiki
The pages on this wiki describe the functionality and content of the Milsymbol generator as extended by the Military Tactical Graphics Czechia. Some information is valid for the original Milsymbol generator created by spatialillusions as well.

## Documentation of used standards
In this project, we are using the MIL-STD-2525C standard for military symbols, specifically the Military Operation Tactical Graphics section. The relevant specification of this standard can be found on pages 329 - 761 in the following document: http://www.mapsymbs.com/ms2525c.pdf

## Symbol generation
The generator uses a form which prompts the user to input necessary attributes. Here are some examples of JSON and the corresponding symbols they generate:

### Table of symbols

| Image|Json file      | Description  |
| -------------- |:-------------:| :-----:|
|![GFGPGPRS----](https://raw.githubusercontent.com/Military-Tactical-Graphics/milsymbol-generator/master/docs/wiki/examples-stage1/png/GFGPGPRS----.png)|[Special point](https://github.com/Military-Tactical-Graphics/milsymbol-generator/blob/master/docs/wiki/examples-stage1/Json/special_point.json)  | Simply placed point to map using GeoJson. Specifically, it is a "Special point" created in the unitgenerator. |
|![GFGPGPUYA---](https://raw.githubusercontent.com/Military-Tactical-Graphics/milsymbol-generator/master/docs/wiki/examples-stage1/png/GFGPGPUYA---.png)| [Under sea](https://github.com/Military-Tactical-Graphics/milsymbol-generator/blob/master/docs/wiki/examples-stage1/Json/under_sea.json)   |  Simply placed point to map using GeoJson. Specifically, it is a "ANM" created in a unitgenerator from spatial illusions.|
|![GFGPGPWG----](https://github.com/Military-Tactical-Graphics/milsymbol-generator/blob/master/docs/wiki/examples-stage1/png/GFGPGPWG----.png?raw=true)| [Ground zero / ambush](https://github.com/Military-Tactical-Graphics/milsymbol-generator/blob/master/docs/wiki/examples-stage1/Json/ground_zero_ambush.json)   | Combination of two objects, point Ground zero and ambush. Used just as example, not as a real visualization.|
|![GFMPBCB-----](https://github.com/Military-Tactical-Graphics/milsymbol-generator/blob/master/docs/wiki/examples-stage1/png/GFMPBCB-----.png?raw=true)| [Canalize / bridge](https://github.com/Military-Tactical-Graphics/milsymbol-generator/blob/master/docs/wiki/examples-stage1/Json/canalize_bridge.json)   | Combination of two objects, point Bridge and LineString Canalize. Used just as example, not as a real visualization. |
|![GFTPD-------](https://github.com/Military-Tactical-Graphics/milsymbol-generator/blob/master/docs/wiki/examples-stage1/png/GFTPD-------.png?raw=true )| [CFF zone / destroy](https://github.com/Military-Tactical-Graphics/milsymbol-generator/blob/master/docs/wiki/examples-stage1/Json/cff_zone_destroy.json)   | Combination of two objects, point Call for fire zine and destroy. Used just as example, not as a real visualization. |