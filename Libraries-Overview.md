The CSX libraries are designed to provide enhanced UI options for creating DSTs. You can use any combination of these libraries for your DST, but you should package them up into a single pair of files to improve loading times. The batch files in the [common/js](https://github.com/ChainsawXIV/DST/tree/master/common/js) and [common/css](https://github.com/ChainsawXIV/DST/tree/master/common/css) directories can facilitate this. The packages currently supported by default are:

* **csx_dd4e_common** ([JavaScript](http://chainsawxiv.github.io/DST/common/js/csx_dd4e_common.js), [CSS](http://chainsawxiv.github.io/DST/common/css/csx_dd4e_common.css)) includes Utils, Edit, List, Tab, Tip, and Import and is designed to support 4th Edition Dungeons & Dragons.

* **csx_exalted_common** ([JavaScript](http://chainsawxiv.github.io/DST/common/js/csx_exalted_common.js), [CSS](http://chainsawxiv.github.io/DST/common/css/csx_exalted_common.css)) includes Utils, Check, Edit, List, Pips, Tab, and Tip and is designed for Exalted and other White Wolf systems.

The combined script and css files can be included directly in your sheet:

	// Include the shared script file
	var includes = document.createElement('script');
	includes.type = 'text/javascript';
	includes.src = 'https://innersecure.net/~omnichr/external/op/dst/js/csx_dd4e_common.js';
	includes.onload = function(){
		// Fix container properties
		csx_firstParentWithClass(csx_opts.defaultContext,'dynamic_sheet_container').style.overflow = 'visible';
		// Set up the editing interface
		csx_opts.setupCallback();
	};
	document.body.appendChild(includes);