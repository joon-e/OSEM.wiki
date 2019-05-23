# Stimulus preparation

You may design all hub and spoke pages as HTML websites including image or other media files, CSS stylesheets, and JavaScript scripts. However, as SoSci Survey does not support sub-directories, make sure that all additional files are located in the same directory as the HTML files.

On the *hub page*, all HTML elements may act as links to a specific spoke page. To turn any HTML element into a spoke page link, first add the class `osemSpoke` and the attribute `data-osem-spoke="x"` to it, with "x" replaced by the numeric ID of the spoke. Add the class `osemClickable` this element if the whole element should be clickable, or to any number of its child elements to turn only those elements into clickable links.

On the *spoke pages*, all HTML elements may act as a link back to the hub page. To turn any HTML element into a hub page link, add the class `osemClickable` to it.

Finally, make sure that there are no actual HTML links (`<a>`-tags) present in the stimuli anymore. You may want to add additional styling information (e.g., underlined text) to the css to make sure that all elements still look like HTML links even without the `<a>` tags.

## Demo project

Our demo project contains five HTML files (one `hub.html` and four `spokeX.html`), a CSS stylesheet (`sample.css`), and four image files that are displayed on the hub page (`1.png` to `4.png`).

We now need to modify all five HTML files by replacing all HTML links (`<a></a>`) as described above. Let's start with `hub.html`. `hub_modified.html` shows how this page should look after modification. Open both files in a text editor of your choice.

This is the first spoke link in the `hub.html`:

```html
<div class="spoke-box">
    <img src="1.png">
    <div class="spoke-headline"><a href="spoke1.html">Spoke Link 1</a></div>
    <div class="spoke-text">This is a spoke link. Only the headline is clickable.</div>
</div>
```
We need to make four modifications here:

1. Add the class `osemSpoke` to the parent `<div>` element. This tells the scripts that this element contains a spoke link.
2. Add the attribute `data-osem-spoke="1"` to the same `<div>` element. This tells the scripts that spoke page 1 should be openend when clicked on this spoke link.
3. Remove the actual HTML link (`<a>` tags) from the headline.
4. Add the class `osemClickable` to the headline. This will tell the scripts that the headline is clickable and should act as a link.

Thus, the modified spoke link should look like this (see also `hub_modified.html`):

```html
<div class="spoke-box osemSpoke" data-osem-spoke="1">
    <img src="1.png">
    <div class="spoke-headline osemClickable">Spoke Link 1</div>
    <div class="spoke-text">This is a spoke link. Only the headline is clickable.</div>
</div>
```

Continue with the other spoke links. As you can see, `osemClickable` may be added to several child elements of a spoke link (as is the case with spoke link 3) to get mutliple clickable parts, or to the parent element to make the whole element clickable.

Finally, we need to modify the spoke HTML files. Here, we only need to remove all `<a>` and add the class `osemClickable` to these elements:

Before:
```html
<footer>
    <div class="back-to-hub"><a href="hub.html">Back to hub</a></div>
</footer>
```

After:
```html
<footer>
    <div class="back-to-hub osemClickable">Back to hub</div>
</footer>
```

We are now ready to [set-up the project in _SoSciSurvey_](https://github.com/joon-e/OSEM/wiki/Project-setup).
