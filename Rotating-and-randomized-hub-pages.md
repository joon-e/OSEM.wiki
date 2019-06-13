# Rotating and randomized hub pages

So, far this guide assumed one static hub page used in the selection task. Of course, rotating (e.g., versions of the hub page with differently ordered spoke links) or randomized (e.g., randomized order of spoke links) are also possible.

## Rotating hub pages

To include rotating hub pages, just create as many versions as you need as HTML stimuli and insert them into separate text elements, as detailed in [Stimulus upload and integration](https://github.com/joon-e/OSEM/wiki/Stimulus-upload-and-integration). You may then use one of _SoSciSurvey_'s
 random number generators to display the different hub page versions to different groups of participants. See the [documentation](https://www.soscisurvey.de/help/doku.php/en:create:randomization) for details.

## Randomized hub pages

It is also possible to fully randomize elements on the hub page with further PHP elements. For example, one may want to randomize the order of spoke links on the hub page.

One way to achieve this would be to 'split' HTML code of the hub page into three parts: 1) everything above the spoke links, 2) the spoke links, and 3) everything below the spoke links. We can then put the 'top' and 'bottom' parts into separate HTML text elements in _SoSciSurvey_ (e.g., named `hub_top` and `hub_bottom`) and use additional PHP code to randomize and then display the spoke links in between those two text fragments.
