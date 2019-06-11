# Stimulus upload and integration

## Upload stimulus files

Copy the HTML body (everything between the `<body>` and `</body>` tags) of all hub and spoke pages into separate HTML blocks (under "Questionnaire / Text Elements and Labels"). Give the text elements descriptive names (e.g., "hub", "spoke1", "spoke2", etc.). See [Rotating and randomized hub pages](#) on how to integrate non-static hub pages.

All other files (e.g., image files, CSS stylesheets) need to be uploaded under "Questionnaire / Image and Media Files".

## Integrate stimulus into questionnaire

Head to "Compose Questionnaire". Display the hub page on the hub questionnaire ("osemHub") page by either dragging the text element or  adding a PHP element containing `text('hub');` __below__ the OSEM PHP element .

The numeric ID of the selected spoke is stored in the variable `'OS01_02'`. Thus, following the nomenclature used above, spoke pages may be displayed conditionally on the spokes questonnaire page ("osemSpokes") by adding a PHP element below the OSEM PHP element containing `text('spoke' . value('OS01_02'));`.

Finally, if using custom stylesheets or scripts, make sure that they are loaded with the stimulus files. A good place to load these files is the head of the OSEM questionnaire layout. Go to "Questionnaire Layout" and click on the edit button next to "OSEM Layout", then navigate to "HTML Template of the Layout" and add your files to the `<head>` section of the template. For example, a `<link rel="stylesheet">` tag may be used to include your own CSS stylesheets.

## Demo project

### Uploading HTML files

Open the file `hub_modified.html` in a text editor of your choice. In _SoSciSurvey_, head to "Text Elements and Labels" and click on "New Text Element". Type "hub" into the "ID:" field and choose "HTML code" for formatting. Then copy everything between the `<body>` and `</body>` tags of `hub_modified.html` into the content field and save the text element. The content of this text element should thus be:

```html
<div class="container">
    <header>
        <h1>Sample Hub</h1>
    </header>
    <main>
        <div class="spoke-box osemSpoke" data-osem-spoke="1">
            <img src="1.png">
            <div class="spoke-headline osemClickable">Spoke Link 1</div>
            <div class="spoke-text">This is a spoke link. Only the headline is clickable.</div>
        </div>
        <div class="spoke-box osemSpoke" data-osem-spoke="2">
            <img src="2.png" class="osemClickable">
            <div class="spoke-headline osemClickable">Spoke Link 2</div>
            <div class="spoke-text">This is also a spoke link. Both image and headline are clickable.</div>
        </div>
        <div class="spoke-box osemSpoke" data-osem-spoke="3">
            <img src="3.png">
            <div class="spoke-headline">Spoke Link 3</div>
            <div class="spoke-text">This is the third spoke link. Only the following text is clickable: <span class="osemClickable" data-osem-spoke="3">read on</span></div>
        </div>
        <div class="spoke-box osemSpoke osemClickable" data-osem-spoke="4">
            <img src="4.png">
            <div class="spoke-headline">Spoke Link 4</div>
            <div class="spoke-text">This is the fourth spoke link. The whole box is clickable.</div>
        </div>
    </main>
</div>
```
Repeat this procedure for the spoke pages, naming the the text elements "spoke1", "spoke2", etc.

### Uploading stylesheets and media files

Head to "Image and Media Files". Select "Upload images" to upload all four sample image files (`1.png` to `4.png`). Make sure that you have not selected "Use protected filing" and have selected an applicable image rights statement.

When you have succesfully uploaded the image files, click on "Upload media files" to upload `sample.css`. Again, make sure that you have not selected "Use protected filing" and have selected an applicable media rights statement.

### Integration into questionnaire

We will first make sure that our custom stylesheet is loaded on the questionnaire pages. Go to "Questionnaire Layout" and click on the edit button next to "OSEM Layout", then navigate to "HTML Template of the Layout". Under "HTML template for the questionnaire", include the line `<link rel="stylesheet" type="text/css" href="sample.css">` just above the closing `</head>` tag. The complete `<head>` of the template should thus now read:

```html
<head>
%head%
<style>
	#osemBar {
	    border-bottom: 1px solid #000;
	    padding: 7px;
	    position: fixed;
	    background: #ffffff;
	    width: 100%;
            top: 0;
	}

	.osemClickable {
	    cursor: pointer;
	}
</style>
<link rel="stylesheet" type="text/css" href="sample.css">
</head>
```
Now, head to "Compose Questionnaire" and select the "osemHub" questionnaire page. Drag a new PHP code element below the PHP code element containing the OSEM script text and insert the following text: `text('hub');`.

Finally, select the "osemSpokes" questionnaire page and add another PHP code element below the code element containing the OSEM script text and insert the following text: `text('spoke' . value('OS01_02'));`.

Congratulations, you have now fully configured the selection task. Give it a test by clicking on the preview buttons on the top "Questionnaire Pages" edit page.
