# Welcome to the FindDuplicates wiki!

## Features and observations:

* The GUI is boring. A JavaFX-based GUI might be better?
** It appears that there's no best practice for obtaining correct icons to display in representing filesystem objects.
** The existing code uses SwingWorker, and I'm not convinced there's an analog to that in JavaFX.
** Switching to JavaFX would be a nearly complete rewrite.
* Needs a help menu with the usual suspects.
* The progress displays are not fine-grained enough.
* The overall progress bar does an inadequate job of recognizing the varying phase durations.
* Would bigger buffers speed things up?
* Starting a new scan after one has been completed doesn't work properly.
