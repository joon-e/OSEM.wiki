# Experiment planning

OSEM supports any experimental design for mock website experiments as long as they follow a strict hub-and-spoke logic. This includes any number of spokes (but less than 100), static, rotated, and randomized hubs, and various end conditions:

## End conditions

Most crucially for OSEM, you need to decide about the end conditions of the selection task. OSEM supports three kinds of end conditions (or combinations of these):

* *Selection limit*: The task ends after a certain number of selections have been made.
* *Time limit*: The task ends after a time limit has run out.
* *Manual abort*: The tasks ends after the participant chooses to manually abort it.

## Demo project

For the remainder of this introduction, we are going set up a demo project with files provided in the `demo` folder. The hub page `hub.html` contains links to four spokes (`spoke1.html` to `spoke4.html`), as would be the case, for example, in a 2 × 2 experiment. In this project, we are going to use a static hub page (i.e., the hub page looks the same - including the order of the spoke links - for all participants).

Open `hub.html` in a browser of your choice. As you can see, you can navigate from the hub to all spoke pages, but not from one spoke page to another. A back link on each spoke page allows us to return to the hub.

For this demo project, we decide to use a combinations of two end conditions, a *time limit* of 180 seconds and *manual abort*.

We now have to [modify some parts of these HTML stimuli to prepare them for being compatible with the OSEM scripts](https://github.com/joon-e/OSEM/wiki/Stimulus-preparation).
