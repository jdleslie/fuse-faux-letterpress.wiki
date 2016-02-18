Each slide in Apple Keynote corresponds to a press plate. Keynote offers
adequate layout for simple typography-driven designs (e.g. traditional wedding
invitations).

## Save Your Work!

Be sure to use Dropbox or some other versioning system, as Keynote 6.5 often
fails to save changes (a system reboot resolves the error, but is intensely
annoying to be unable to save). We've also had issues with Keynote corrupting
its own .key file when saving (Dropbox versioning helps with this issue)

## Document Setup

1. Configure Keynote to use [points] as unit of measure, there are 72 of
    them in a printed inch in Keynote ([Knuth would disagree][tex_point], but 1/72 is what was later standardized in Postscript)
2. Set page size to be the size of the parent sheet, in our case this is
    792 pt by 612 pt for Letter size pieces of paper.
    * It is OK to print all the way to the edge of the page, and might
        even be desirable to do so for alignment/registration purposes
    * Best to choose a size that your own printer can produce at 100% (no
        scaling) makes it easier to proof the design and align pieces of
        photopolymer on the press plate (arrange them on the printed copy)

## Plate Design

2. All printable details must be black. Keynote does not support CMYK
    (process) color, but rgb(0,0,0) works fine in practice
3. Use vector graphics. Boxcar seems to rasterize the uploaded PDF file at
    1200 dpi during the proofing (order approval) process
4. Avoid floating point measurements. Like many graphics programs, Keynote has
    rounding issues when positions and dimensions have decimal point. It is not
    so diffiult to limit design for a type-heavy wedding invitation to rounding
    point measurements
5. Use [Master Slides][keynote_master] to outline printed materials on the
    parent sheet.
    * We used a light gray to outline the final cut sheets during
        design phase
    * Deleted the gray outlines from the slide master to produce a final PDF for
        Boxcar

## Prepare PDF for Boxcar
Convert fonts to outlines, per [Boxcar guidelines][boxcar_plate_guidelines]
using [Ghostscript] (easily installed using [homebrew]):

```
gs -sDEVICE=ps2write -dNOCACHE -sOutputFile=- -q -dBATCH -dNOPAUSE -dQUIET invite.pdf -c quit | ps2pdf - invite-outline.pdf
```

* Run command in Terminal from directory where `invite.pdf` resides, or specify
    full path to both files
* Converts input PDF file named `invite.pdf` to output PDF file called
    `invite-outline.pdf`

In the above example, the `invite-outline.pdf` file is ready to upload as part
of a Boxcar plate order.

## Alternatives
* **Adobe Illustrator and InDesign** are designed to do this type of design.
Use them if you have the means
* **Powerpoint** works just as well, but only recent versions produce PDF files and absolute positioning (using X and Y coordinates) is annoying in most versions of the application.
* **Inkscape** is an open source clone of Adobe Illustrator that creates SVG (and PDF) files. I tried to use it, but it's [terrible rounding issues with any unit that is not a pixel][inkscape_units] (e.g. point, inch, mm) drove me to distraction. Likely my plates would still look OK if Inkscape renders a line specified to be "2pt" wide as 1.98999pt after rotating a design element by 360 degrees (and so on, these errors cascade and compound). I wanted to love Inkscape (and surely these errors will be addressed someday), but am not confident that it is ready to replace Illustrator yet. (2016 update: it is still not great, but no more floating point issues!)


[points]: http://en.wikipedia.org/wiki/Point_(typography)
[tex_point]: http://tex.stackexchange.com/questions/21758/globally-redefining-1-pt-to-1-72-in-postscript-point-and-other-similar-changes
[postscript]: http://en.wikipedia.org/wiki/PostScript
[boxcar_plate_guidelines]: http://www.boxcarpress.com/letterpress-design-tips/
[ghostscript]: http://en.wikipedia.org/wiki/Ghostscript
[homebrew]: http://brew.sh
[keynote_master]: http://support.apple.com/kb/PH6267
[inkscape_units]: http://inkscape.13.x6.nabble.com/Units-in-Inkscape-td4971507.html

