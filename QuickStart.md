# Quick Start

A quick overview over the steps needed to use OSEM. Detailed instructions are linked under each step.

1. **Design your experiment**

  OSEM supports any experimental design for mock website experiments as long as they follow a strict hub-and-spoke logic. Read more about the rationale behind mock website experiments here.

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

  Go to the "osemHub" questionnaire page. In the PHP code element, edit the options according to your study design. 
