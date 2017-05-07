The CSX libraries are designed to provide enhanced UI options for creating DSTs. They're broken up into components which are designed to work together, but are mostly independent, so that you can include only those you intend to use.

# Components



# Common Files

You can use any combination of these libraries for your DST, but you should package them up into a single pair of files to improve loading times. The batch files in the [common/js](https://github.com/ChainsawXIV/DST/tree/master/common/js) and [common/css](https://github.com/ChainsawXIV/DST/tree/master/common/css) directories can facilitate this. The packages currently supported by default are:

* **csx_dd4e_common** ([JavaScript](https://chainsawxiv.github.io/DST/common/js/csx_dd4e_common.js), [CSS](https://chainsawxiv.github.io/DST/common/css/csx_dd4e_common.css)) includes Utils, Edit, List, Tab, Tip, and Import and is designed to support 4th Edition Dungeons & Dragons.

* **csx_exalted_common** ([JavaScript](https://chainsawxiv.github.io/DST/common/js/csx_exalted_common.js), [CSS](https://chainsawxiv.github.io/DST/common/css/csx_exalted_common.css)) includes Utils, Check, Edit, List, Pips, Tab, and Tip and is designed for Exalted and other White Wolf systems.

# Including Files

To use these libraries, you will need to include both the JS and CSS file(s) for the components you want to use. This can be done easily enough by importing them directly from GitHub in your sheet's script and CSS pages:

**JavaScript Include**

	var includes = document.createElement('script');
	includes.type = 'text/javascript';
	includes.src = 'https://chainsawxiv.github.io/DST/common/js/csx_dd4e_common.js';
	includes.onload = function(){
		// Callback to use what you just loaded
		csx_opts.setupCallback();
	};
	document.body.appendChild(includes);

**CSS Include**

	@import url(https://chainsawxiv.github.io/DST/common/css/csx_dd4e_common.css);

# Configuration

