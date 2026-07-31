Niloofar Montazeri's homepage
https://niloomon.github.io


How to edit the page
--------------------

Edit index.md.  That is the only file with content in it; everything else is
machinery.  It is plain markdown, and the notes at the bottom of the file show
how to write lists, links, colored text and so on.

The title that shows in the browser tab comes from title.txt.


How to preview it
-----------------

   ./show

This converts index.md to index.html and opens it in Safari.  Nothing is
published yet, so preview as often as you like.

To preview another page:  ./show somepage.md


How to publish it
-----------------

   ./update

This converts every .md file in the folder to .html and pushes everything to
GitHub, which publishes it at https://niloomon.github.io within a minute.

To use your own commit message:  ./update "Add new paper"


Folders
-------

   images/      pictures used in the page
   downloads/Papers/  the paper pdfs linked from the publication list

The rest of the files in the folder are machinery: md2html does the markdown to
html conversion, template.html is the page skeleton it fills in, and
styling.css and styling.js give the page its look.


Setup on a new machine
----------------------

The scripts need pandoc.  On macOS:

   brew install pandoc

If brew is not installed, get it from https://brew.sh first.

If the scripts do not run, make them executable once:

   chmod +x md2html show update
