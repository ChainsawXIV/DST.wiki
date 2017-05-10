If you are creating or updating a DST, your work will need to be reviewed and approved by a DST moderator. Moderators are _not_ automatically notified of your submissions, so you should send a direct message to [ChainsawXIV](https://www.obsidianportal.com/profile/ChainsawXIV) via the OP messaging system (not the forums) to make him aware of your submission.

Note that DST review is performed by volunteers, and while we'll do our best to review promptly, it may take a little time (commonly until the following weekend, but sometimes longer depending on what's going on in people's lives) for someone to look at your work. If you have an urgent need, note it in your message.

# Review Process

Before approving your template, a DST moderator will review your code for technical considerations, perform basic tests on your sheet's functionality within a test campaign, and ask you to resolve any issues discovered. That said, it's our expectation that you have functionally tested your sheet against the requirements below, as well as testing out any custom functionality you've included - in short, you're responsible for finding and fixing your own bugs.

## Core Standards
There are a few high level standards which every DST should meet, even before considering any technical or functional factors. Prospective authors should review these before starting work, and DST moderators should check these standards before anything else. Some of these standards may be waved at the moderators' discretion, but generally will not be.

* The new DST should be meaningfully different from any existing DSTs for the system.
    * If fixes are needed to an existing DST, a new author can adopt that template instead.
* Authors creating a DST based on another author's work should seek permission from them.
    * In the event that the original author doesn't respond, silence may be taken as consent.
* DSTs should be created for use by everyone, not just use in the author's own campaign.
* Every DST requires a unique slug from all other DSTs (this requirement is not optional).

## Code Review

The reviewer will go to your sheet's entry on the [template list](https://www.obsidianportal.com/dynamic_sheet_templates), and review your submitted code ([example](https://www.obsidianportal.com/dynamic_sheet_templates/2)) and update notes (where applicable) for compliance with technical requirements:

### HTML Standards

* The code must be HTML 4.01 Transitional [valid](https://validator.w3.org/#validate_by_input) with no missing or extra end tags.
    * Other errors and warnings are usually fine, as long as they don't break the page flow.
* The code may not contain `<head>`, `<html>`, or `<body>` tags, since it will be embedded.
* The code may not contain `<script>` tags or load any external files except images.
* The code must not contain or rely upon the use of the `id` property on any tags.
* The code should not be [minified](https://en.wikipedia.org/wiki/Minification_(programming)), and should be in a generally human-readable state.
* The `dsf_name`, `dsf_player`, `dsf_campaign`, `dsf_dst_author`, and `dsf_bio` fields must exist.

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
    * Look for the creation of `script` elements, and any non-image URLs in the source code.
    * Common shims, frameworks, and so on are never allowed, for compatibility reasons.
    * Contact [ChainsawXIV](https://www.obsidianportal.com/profile/ChainsawXIV) via OP's messaging system for review of prospective sources.
* The code should not be minified, and should be in a generally human-readable state.

## Functional Review

Once code review has been completed, and any issues have been resolved, the template should undergo a cursory hands-on review to check for any problematic layout issues, obviously broken functionality, and so on. DST moderators (as well as a DST's author) can use non-approved DSTs, so it is _not_ necessary to approve a DST before performing these checks.

Functional review should be performed in a clean test campaign, with no custom CSS, no width override setting, and generally no configuration changes at all aside from setting the game system. All DSTs are expected to function in this baseline, not just in the context of the author's (or any other user's) custom campaign site.

### Review Process

* The sheet should be checked to make sure it remains inside its allotted page space.
* The fields on the sheet should be filled out, saved, and check to make sure it works.
    * Fill each field with a unique value, to make sure there are no name collisions.
* Any custom functionality (calculated fields, lists, etc.) should work as expected.

## Updated Sheets

If the submission being reviewed is an update to an existing sheet, the DST moderator will also need to ensure that the update doesn't cause users of the previous version to lose data. To enable this, the author should provide a link to a character saved using the previous version which has _not_ been saved with the updated sheet, and the reviewer should confirm that all of the data is loaded.

Because it is not possible for either a moderator or a DST's author to use the previous sheet version once an update has been submitted, this step requires preparation on the part of the DST's author, or the cooperation of a third user. In light of this, a moderator may wave this check if he or she is satisfied the update wouldn't have impacted saving and loading of data. No actual data loss is acceptable however.