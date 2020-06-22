The CSX libraries are designed to provide enhanced UI options for creating DSTs. They're broken up into components which are designed to work together, but are mostly independent, so that you can include only those you intend to use.

# Components

Every component is applied to a page or portion of the page by invoking its function with the parent level element to be modified passed as the `context` parameter. All elements within `context` will be processed.

All elements expect the existence of a variable called `csx_opts` in the global scope, which is an object containing various configuration values, similar to:

	csx_opts = {
		'setupCallback': function(item){chainsawxiv_dd4e_setup(item);},
		'uiContainer': function(){return document;},
		'defaultFieldValue':'',
		'defaultContext':document.getElementById(data.containerId),
		'uiContainer':csx_opts.defaultContext.querySelector('.uicontainer'),
		'isEditable':data.isEditable
	};

## Check Boxes
([JavaScript](https://github.com/ChainsawXIV/DST/blob/master/common/js/csx_check.js), [CSS](https://github.com/ChainsawXIV/DST/blob/master/common/css/csx_check.css))

Converts each element in `context` with the `check` class into a check box type UI element. All `check` elements are expected to be `<span>` elements which are also tagged with the `dsf` and `dsf_[field name]` classes which would cause it to be saved as a text value by default. The element should also be tagged with the `readonly` class, to prevent it from being turned into an editable text field.

You can also include the class `checkDefaultOn` if you want the check mark to be ticked by default.

A check mark is comprised of two nested `<div>` elements, an inner element with the `checkBorder` class, and an out element with the `checkMark` class, and either the `checkOn` or `checkOff` class depending on the status of the check box, both of which are placed within the original `<span>`. Default appearance is defined in the associated CSS file, but can be overridden as desired.

**Field Methods**
* **field.value()** - Returns the current value of the checkbox element.
* **field.render()** - Converts the raw text form of the field to checkbox mode.
* **field.unrender()** - Converts the checkbox back to its raw text form.
* **field.activate()** - Makes the checkbox interactable for the user.
* **field.click()** - Toggles the state of the checkbox.
* **field.onUpdate()** - Callback when toggled. Override as desired.

## Editable Fields
([JavaScript](https://github.com/ChainsawXIV/DST/blob/master/common/js/csx_edit.js), [CSS](https://github.com/ChainsawXIV/DST/blob/master/common/css/csx_edit.css))

Converts each element in `context` with the `dsf` or `edit` classes into an inline editable text field with basic formatting support.

The component expects `csx_opts.uiContainer` to be defined and to contain a formatting button bar with the `formatBar` class, and will not function correctly if it is not provided.

	<div class="formatBar">
		<button type="button" class="boldButton" title="Bold (Ctrl+B)"></button>
		<button type="button" class="italicButton" title="Italic (Ctrl+I)"></button>
		<button type="button" class="underlineButton" title="Underline (Ctrl+U)"></button>
		<button type="button" class="indentButton" title="Indent (Ctrl+Tab)"></button>
	</div>

**Field Methods**
* **field.value()** - Returns the current string value of the editable field.
* **field.render()** - Converts the raw text form of the field to editable mode.
* **field.unrender()** - Converts the field back to its raw text form.
* **field.enable()** - Makes the checkbox interactable for the user.
* **field.activate()** - Activates the field and shows the formatting bar.
* **field.deactivate()** - Deactivates the field and hides the formatting bar.
* **field.update()** - Callback when toggled. Override as desired.
* **field.select()** - Selects all of the text in the field.

## Dynamic Lists
([JavaScript](https://github.com/ChainsawXIV/DST/blob/master/common/js/csx_list.js), [CSS](https://github.com/ChainsawXIV/DST/blob/master/common/css/csx_list.css))

Converts each element in `context` with the `list` class into a dynamic list with items that can be dragged and dropped by the user, support for multiple columns, and so on.

The element in question is expected to be a `<ul>` a class in the form of `list_[list name]` which defines its name for purposes of adding items, and containing several other required elements, similar to:

	<ul class="group list list_mutations">
		<li class="proto item">
			<div class="handle"><div></div></div>
			<span class="edit dslf dslf_mutation fullcolumn singlerow" defaultString="Name">Name</span>
			<span class="tip dslf dslf_tip"></span>
		</li>
		<span class="oldfields hidden">
			[{"mutation":"merit","tip":"merit_tip"},{"mutation":"flaw","tip":"flaw_tip"}]
		</span>
		<span class="dsf dsf_mutations readonly hidden"></span>
	</ul>

The `li` with the `proto` class is the template for each item in the list, and must have the `item` class and contain the `handle` div, which users will click on to drag the item. Editable fields (of whatever type) may be placed here, but use the `dslf` and `dslf_[field name]` classes to define how they will be saved, rather than the standard `dsf` and `dsf_[field name]`.

The `oldfields` element contains a stringified JSON object which is used to convert lists from a previous list system to the new system, and maps each old field to a new field. Each object in the array contains a set of key and value pairs which define a field in the row, allowing multiple lists to be compiled into one. You are unlikely to use this, but should define it - simply make a key value pair for each field in your rows, where key and value are the same.

The final `<span>` within the list is the actual field which will store the data from your list (in the form of a stringified JSON blob). As its classes imply, it is a totally standard text field which is both hidden and read only. Make sure that the field name you use matches the name for the list itself.

Optionally, a list may contain one or more `<div>` elements with class `column` used to arrange the contents into columns. You can include any number of columns, and content will be split between them.

In addition to the lists themselves, the function will convert elements in `context` to buttons for adding list items (with class `add` and `addto_[list name]`), drop zones for deleting them (with class `trash`), a button to auto-balance the items across columns (with class `balance` and `balance_[list name]`), and a button to toggle auto-balancing of content (with class `autobalance` and `autobalance_[list name]`) where applicable.

**Delete Drop Zone**

    <span class="interface trash"></span>

**Add Item Button**

    <span class="interface add addto_mutations" title="Add Merit or Flaw"></span>

**Balance Button**

    <span class="interface balance balance_mutations"></span>

**Autobalance Toggle**

    <span class="interface readonly check dsf dsf_charms_autobalance autobalance autobalance_charms">1</span>

Note that the autobalance toggle uses the `check` UI element outlined above for control, and stores the player's preference for each list with the rest of the sheet. You'll therefore want to include the `check` component if you want to use this option in this way.

**Field Methods**
* **field.load()** - Parses the default string field value and populates the list.
* **field.clear()** - Removes all the items from a list.
* **field.render(** listData **)** - Fills the list with items based on a data object.
* **field.unrender()** - Fills the list's storage field with it's JSON string value.
* **field.addItem(** data **)** - Creates a new item in the list with the provided data.
* **field.makeDragable(** item **)** - Enables dragging for a given list item.
* **contentHeight()** - Returns the height in pixels of the contents of the list.
* **balanceColumns()** - Rebalances the contents of the list over its columns.

**Field Properties**
* **field.lastColumn** - For multi-column lists, the element of the last column.

## Pips Rows
([JavaScript](https://github.com/ChainsawXIV/DST/blob/master/common/js/csx_pips.js), [CSS](https://github.com/ChainsawXIV/DST/blob/master/common/css/csx_pips.css))

Converts each element in `context` with the `pips` class into a row of pips of the type used in White Wolf game systems - numeric scores shown as a number of dots in a row. The maximum number of pips shown is set with the class `pipsRange_[number]`.

Each pip is comprised of two nested `<div>` elements, the outer of which has the classes `pip` and `pipOn` or `pipOff` as appropriate, and the inner of which has the class `pipBorder` and is the ring around the pip.

The component expects `csx_opts.uiContainer` to be defined as an element where its context menu will be set up. There's no need to create the menu in your HTML however - just give it a container to live in.

**Field Methods**
* **field.range()** - Returns the maximum number of pips in the field.
* **field.value()** - Returns the current value of the field.
* **field.render()** - (Re)draws the pips according to the field properties and value.
* **field.unrender()** - Converts the pips back to its raw value form.
* **field.click(** value **)** - Sets the value of the field to the specified value.
* **field.update()** - Callback when modified. Override as desired.

**Field Properties**
* **field.pipThresholds** - An array of integers, the spacing of the pips in pixels.

## Tool Tips
([JavaScript](https://github.com/ChainsawXIV/DST/blob/master/common/js/csx_tip.js), [CSS](https://github.com/ChainsawXIV/DST/blob/master/common/css/csx_tip.css))

Converts each element in `context` with the `tip` class into an icon which the user can click to fill in a tool tip. The tool tip will be shown when hovering over the tip's parent element when it is not editable.

The component expects `csx_opts.uiContainer` to be defined and to contain an element with class `tipBox` which itself contains an element classed `tipArea` and `edit`. These elements are used to show and edit the tool tip, and may look like this:

	<div class="tipBox">
		<div class="contentBox">
			<div class="tipArea edit"></div>
		</div>
	</div>

Editing tool tips is handled through the `edit` component outlined above, so that is a required component if you intend to have user editable tips, though you might use this without it, combined with hard-coded data, to add non-editable tips to elements of your template.

**Field Methods**
* **field.show(** event **)** - Shows the tool tip under the mouse cursor.
* **field.move(** event **)** - Re-positions the tool tip under the mouse cursor.
    * Event's `pageX` and `pageY` properties are the coordinates of the cursor.
* **field.hide()** - Hides the tool tip.

## Sheet Tabs
([JavaScript](https://github.com/ChainsawXIV/DST/blob/master/common/js/csx_tab.js), [CSS](https://github.com/ChainsawXIV/DST/blob/master/common/css/csx_tab.css))

Converts each element in `context` with the `tab` and `tab_[name]` classes into a clickable button which shows a corresponding element with classes `page` and `page_[name]` when clicked, while hiding all other `page` elements. The active tab and page are both assigned the `active` class, for styling purposes.

The component expects there to be a `page` element for every `tab` element, and for there to be one tab (and corresponding page) with the name `crunch`, for defaulting purposes.

**Field Methods**
* **tab.page()** - Returns the name of the tab.
* **tab.activate(** name **)** - Toggles which tab and page are active.

## Utilities
([JavaScript](https://github.com/ChainsawXIV/DST/blob/master/common/js/csx_utils.js), [CSS](https://github.com/ChainsawXIV/DST/blob/master/common/css/csx_utils.css))

Unlike other components, this component does not act on `context` or require `csx_opts`. It contains a single function, `csx_firstParentWithClass( node, class )` which find the first parent of the specified node with the specified class name.

It is used by some sheets to select up the DOM to the container that houses a sheet, and specify formatting options such as `min-width` and `overflow` which are required for a fixed width sheet to display properly in the responsive layout.

## Data Import
([JavaScript](https://github.com/ChainsawXIV/DST/blob/master/common/js/csx_import.js), [CSS](https://github.com/ChainsawXIV/DST/blob/master/common/css/csx_import.css))

This component contains a collection of functions used to import character data from the `dd4e` file format saved by the 4th Edition Dungeons & Dragons character builder program.

The component expects to be referenced directly in the template's HTML, as follows:

	<input name="import_select" class="import_browser" type="file" onchange="csx_importFile();" />
	<span class="import_confirm">Character Imported &#10003;</span>

**Component Functions**
* **csx_importFile()** - Get's the file `import_browser`, parses it into data.
* **csx_applyData(** data **)** - Fills available data into the sheet's fields.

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

To use the components you've selected, you'll need to wait until the script is available (by putting something like the code just above in your sheet's `[slug]_dataPostLoad()` function, then apply them to your sheet with using the callback function you defined there, like so:

	function chainsawxiv_dd4e_setup(context){
		// Provide default context
		if (context == undefined)
			context = csx_opts.defaultContext;
		// Do setup for interfaces
		csx_edit(context);
		csx_tip(context);
		csx_list(context);
		csx_tab(context);
	}

You'll also need to tell all of your elements to pack themselves up and make ready just before your sheet is saved, by adding something like the following to your `[slug]_dataPreSave()` sheet function:

	// Default the context if not set
	var context = csx_opts.defaultContext;

	// Bake everything down to its field values
	var edits = context.querySelectorAll('.dsf:not(.readonly),.edit');
	for (var i = 0; i < edits.length; i++)
		edits[i].unrender();

	var lists = context.querySelectorAll('.list');
	for (var i = 0; i < lists.length; i++)
		lists[i].unrender();	

As a rule, you need to make sure that you `unrender()` every element that has that method, to make sure it can be properly saved.