# Quick Start

A quick overview over the steps needed to use OSEM. Detailed instructions will soon be linked under each step.

1. **Design your experiment**

  OSEM supports any experimental design for mock website experiments as long as they follow a strict hub-and-spoke logic.

  Most crucially for OSEM, you need to decide about the end conditions of the selection task. OSEM supports three kinds of end conditions (or combinations of these):

  * *Selection limit*: The task ends after a certain number of selections have been made.
  * *Time limit*: The task ends after a time limit has run out.
  * *Manual abort*: The tasks ends after the participant chooses to manually abort it.


2. **Prepare HTML stimuli**

  You may design all hub and spoke pages as HTML websites including image or other media files, CSS stylesheets, and JavaScript scripts. However, as SoSci Survey does not support sub-directories, make sure that all additional files are located in the same directory as the HTML files.

  On the *hub page*, all HTML elements may act as links to a specific spoke page. To turn any HTML element into a spoke page link, add the class `osemClickable` and the attribute `data-osem-spoke="x"` to it, with "x" replaced by the numeric ID of the spoke.

  On the *spoke pages*, all HTML elements may act as a link back to the hub page. To turn any HTML element into a hub page link, add the class `osemClickable` to it.

  Finally, make sure that there are no actual HTML links (`<a>`-tags) present in the stimuli anymore.


3. **Setup SoSci project**

  Create a new project at [SoSci](www.soscisurvey.com). You may build the questionnaire accompanying with no restrictions; however, do not use the question section IDs "CL", "CS", "DT", "MO", and "OS" as they will be needed later.

  You should also import the HTML code and all other files associated with your stimuli. Copy the HTML code of all hub and spoke pages into separate HTML blocks (under "Questionnaire / Text Elements and Labels"). All other files (e.g., image files, CSS stylesheets) need to be uploaded under "Questionnaire / Image and Media Files".


4. **Import OSEM files into SoSci**

  If you have not already downloaded the OSEM files to your hard drive, it is now time to do so (if you are using OSEM as is, you only need the files in the `sosci`-folder).

  1. Upload `layout.osem.xml` to SoSci via "Questionnaire / Questionnaire Layout / Import Layout from File". It will be automatically set to default layout, but you will want to use another layout for the main questionnaire, so set another one as default instead.
  2. Import the five variable files `variables_xxx.xml` via "List of Questions / New section / Import Question from File". Be sure to import them each as a new section and retain their default IDs ("CL", "CS", "DT", "MO", and "OS").
  3. Import `osem.min.js` via "Questionnaire / Image and Media Files / Upload media files".
  4. Create three new questionnaire pages ("Compose Questionnaire") where the selection task should take place. Their IDs have to be, in this order, "osemHub", "osemSpokes", and "osemEnd".
  5. Finally, place a "PHP code" element at the top of both the "osemHub" and the "osemSpokes" questionnaire page. Copy the contents of `hub.php` into the PHP code element on "osemHub", and the contents of `spokes.php` into the PHP code on "osemSpokes". (No futher code needs to be placed on "osemEnd" and you may already place post-task questionnaire questions on this page.)


5. **Configure scripts**

  Go to the "osemHub" questionnaire page. In the PHP code element, edit the options according to your study design. `$osemEnd` contains values for all possible end conditions:

  - The number of clicks (`"clicks" =>`) has to be set to a positive integer.
  - The time limit (`"time" =>`) can be set to any positive integer (=time limit in seconds), or to `0` if the task should not have a time limit.
  - The option for the user to manually abort the selection task (`"manual" =>`) can be set to either `TRUE` or `FALSE`.

  `$osemBar` contains settings to display the bar and/or certain elements of it (`TRUE`/ `FALSE`), and text strings to be used for bar elements.

6. **Adapt question files**

  The internal variable question fields imported in step 4 store all selection task variables. Make sure that the number of internal variable questions in categories `CL`, `DT`, and `MO` (which store click, dwell time, and cursor movement information, respectively) match the number of clicks defined in step 5. In case you need more than 20 that are imported by default, You can easily duplicate these question fields by selecting the question via "List of Questions" and click on the "Duplicate"-Button on top. The number of questions in `CO` (coordinates of spoke links on the hub page) should match the number of spokes present on the spokes.

6. **Import stimuli**

  Import your stimulus files by adding the HTML code of each page via "Text Elements and Labels / New Text Element" and changing "Formatting" to "HTML code". Give them some descriptive names (e.g., "hub", "spoke1", "spoke2", etc.).

  Further media files (e.g., CSS, images) can be uploaded via "Questionnaire / Image and Media Files / Upload media files".

7. **Display stimulus files**

  Finally, set up the (conditional) display of the stimulus files on the respective questionnaire pages. A static hub file, for example, may be displayed on the hub questionnaire ("osemHUB") page by adding a PHP element below the OSEM PHP element containing `text('hub');`.

  The numeric ID of the selected spoke is stored in the variable `'OS01_02'`. Thus, following the nomenclature used above, spoke pages may be diplayed conditionally on the spokes questonnaire page ("osemSpokes") by adding a PHP element below the OSEM PHP element containing `text('spoke' . value('OS01_02'));`
