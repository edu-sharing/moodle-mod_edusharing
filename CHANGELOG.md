# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [11.0.11 - 2026-12-04]

### Changed

- Every request for rendering an edu-sharing object with Rendering Service 2 and every request for
  a preview image now carries the id of the current user (X-Edu-User-Id), so the repository applies
  that user's permissions, e.g. for objects with restricted access. The user id is now part of the
  request signature (API client 11.0.1), which the repository has to support

## [11.0.10 - 2026-12-01]

### Fixed

- Course restoration now includes edu-sharing objects in course introduction

## [11.0.9 - 2026-11-26]

### Fixed

- H5P results between 0 and 1 are no longer rounded on sites that got the attempts table through
  an upgrade (to 10.3.3 or later) rather than a new installation. The upgrade step created the
  field for the scaled score without its decimals, so a result of 1 of 2 points was stored as 1
  and graded as full marks, depending on the grading method. The upgrade gives the field its
  decimals, computes the stored scores again from their raw and maximum scores and queues a regrade
  of the activities graded from attempts, which cron runs after the upgrade. Grades overridden or
  locked in the gradebook stay as they are

## [11.0.8 - 2026-11-24]

### Changed

- The messages about missing publish rights on course restore now name the node id of each
  affected edu-sharing object, both for activities and for objects embedded in texts. This covers
  the warning on the restore settings page and in the restore log, the label of a locked activity
  and the log entry of an activity skipped during the restore. An object without a node id is
  shown with "-"

## [11.0.7 - 2026-11-02]

### Fixed

- Saving a changed repository setting in the plugin settings no longer fails with "Interface
  EduSharingApiClient\AboutApiCacheHandler not found". The callback that purges the cached
  repository info did not load the edu-sharing API client first
- Moodle 4.5 now also warns about missing publish rights on the restore settings page. The warning
  relied on a hook added in Moodle 5.0, on 4.5 it is now given by the backup's edu-sharing
  activities, so it is only shown for backups that contain at least one
- Opening an activity while the repository is unreachable no longer shows a blank page. The
  activity page now shows an error message and a button back to the course. A missing activity id
  shows Moodle's error page instead of a blank one as well
- Graded H5P results sent through xAPI no longer get an error response. Moodle could not load the
  event class for received statements because it was in the wrong folder, and the event named no
  table for its object id, so Moodle refused to trigger it. The grade was saved, but the request
  failed and the event was never logged
- Restoring a course no longer stops converting embedded objects at the first one the Tiny editor
  created from a pasted edu-sharing embed iframe. Such objects carry no title, object url or
  version in their url, so the title is taken from the element, the object url is built from the
  node id and this site's home repository, and the version falls back to the latest. These objects
  come out of the restore with a complete url. An object that still cannot be stored is replaced
  by an error message instead of aborting the rest of the course
- Backups now complete embedded objects the Tiny editor created from a pasted edu-sharing embed
  iframe with their title, object url and version from the object's record, so a restore keeps the
  version they were pinned to. The fallback described above now only applies to backups made
  before this version
- Checking publish rights before a restore no longer aborts when developer debugging shows
  debugging messages as errors. A node the restoring user cannot access is written to the restore
  log instead
- A stripped or unrestorable embedded object no longer leaves Tiny's empty placeholder (and
  caption) behind
- Embedded objects whose title contains double quotes, or other characters libxml writes differently
  than the editor stored them, are found again. The filter silently skipped them and showed only
  their preview image, and restore and backup did not rewrite them

### Security

- Backups no longer contain the repository tickets the Tiny editor stores in an embedded object's
  url

## [11.0.6] - 2026-09-25

### Fixed

- Restoring a course no longer fails silently for edu-sharing objects the restoring user lacks
  publish rights (CCPublish) for. The rights are checked while the restore is prepared, for
  edu-sharing activities as well as objects embedded in section summaries and activity
  descriptions. The user is warned that they can continue but the objects in question will be
  stripped from the course: such activities are excluded from the restore, embedded objects are
  removed from the text, and no orphaned object records are left behind

## [11.0.5] - 2026-09-18

### Fixed

- Editor objects in a restored course are converted again. The module lookup asked for the
  activity's name where its type was meant, so the converted text was never written back and
  every object kept the resource id of the site the course was exported from, which the filter
  cannot resolve
- A restored editor object keeps the usage id the repository returns, and records the module or
  section it sits in, so deleting that activity or section releases the usage again
- The preview url of a restored editor object is rebuilt against this site and the exporting
  site's ticket is dropped, instead of carrying the url the object was exported with
- Titles containing non-ascii characters survive a restore intact rather than being written
  back as mangled entities
- Missing lib import made deleting objects impossible
- Stored objects whose node is no longer at hand can be recognised as height only ones by
  their mediatype, which the editor plugins need for serlo, lti tool and geogebra objects
  inserted before the height choice existed

### Changed

- Objects from a brockhaus repository are sized with a width and a height, like an image,
  instead of being rendered at the full available width. Their mediatype is "link", which on
  its own offers no size choice at all, so the repository they come from is what grants it

## [11.0.4] - 2026-09-07

### Fixed

- Failures while registering an object in the edu-sharing repository now tell the user the
  actual reason (missing publish rights, authentication failure, or a general repository
  error) instead of a generic Moodle error.
- Creating an edu-sharing activity no longer fails with "Incorrect function"; the reason is
  shown and the half-created activity is rolled back, including the remote usage.
- Editing an edu-sharing activity no longer reports success when the usage could not be
  refreshed. The previously working object is kept, the remaining changes are saved, and a
  warning naming the reason is shown.
- The activity form now rejects a submission without a usable object url inline, instead of
  discarding the whole form once usage creation fails.
- Objects inserted through the TinyMCE editor whose usage cannot be created are removed from
  the text and reported with their reason, and usages created during a failed save are no
  longer orphaned in the repository.
- Conflicting JS-Bundles in Edu-Sharing web components are now properly isolated from requirejs.
- Multiple size corrections for the web component.

### Changed

- PDF, Serlo, and LTI objects now only offer height selection
- The cached repository _about response and the cached session ticket are now purged
  whenever the repository registration changes (metadata import, plugin registration, or a
  manual edit of a repository setting).

## [11.0.3] - 2026-08-05

### Fixed

- Removed redundant capability check from ticket AJAX endpoint. Students can now switch to edu-sharing with the block plugin.

### Added

- Build Routine in CI-Pipeline

## [11.0.2] - 2026-07-30

### Fixed

- Error when creating activity or Editor using the edu-sharing plugin.
- Grading feature for edu-sharing H5P content is now available with deactivated completion tracking

## [11.0.1] - 2026-07-09

### Fixed

- JavaScript error in activity embedding form

### Changed

- Switched from AMD to ESM for Rendering Service 2 web component

## [11.0.0] - 2026-06-16

### Added

- Compatibility with Moodle 5.2
- Grading feature for ES H5P activities
- improved tracking for ES activities
- New activity view for ES activities (only Rendering Service 2)

### Fixed

- Major security audit and code overhaul

### Changed

- Pipeline now uses Moodle 5.2

## [10.3.2] - 2026-02-26

### Added

- Compatibility with Moodle 5.1
- Back button in plugin registration and metadata import forms

### Fixed

- Missing ticket check now leads to a proper error message instead of a cryptic error message

## [10.3.1] - 2026-02-23

### Fixed

- Fixed type error in observer which led to a fatal error on course restoration

## [10.3.0] - 2026-02-20

### Added

- Capability to detect embedded EduSharing widgets in editor markup.

### Fixed

- Asynchronous course restoration and duplication now uses the triggering user instead of the admin for authentication against Edu-Sharing.

## [10.2.3] - 2026-01-30

### Changed

- Refactored code for IDP functionality

## [10.2.2] - 2026-01-26

### Fixed

- Missing class EduSharingApiClient\\PreviewSize added to eduSharingAutoloader.php

### Changed

- Plugin now requires Moodle 4.5.0 or higher

## [10.2.1] - 2025-12-09

### Added

- Options to enable/disable the use of the plugin as IDP via cohort and user settings

### Fixed

- API call for secured node (Rendering Service 2) now includes a version parameter
- Observer method called after course restore now longer throws a fatal error if called outside the plugin context
- Fixed code style and doc blocks to conform with updated moodle guidelines

## [10.2.0] - 2025-10-08

### Fixed

- Redirect url now works if RS2 is used

### Added

- Option to use Moodle as an IDP for the attached Edu-Sharing repository
- Logic for handling Rendering Service 2 nodes
- Web service to get the current user for Rendering Service 2

### Removed

- Outdated language strings

## [10.1.0] - 2025-07-23

### Added

- Optional setting for repository target chooser (default: off)
- Button group for repository targets (landing pages)

## [10.0.0] - 2025-07-14

### Added

- Compatibility with ES-Repository versions >=10

### Fixed

- Bug in metadata import logic which led to missing repository app ids in moodle config

### Changed

- Bumped the PHP version in the CI pipeline to 8.4
- Bumped the MYSQL version in the CI pipeline to 9.3.0
- Bumped the Moodle version in the CI pipeline to 5.0
- Ensured compatibility with Moodle 5.0

## [9.0.0] - 2024-12-17

### Added

- French language files
- Support for render moodle docker deployment (automatic registration with repo)

## [8.1.7] - 2024-11-07

### Changed

- Updated Moodle CI and updated files to match changed code style criteria
- Ensured compatibility with Moodle 4.5

## [8.1.6] - 2024-08-13

### Fixed

- Login requirement for app metadata query is now optional

### Changed

- Plugin Logo now uses new Moodle Monologo standard

## [8.1.5] - 2024-07-26

### Fixed

- Minor bug in Edu-Sharing API client library. Trying to sign data without a private key being set no longer leads to a type error.

## [8.1.4] - 2024-07-17

### Fixed

- Potential parsing error in restore logic caused by imprecise regular expressions. Replaced with DOM parsing
- Fatal error on course restoration with corrupted HTML in ES objects
- Activity duplication now creates new Edu-Sharing resources in moodle database

## [8.1.3] - 2024-06-03

### Added

- WYSIWYG visibility capability to replace old atto capability

### Fixed

- Ambiguous replies from the repository usage creation endpoint could lead to a type error during course restoration. A proper check has been added to prevent a runtime error.

## [8.1.2] - 2024-05-17

### Added

- Better logging in get_usage method

### Fixed

- Critical bug: Compatibility with Moodle versions < 4.2 restored (external_api)

## [8.1.1] - 2024-05-08

### Added

- Option to pseudonomyze Moodle users in the connected Edu-Sharing repository

## [8.1.0] - 2024-05-03

### Changed

- Major refactoring to update plugin to current Moodle CI requirements

### Added

- GitLab CI pipeline including Moodle CI checks

### Fixed

- Course restoration does no longer crash on missing user rights for contained ES-object
- Deleting courses with Edu-Sharing objects no longer leads to an SQL error

## [8.0.9] - 2024-03-15

### Fixed

- Type errors in course restoration and duplication

## [8.0.8] - 2024-03-14

### Fixed

- Backwards compatibility issue with external_api caused problems in Moodle versions < 4.2

## [8.0.7] - 2024-02-15

### Fixed

- Type error message which occurred when editing a course section

## [8.0.6] - 2024-02-04

### Fixed

- Javascript logic bug which led to error when embedding objects with missing version property 

## [8.0.5] - 2024-02-01

### Fixed

- Javascript syntax error in activity embedding form logic

## [8.0.4] - 2024-01-29

### Added

- New config entry for authentication suffix to be added to submitted authentication parameter

### Fixed

- When adding a node with an empty version array as an activity, the UI-elements in the form are now properly filled and no JS error occurs

## [8.0.3] - 2024-01-14

### Added 

- Rest service to update instances
- Service function to fetch preview images
- Preview image script now moved to activity plugin
- Embedded ES-Objects are now tracked

### Fixed

- Choosing an object version is now longer possible when editing Edu-Sharing activity
- App ID can now contain periods

### Changed

- Refactored code and doc blocks to conform with moodle guidelines 

## [8.0.2] - 2023-11-17

### Added

- Setting to submit users' names, surnames, and email addresses for app auth (default yes)
- Rest services to add and delete instances.
- Rest service to get ticket
- Compatibility with new tinyMCE-Plugin
- Possibility to add moodle host in installConfig.json for automatic registration

### Removed

- Compatibility with legacy ES Tiny-Editor-Plugin

### Fixed

- Type error which occurred when restoring courses containing sections with null values in the summary field of the course_section table
- Logic bug in usage deletion logic which prevented usages from being deleted properly in the repository.

##  [8.0.1] - 2023-10-19

### Fixed

- Upgrade type error blocking update from older versions

##  [8.0.0] - 2023-10-01

### Added

- Unit test folder and unit test classes
- Possibility to define internal docker network URL
- Changelog
- English translation for upload button in edu-sharing embed dialogue modal 

### Removed

- Compatibility with legacy edu-sharing SOAP API, plugin now uses REST by default

### Fixed

- Slashes are now automatically stripped from the end of user provided URLs
- Version picking now works
- Version radio buttons are now longer displayed in the embedding dialogue if the object is a published copy or a reference to a collection. Defaults to current version.
- Restoration of course backup files no longer fails on edu-sharing objects for which the current user lacks publish rights. Instead of throwing an error the restore script omits the respective items.
- Folders can now longer be added as edu-sharing resources. 

### Changed

- Major refactoring in order to match updated moodle criteria as well as to facilitate unit testing
