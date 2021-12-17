# Welcome to the DupFileFinder wiki!

## Features and observations:

* The GUI is boring. A JavaFX-based GUI might be better?
It appears that there's no best practice for obtaining correct icons to display in representing filesystem objects.
The existing code uses [SwingWorker](https://docs.oracle.com/en/java/javase/17/docs/api/java.desktop/javax/swing/SwingWorker.html), and I'm not convinced there's an analog to that in JavaFX.
Switching to JavaFX would be a nearly complete rewrite.
* The progress displays are not fine-grained enough.
* The overall progress bar does an inadequate job of recognizing the varying phase durations. There's an [issue](https://github.com/alantcote/FindDuplicates/issues/1) around this.
* Would bigger buffers speed things up?
* Starting a new scan after one has been completed may not work properly, for definitions of properly.
* The Help-Usage popup content is [here](DupFileFinder-Usage).

