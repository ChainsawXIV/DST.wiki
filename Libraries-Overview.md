The CSX libraries are designed to provide enhanced UI options for creating DSTs. They're broken up into components which are designed to work together, but are mostly independent, so that you can include only those you intend to use.

# Components

## Check Boxes
([JavaScript](https://github.com/ChainsawXIV/DST/blob/master/common/js/csx_check.js), [CSS](https://github.com/ChainsawXIV/DST/blob/master/common/css/csx_check.css))

Converts each element in `context` with the `check` class into a check box type UI element. All `check` elements are expected to be `<span>` elements which are also tagged with the `dsf` and `dsf_[field name]` classes which would cause it to be saved as a text value by default.

A check mark is comprised of two nested `<div>` elements, an inner element with the `checkBorder` class, and an out element with the `checkMark` class, and either the `checkOn` or `checkOff` class depending on the status of the check box, both of which are placed within the original `<span>`. Default appearance is defined in the associated CSS file, but can be overridden as desired.

**Field Methods**
* **field.value()** - Returns the current value of the checkbox element.
* **field.render()** - Converts the raw text form of the field to checkbox mode.
* **field.unrender()** - Converts the checkbox back to its raw text form.
* **field.activate()** - Makes the checkbox interactable for the user.
* **field.click()** - Toggles the state of the checkbox.
* **field.onUpdate()** - Callback when toggled. Override as desired.

## Editable Fields

## Data Import

## Dynamic Lists

## Pips Rows

## Sheet Tabs

## Tool Tips

## Utilities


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

