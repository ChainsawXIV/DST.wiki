The CSX libraries are designed to provide enhanced UI options for creating DSTs. You can use any combination of these libraries for your DST, but you should package them up into a single pair of files to improve loading times. The batch files in the [common/js](https://github.com/ChainsawXIV/DST/tree/master/common/js) and [common/css](https://github.com/ChainsawXIV/DST/tree/master/common/css) directories can facilitate this. The packages currently supported by default are:

* csx_dd4e_common (Utils, Edit, List, Tab, Tip, Import) [js](http://chainsawxiv.github.io/DST/common/js/csx_dd4e_common.js) [css](http://chainsawxiv.github.io/DST/common/css/csx_dd4e_common.css)
* csx_dd4e_common (Utils, Check, Edit, List, Pips, Tab, Tip) [js](http://chainsawxiv.github.io/DST/common/js/csx_exalted_common.js) [css](http://chainsawxiv.github.io/DST/common/css/csx_exalted_common.css)

The combined script and css files can be included directly in your sheet:

