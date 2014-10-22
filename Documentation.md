The Shotgun Flame Export App helps kickstart your project!

Once you have created an initial conform in Flame, the Shot Exporter can help you quickly
generate content in Shotgun, render out plates to disk and send content to review.

Once you are up and running, the exporter app will also track all the renders happening in Flare or in Flame batch mode, making it easy to send content to review as part of your workflow.

## Pushing a conform to Shotgun

Once you have your conform set up in Flame for a sequence, and have **allocated shot names** to all the segments in your timeline, select the sequence, right click and choose the Shotgun Shot Export option.

<center>
<img src='menu.png' class='drop-shadow'>
</center>

This will bring up a Shotgun UI where you can enter some initial comments for your publish. These comments will be sent to review and also used when adding description to publishes and other content.

In addition to the description, you can also select which output data format you want to use for your exported plates. These presets are part of the toolkit app configuration and can be configured to suit the needs of your studio.

<center>
<img src='shot_export.png' class='drop-shadow'>
</center>

Once you click the submit button, a number of things will happen straight away:

- Shots and Tasks will be created in Shotgun. The list of tasks to associate with each new Shot that gets created is configurable via a Task template setting to make it quick and painless to create consistent structures. The shots will be parented under a sequence by default, but this is also configurable and if you are working with Scenes or Episodes, it is possible to reconfigure the exporter to work with these instead.

- Once Shotgun contains the right data, folders will be created on disk using the standard folder creation mechanism. This ensures that the project can be kick-started with a set of consistent folders for all shots that are being created.

Once the two steps above have been carried out, you have the basic structure to proceed with further steps. These will happen in the background:

- Plates will be exported on disk for each shot according to the presets defined in your configuation. File locations are defined using the Toolkit Template system, meaning that the location of these plates will be well defined and understood by other tools downstream in the pipeline.

- Batch files and clip xml files will be exported. These are used by Flame to enable an iterative workflow where you can quickly render out new versions that are later pulled in to the main conform in Flame.

- Quicktimes are generated and uploaded to Shotgun for review.


## Sending batch renders to Review

Once you have published a Flame batch file for a Shot, you can launch Flare directly from that Shot in order to open up the batch file with render and output settings pre-populated. In order to render out a new version, simply click the Render Range Button.

<center>
<img src='render_range.png' class='drop-shadow'>
</center>

Toolkit will display a dialog at this point where you can choose to send the render to Shotgun review or not.

<center>
<img src='flare_review.png' class='drop-shadow'>
</center>

Files will be published and tracked by Shotgun and optionally also sent to review.

## Want to learn more?

If you want to learn more, and see this workflow in action, head over to
the Flame engine documentation where we also have some video content that demonstrates the various workflows in action.

LINKBOX_ENGINE:shotgunsoftware/tk-flame:The Flame Engine

As always, if you have question regarding integration or customization, don't hesitate to reach out to our Support: toolkitsupport@shotgunsoftware.com
