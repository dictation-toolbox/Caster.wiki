# Element, programming helper

**This feature is deprecated. Very soon, Caster will use Veldicott-style fuzzy string matching and Element will become nothing more than a viewer for scanned symbols.**

**Contents**
* [Rationale](#rationale)
* [How It Works](#how-it-works)
* [Commands](#commands)
* [Requirements](#requirements)
* [Planned Features](#planned-features)

***


## Rationale
Element is a tool intended to assist with difficult to type, difficult to say variable/method/import names. For example, at my last job, an often used variable name was "isctsh", which stood for "issue certificate shares". Other projects, like [VoiceCoder](https://groups.yahoo.com/neo/groups/VoiceCoder/info), tend to use string formatting functions in order to name variables, like this:

"camel issue certificate shares" --> "issueCertificateShares"

That's great if you can write all your own code, but not so great if you have to work with other people's code. Element handles the problem of arcane variable names by simply making a list of them and allowing you to choose which one you want. 

## How It Works

1. It scans all the files in a directory of your choosing and makes a list of either all variable names (default) or all variable names that Dragon doesn't recognize as words (strict mode). Important: you must tell it which file types to scan by providing a comma separated list of file extensions in the Extensions box before scanning. Spaces don't matter.
2. It then sits on the right side of the screen, always on top, and switches files when you switch files in your IDE, displaying the list of scanned variable names. (In order for this functionality to work, your IDE does have to display the file name of the open file in the window title. I know this isn't always the case and plan to add manual switching.)
3. You can insert them at the cursor by simply saying their number on the list. So, if "isctsh" was number five, to type "isctsh", you would simply say "get five".

## Commands
Sorcery comes with a set of commands to control Element. They are in _element.py, and are as follows.
* "scroll to \<n\>": Scrolls to the nth item in the list.
* "get \<n\>": Prints the nth item in the list.
* "sticky list \<n\> to \<n2\>": Makes the nth item in the list the n2th item in the sticky list.
* "sticky copy [\<n\>]": Makes the highlighted word in the text editor the nth item in the sticky list.
* "add word": Adds the highlighted word in the text editor to the list.
* "remove word \<n\>": Removes the nth item from either the list or the sticky list.
* "search": Focuses the search box. Search box does nothing yet.
* "extensions": Focuses the extensions box.
* "scan new": Allows user to select a folder to scan; then scans the folder.
* "change directory": Focuses the directory select box.
* "rescan directory": Re-scans the currently selected directory.
* "filter strict": Re-scans the currently selected directory in strict mode.

## Requirements
Element requires Bottle and Cherrypy. Both of these dependencies are covered in the [Sorcery easy install directions](http://explosionduck.com/ds/).

## Planned Features
* Aliasing: being able to say "issue certificate shares" rather than "get five" to insert the text "isctsh".
* Search box, or some other way of dealing with long lists. I am open to suggestions here.
* Manual file switching.