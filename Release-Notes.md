> [!IMPORTANT]
> **Outdated information**
> As of 2025, we are no longer using this wiki page to store release notes of the components.
> Instead, we now ship our version with Github releases.
>
> Please go to the [release page](https://github.com/shotgunsoftware/tk-flame-export/releases) of this repository for up-to-date information.
>
> This page is only kept for historical purposes.

---

Welcome to the release notes for this App. Below you will find an overview of all the 
changes we did for each release. We try to be as detailed as possible and include all 
bugs we have fixed, features we have added and things that may have changed. If you have
questions about a particular release, don't hesitate to contact our support team!

# v1.11.3
**2025-Mar-10**

- Fix FLME-66887 - Add back call to update_version_dependencies

# v1.11.2
**2024-Nov-19**

- New way to build resources according to tk-toolchain::tk-build-qt-resources - PySide2
- Drop compatibility with Python 2

# v1.11.1
**2024-Apr-05**

Fix gray artifact on FPTR icon

# v1.11.0
**2024-Mar-26**

Rebranding component for Flow Production Tracking

# v1.10.7
**2024-Feb-26**

Add support for QT6/PySide6

*Details:*

Add support for QT6/PySide6


# v1.10.6
**2022-Mar-28**

ShotGrid branding updates.

# v1.10.5
**2021-Dec-1**

* Replacing shotgunsoftware urls with Autodesk Knowledge Network and ShotGrid Developer Documentation pages.
* Adding support for python 3.9.7

# v1.10.4
**2021-Jul-28**

Code Clean up

# v1.10.3
**2021-Jun-17**

Fix UI for python 2 only application

# v1.9.5
**2021-Jun-17**

Fix UI for python 2 only application

# v1.10.2
**2021-Jun-10**

Shotgun to ShotGrid

# v1.9.4
**2021-Jun-10**

Shotgun to ShotGrid

# v1.10.1
**2021-Feb-22**

Update to python 3

# v1.10.0
**2021-Feb-16**

 Update to python 3

# v1.9.3
**2019-Apr-29**

Break large request into smaller chunks to avoid timeout on server side

# v1.9.2
**2018-Oct-09**

Fix batch setup thumbnail on new versions

# v1.9.1
**2018-Sep-14**

Update to tk-flame v1.14.4

# v1.9.0
**2018-Sep-07**

Use Flame transcoding engine for thumbnail generation

# v1.8.5
**2018-Aug-08**

Fix render of a Write File Node coming from a setup loaded with Shotgun Loader

# v1.8.4
**2018-Jul-10**

Use source timecode for frame numbering by default

# v1.8.3
**2018-Jul-03**

Use source timecode for frame numbering

# v1.8.2
**2018-Jun-07**

Fix regexes used to extract frame paths / Upgrade minimum tk-core version

# v1.8.1
**2018-Jun-05**



*Details:*

Upgrade tk-core / Fix single frame export


# v1.8.0
**2018-May-17**

??Support for QT 5.9 / Support for Movie Assets

# v1.7.13
**2018-Apr-26**

Upgraded to Flame 2019 icons.

# v1.7.11
**2018-Apr-11**

Use Flames in out specified int he python hooks to define cut in out

# v1.7.10
**2017-Dec-14**

Add support for Multi-Channel OpenEXR

# v1.7.9
**2017-Oct-04**

Force aspect ratios to be divisible by 4

# v1.7.8
**2017-Sep-29**

Force aspect ratios to be divisible by 4

# v1.7.7
**2017-Jul-24**



*Details:*

Bug fix: Publishing from a Batch render now set a pertinent publish name.


# v1.2.2
**2017-Jan-23**

Support remote Backburner Manager when submitting clip to review with toolkit as a plugin.

# v1.7.6
**2016-Nov-03**

Updated Flame icons

# v1.7.5
**2016-Aug-12**

Bug fixes to support Flame 2107 export presets.

# v1.7.4
**2016-Aug-01**

Updated to support Flame 2107 export presets.

# v1.7.3
**2016-May-23**

Updates to use new time code fields for cut schema.

# v1.7.2
**2016-Apr-28**

Fixed bug causing export to fail when a user had partially cancelled it.

# v1.7.1
**2016-Apr-25**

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
  e.g. `HH:MM:SS;FF` for DF and `HH:MM:SS:FF` for NDF.
- Collating no longer happens - each shot is determined based on the
  lowest occurrence of the Shot in the timeline stack. Cut items are
  generated based on this plate layer in the timeline. Moving
  segments around in element layers above the base layer will not
  affect the cut, (however versions are generated in Shotgun for
  all segments). This is different from before, where the length of
  each shot length was incorrectly computed as an union of all segments
  belonging to that Shot.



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

























































































