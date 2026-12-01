# Changelog

All notable changes to the CvSU Admission Guide are recorded here.

This project uses [Semantic Versioning](https://semver.org/):

- **Patch** (`1.0.1`): fixes and small visual adjustments
- **Minor** (`1.1.0`): new backward-compatible features or pages
- **Major** (`2.0.0`): large redesigns or incompatible changes

## [2.3.0] - 2026-12-01

- Update the admin dashboard count when programs are added to or removed from the published catalog.
- Remove the Change History page from the admin website.

## [2.2.0] - 2026-11-19

- Remove active app installation tracking from the admin dashboard and applicant app.
- Fix the blank startup screen caused by a leftover installation tracking call.
- Show the examination marker at Rolle Hall and separate the overlapping CCJ and Infirmary markers.

## [2.1.0] - 2026-11-18

### Added

- Add an active-installation count to the admin dashboard based on anonymous native app check-ins within 30 days.
- Let admins select ICON, Rolle Hall, or CCJ as the published examination venue.
- Add venue-specific maps and photos, with walking routes from all three gates to Rolle Hall and an Infirmary-based route to CCJ.
- Add a Tagalog switch for admission FAQs and a bilingual Using the App category.
- Add optional nickname and sex fields to applicant setup, with a female walking avatar on the campus map.

### Changed

- Keep the bottom navigation visible on applicant and guest profiles, and ask for confirmation before resetting journey progress.
- Use compact map pop-ups with selectable walking routes. Remove map guide videos and background music from the app bundle.
- Keep campus attire and uniform guidance bundled in the app while retaining editable campus trivia.
- Connect the Android preview build to the deployed Render content endpoint.

## [2.0.0] - 2026-11-18

### Added

- Add an authenticated admin website with a program dashboard, publishing confirmation, and change history with section and date filters.
- Let admins manage academic statuses, track and strand eligibility, programs, admission steps and checklists, FAQs, campus trivia, and attire guidance.
- Configure exam reapplication programs and choose whether reapplication follows regular eligibility or opens to all or selected tracks.
- Add in-app content refresh from Profile with a cached copy for offline access.

### Changed

- Limit first-choice programs to the applicant’s selected track or strand, including separate TVL and ALS options.
- Require applicants to check all requirements before advancing and restore the checklist warning and bulk selection controls.
- Make the Home progress card open the current admission step.

## [1.11.0] - 2026-11-17

### Added

- Add expandable example images for eight common admission documents in the relevant requirements checklists.
- Add automated coverage for displaying documentary examples.

### Changed

- Replace all seven campus map guide videos with the updated routes to OSAS, ICON, and the University Clinic.

## [1.10.0] - 2026-10-27

### Changed

- Tailor application and validation checklists to Grade 12 students, SHS graduates, and ALS passers using the supplied admission instructions.
- Clarify upload limits, appointment locking, original-document validation, and the no-walk-in policy in instructions and FAQs.
- Set validation at the Office of Student Affairs and Services, Main (Indang) Campus, and examinations at the International Convention Center (ICON).
- Keep the navigation bar visible on applicant profiles and close the profile when switching tabs.
- Remove the GUIDE badge from the campus trivia avatar.
- Preserve saved admission progress while clearing outdated application and validation checklist selections.

## [1.9.0] - 2026-10-20

### Fixed

- Prevent blank screens when leaving the campus map for FAQ, Journey, or other pages on web.
- Show only the unchecked-requirements warning dialog on Android, hiding the step checklist until requirements are reviewed.

### Added

- Regression checks for map navigation cleanup, FAQ and Journey rendering, and the requirement warning review and completion flow.

## [1.8.1] - 2026-10-20

### Fixed

- Enable zoom in, zoom out, and reset controls in the full-screen campus map.
- Use native one-finger dragging in both map views, with movement limited to the map edges.
- Apply zoom changes immediately without requiring a drag, and keep the map visible in Expo Go.
- Prevent page scrolling while dragging inside the zoomed regular map, restoring page scrolling after release or cancellation.

## [1.8.0] - 2026-10-20

### Added

- Animated map information buttons with a compact regular view and an expanded full-screen Info & guides button.
- Warning listing unchecked requirements before completing an admission step, with options to review or confirm all requirements are done.
- Select all and Deselect all controls for editable requirement checklists.

### Changed

- Require an explicit completion action after checking all requirements.
- Lock completed-step checklists until completion is undone.

## [1.7.0] - 2026-10-19

### Fixed

- Configure the native startup splash with the CvSU logo and keep it visible until the welcome logo loads.
- Declare the splash-screen dependency so clean Expo cloud builds can resolve its plugin.
- Start the welcome-screen timer after its logo loads.
- Automatically check all requirements when a step is marked completed or the admission examination is passed.

## [1.6.0] - 2026-10-19

### Added

- Swipe down or tap the Journey step details handle to close the panel.
- LGBTQ+ uniform options note in the Map page's During classes guide.

## [1.5.0] - 2026-10-13

### Added

- Animated campus walking guide with dust effects, destination messages, and adjustable walking speed.
- Clickable Journey completion stamps and applicant progress summary.
- Background music and expanded playback speeds for muted video guides.

### Fixed

- Android map marker alignment, responsive arrival messages, and fullscreen zoom reset.
- Responsive centered app header, FAQ avatar tap appearance, and solid location selection stripes.
- Journey step dialogs stay on Journey when dismissed.
- Re-application excludes the failed program and updates the saved profile and journey after a pass.

### Changed

- Updated campus photos and guide videos, with Git LFS storage for MOV media.

## [1.2.0] - 2026-09-03

### Added

- Welcome screen with applicant setup and guest access
- Applicant profile customization with nickname and photo support
- Campus gate, office, uniform, and infirmary guide media
- Onboarding personalization help and improved progress display

### Changed

- Expanded the app guide with video and image assets for key campus services
- Added Expo font and video support for the new guide experience

## [1.1.0] - 2026-08-28

### Added

- Editable applicant profile page
- Nickname customization across the app
- Profile photo selection from the device library
- Guest mode with a dedicated applicant setup flow
- Profile reset and guest-mode exit controls
- Illustrated CvSU guide avatar asset

### Changed

- Home is now the first tab in the main navigation
- Applicant profile data and photo are shared with Home and Journey

## [1.0.0] - 2026-08-28

### Added

- Applicant onboarding for profile, track, and program selection
- Synchronized Home, Status, and Journey progress
- Admission instructions and optional requirement checklists
- Sequential step completion and latest-step undo
- Admission examination, re-examination, and stopped-application states
- Interactive Journey trail with animated connectors
- Home dashboard based on the CvSU green, yellow, and white theme
- Campus Map with official map and legend assets
- Map zoom in, zoom out, reset, and fullscreen controls
- Searchable and filterable FAQ page with 27 answers
- Animated FAQ guide and 12 rotating campus trivia facts

[1.1.0]: https://github.com/Rodch456/CvSU_Guide/tree/v1.1.0
[1.2.0]: https://github.com/Rodch456/CvSU_Guide/tree/v1.2.0
[1.0.0]: https://github.com/Rodch456/CvSU_Guide/tree/v1.0.0
