The CSX libraries are designed to provide enhanced UI options for creating DSTs. You can use any combination of these libraries for your DST, but you should package them up into a single pair of files to improve loading times. The batch files in the [common/js](https://github.com/ChainsawXIV/DST/tree/master/common/js) and [common/css](https://github.com/ChainsawXIV/DST/tree/master/common/css) directories can facilitate this. The packages currently supported by default are:

* [csx_dd4e_common.js](https://github.com/ChainsawXIV/DST/tree/master/common/js/csx_dd4e_common.js) and [csx_dd4e_common.css](https://github.com/ChainsawXIV/DST/tree/master/common/css/csx_dd4e_common.css) (Utils, Edit, List, Tab, Tip, Import)
* [csx_dd4e_common.js](https://github.com/ChainsawXIV/DST/tree/master/common/js/csx_dd4e_common.js) and [csx_dd4e_common.css](https://github.com/ChainsawXIV/DST/tree/master/common/css/csx_dd4e_common.css) (Utils, Check, Edit, List, Pips, Tab, Tip)

The combined script and css files can be included directly in your sheet:

