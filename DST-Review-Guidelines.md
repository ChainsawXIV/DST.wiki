If you are creating or updating a DST, your work will need to be reviewed and approved by a DST moderator. Moderators are _not_ automatically notified of your submissions, so you should send a direct message to [ChainsawXIV](https://www.obsidianportal.com/profile/ChainsawXIV) via the OP messaging system (not the forums) to make him aware of your submission.

Note that DST review is performed by volunteers, and while we'll do our best to review promptly, it may take a little time (commonly until the following weekend, but sometimes longer depending on what's going on in people's lives) for someone to look at your work. If you have an urgent need, note it in your message.

# Review Process

Before approving your template, a DST moderator will review your code for technical considerations, perform basic tests on your sheet's functionality within a test campaign, and ask you to resolve any issues discovered. That said, it's our expectation that you have functionally tested your sheet against the requirements below, as well as testing out any custom functionality you've included - in short, you're responsible for finding and fixing your own bugs.

## Code Review

The reviewer will go to your sheet's entry on the [template list](https://www.obsidianportal.com/dynamic_sheet_templates), and review your submitted code ([example](https://www.obsidianportal.com/dynamic_sheet_templates/2)) and update notes (where applicable) for compliance with technical requirements:

### HTML Standards

* The code must be HTML 4.01 Transitional [valid](https://validator.w3.org/#validate_by_input) with no missing or extra end tags.
    * Other errors and warnings are usually fine, as long as they don't break the page flow.
* The code may not contain `<head>`, `<html>`, or `<body>` tags, since it will be embedded.
* The code may not contain `<script>` tags or load any external files except images.
* The code should not be [minified](https://en.wikipedia.org/wiki/Minification_(programming)), and should be in a generally human-readable state.

### CSS Standards

* The code must be [validated](http://csslint.net/) and should contain no Errors (Warnings are fine).
* All CSS classes must be name-spaced with `div.[slug]` to contain them to the sheet itself.
* Any external resources included via `@import` must come from a public, trusted source.
    * [Google web fonts](https://fonts.google.com/) may be used in this way, but other font sources should be vetted.
    * [Common source files](https://github.com/ChainsawXIV/DST/tree/master/common) may be referenced from this repository directly ([example](https://chainsawxiv.github.io/DST/common/css/csx_exalted_common.css)).
    * An individual sheet's CSS should be provided directly, not linked externally.
    * Contact [ChainsawXIV](https://www.obsidianportal.com/profile/ChainsawXIV) via OP's messaging system for review of other sources.
* The code should not be minified, and should be in a generally human-readable state.

### JS Standards

* The code must be [validated](http://esprima.org/demo/validate.html) for basic syntax and integrity and should contain no Errors.
* All function names must be prepended with the slug to avoid collision with other scripts.
* No external scrips may be included, except from this repository or another trusted source.
    * Look for the creation of any `script` elements, and any non-image URLs in the source code.
    * Common shims, frameworks, and so on are explicitly not allowed, for compatibility reasons.
    * Contact [ChainsawXIV](https://www.obsidianportal.com/profile/ChainsawXIV) via OP's messaging system for review of prospective sources.
* The code should not be minified, and should be in a generally human-readable state.


## Functional Review

