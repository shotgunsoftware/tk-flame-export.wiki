Welcome to the release notes for this App. Below you will find an overview of all the 
changes we did for each release. We try to be as detailed as possible and include all 
bugs we have fixed, features we have added and things that may have changed. If you have
questions about a particular release, don't hesitate to contact our support team!

# v1.7.0
**2016-Apr-19**

Added improved Cut support.

*Details:*

This adds support for the new shotgun cut schema integration.

- When running the export, a new cut entity with associated cut
  items is created every time. The revision number for the cut gets
  bumped every time. On older versions of Shotgun, this is skipped.
- Cut type is configurable via the app configuration. Cut name is
  based on the sequence name.
- Export now correctly supports handles for versions of flame that
  emit handle related metadata. This was previously a problem if
  say 10 frame handles were requested from Flame but there was not
  enough media to generate a 10 frame handle for a segment -
  previously, the 10 frame handle length was assumed, now shotgun
  correctly stores the handle length.
- Lots of code cleanup and refactor to make the structure clearer
  and more decoupled.
- Time code data is now generated and supports both NDF and DF modes.
  Time codes are pushed into shotgun using SMPTE/Avid standard,
  e.g. HH:MM:SS;FF for DF and HH:MM:SS:FF for NDF.
- Collating no longer happens - each shot is determined based on the
  lowest occurrence of the Shot in the timeline stack. Cut items are
  generated based on this plate layer in the timeline. Moving
  segments around in element layers above the base layer will not
  affect the cut, (however versions are generated in Shotgun for
  all segments). This is different from before, where the length of
  each shot length was incorrectly computed as an union of all segments
  belonging to that Shot.


# v1.7.0
**2016-April-19**

This adds support for the new shotgun cut schema.

- When running the export, a new cut entity with associated cut
  items is created every time. The revision number for the cut gets
  bumped every time. On older versions of Shotgun, this is skipped.
- Cut type is configurable via the app configuration. Cut name is
  based on the sequence name.
- Export now correctly supports handles for versions of flame that
  emit handle related metadata. This was previously a problem if
  say 10 frame handles were requested from Flame but there was not
  enough media to generate a 10 frame handle for a segment -
  previously, the 10 frame handle length was assumed, now shotgun
  correctly stores the handle length.
- Time code data is now generated and supports both NDF and DF modes.
  Time codes are pushed into shotgun using SMPTE/Avid standard,
  e.g. `HH:MM:SS;FF` for DF and `HH:MM:SS:FF` for NDF.
- Collating no longer happens - each shot is determined based on the
  lowest occurrence of the Shot in the timeline stack. Cut items are
  generated based on this "plate" layer in the timeline. Moving
  segments around in element layers above the base layer will not
  affect the cut, (however versions are generated in Shotgun for
  all segments). This is different from before, where the length of
  each shot length was incorrectly computed as an union of all segments
  belonging to that Shot.
- Shot head and tail values are populated and shot in/out values are
  now correctly populated with the in/out to represent the latest cut.

# v1.6.1
**2016-Mar-03**

Adds metrics logging

# v1.6.0
**2016-Jan-12**

Added configuration options for image sequence start frame and handles.

# v1.5.1
**2015-Oct-06**

Added additional compatibility logic for older flame versions.

# v1.5.0
**2015-Oct-05**

Added support for 2016.1 new batch render outputPathPattern parameter.

# v1.4.0
FPS data is now embedded into transcoded quicktimes.

# v1.3.5
Improvements to transcoding and quicktime generation.

*Details:*

- Added support for local quicktime generation
- Tweaked default resolution and transcoding parameters for uploaded quicktimes
- Ability to turn off quicktime uploads
- Ability to customize which version of ffmpeg that is used for transcoding. This is an expert
  option and for more information, please see the engine documentation.
- Ability to upload quicktimes to Shotgun in a way which bypasses server side transcoding.

# v1.2.1
Misc. performance improvements.

*Details:*

- Video media is scaled down to 720 (or whatever suitable resolution is closest) prior to quicktime generation and upload to Shotgun.
- Shot update checks are done as single call
- Shot creation is done as a single call
- Improved UI progress feedback for folder creation
- Cut changes and version creation is done in the foreground, as single call
- Publishes are done as the first bg job after the export media, all in a single pass
- Quicktime generation happens in separate bg jobs as the last thing in the workflow
- Improved back burner job names.
- General renaming and code cleanup.


# v1.2.0
Several optimizations and improvements. QA Release only, not intended for general use.

# v1.1.0
Improved frame range matching. Suppressed compatibility warning messages.

*Details:*

- The flame conform and the shotgun in and outs now match exactly. Previously, it was trying to intelligently normalize frame values.
- Preset profile compatibility warnings are now handled gracefully and should no longer appear.


# v1.0.3
Added improved UI feedback when creating new shots in Shotgun.

# v1.0.2
Minor tweaks to some of the wording in the user interface text.

# v1.0.1
First official version of the Flame exporter.

This resolves a couple of smaller issues that were found in previous (pre-1.0) versions of the app:
- Cut tail values are now correct in shotgun (previously off by one due to flame exclusive frame out points)
- Fixed issues with PySide when running jobs on the backburner queue.



























