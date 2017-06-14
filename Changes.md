## 0.9.9-BETA [UNRELEASED]

## 0.9.8-BETA [06-14-2017]
- Update Key.

## 0.9.7-BETA [05-19-2017]

- Inline with Guide 1.0.27, LGB 0.5.3

## 0.9.6-BETA [04-27-2017]

- Fixed broken UI components from framework update.
- Update Key.

## 0.9.5-BETA [03-23-2017]

- Update Key.

## 0.9.4-BETA [03-03-2017]

- Updated framework, Remix is now in line with Guide 1.0.22.

## 0.9.3-BETA [02-15-2017]

- Updated expire date.

## 0.9.2-BETA [02-02-2017]

- Fixed - Regression New Template from .caustic runtime error.

## 0.9.1-BETA [02-01-2017]

- Note - There is performance issues in the UI right now so take it easy. :)
- Added - Main display with Template name, Master VU, Tempo popup button, song position(not quite right yet).
- Added - full Mixer states, MINIMIZED, AMP, SENDS, INSERTS(insert not hooked up and redraw issues)   
- Added - Allow left drawer dock in Portrait when drawer iconized.

## 0.9.0-BETA [01-18-2017]

- First release after 2 months, things fixed.
- Mixer removed.

## 0.8.1-BETA [11-15-2016]

- Fixed - Key startup.

## 0.8.0-BETA [11-15-2016]

- Updated expire to 12-22-2016

## 0.7.13-ALPHA [11-04-2016]

- Updated expire to 11-11-2016

## 0.7.12-ALPHA [10-17-2016]

- Updated expire to 11-01-2016

## 0.7.11-ALPHA [10-10-2016]

- Fixed - FileDialog - new from .caustic, delay was due to loading full preview rack, disabled temporarily until timing fixed.
- Fixed - Mixer tweaks, UI still has bugs, not final.
- Fixed - Arranger, total rewrite of UI for performance and memory.
- Fixed - Clip progress bar values when dequeued.
- Fixed - Nasty bug where loading or creating a Template after already loaded Template, Play would not start queued clips.
- Fixed - Settings bug where dialog would not display.

## 0.7.10-ALPHA [09-30-2016]

- Added - SettingsDialog - DoubleTap to reset setting, global reset with Refresh button, top right.
- Fixed - FileDialog - Sort by time was not correct, added icons for sort types.
- Added - AboutDialog - Update check button. Will check for a newer version than what the app is running.
- Fixed - FileDialog - Massive performance increase and memory saving with browsing directories.
- Fixed - FileDialog - null pointer when selecting a parent directory while playing a .caustic file.

## 0.7.9-ALPHA [09-25-2016]

- Added - FileDialog  - Import .caustic metadata preview improvements, machines used list.
- Added - FileDialog - Preview widget for .caustic songs when creating from .caustic files.
- Fixed - .temp directory in .metadata directory for Project was not getting emptied at app startup.

## 0.7.8-ALPHA [09-23-2016]

- Added - Setting Launcher > Scene > Prompt for new Scene name.
- Fixed - Added Scene was not invalidating the app.
- Added - Launcher; Tools > Create Default Scenes, will remove all Scenes and create defaults from all existing patterns.
- Added - Setting; Launcher > Clip > Auto create default Scenes.
- Added - Kill app after OK or Cancel selection of a Crash Dialog.
- Fixed - Take not refreshing after record when going back to takes after launcher.
- Fixed - Mixer; flipped user interface, horz scroll on bottom.
- Fixed - Mixer; vertical scrollbar proportions.
- Fixed - Mixer; effects not showing for loaded Template.
- Fixed - Tapping Record twice null pointer.
- Fixed - After load Template, null pointer on Clip tap.

## 0.7.7-ALPHA [09-23-2016]

- Changed - FILE FORMATS, Uninstall, 0.9.24 or greater is not compatible with earlier files.
- Fixed - Import as sound core track name assignment.
- Fixed - Arranger performance(still WIP but better), refreshing.
- Fixed - Mixer volume sliders now accept multi-touch.
- Fixed - Takes; Export .caustic and .wav are hooked up again and do not throw errors.

## 0.7.6-ALPHA [09-15-2016]

- Updated App expiration.
- Fixed - Possible error when stopping sequencer with dequeued and play clip.

## 0.7.5-ALPHA [09-14-2016]

- Fixed - Massive performance increase of disk writing operations, save, load, export, import.
- Fixed - Initial install UI starts with navigation open, Scene Launcher screen.
- Added - Meta preview button to Load Template file browser.

## 0.7.4-ALPHA [09-13-2016]

- Added - New Setting General > UI > Application screen scale.
- Added - New Setting General > UI > Iconize navigation drawer.
- Removed - Template > Save as action.
- Fixed - Initial directory location of file browser empty.

## 0.7.3-ALPHA [09-08-2016]

- Fixed - Random skipping clips not playing due to disk writing while changing screens.
- Added - New Mixer screen with levels, eq and clip preview launcher. (effects are not yet implemented)
- Added - Clip can only be removed in Launcher when at IDLE state.
- Added - Setting Launcher/Clip/Prompt for new Clip name.
- Fixed - Regression in double tap FileBrowser to drill into directory.

## 0.7.2-ALPHA [08-29-2016]

- Added - Dialog/UI/Show file dialog scrollbar application setting.
- Added - FileDialog - sort by default, name, time (asc/desc).
- Added - FileDialog List/Grid layout toggle button.

## 0.7.1-ALPHA [08-27-2016]

- Fixed - File not found Error in FileList browser.
- Added - Import Group for machine header addition. Any Group exported from Guide will load at the specified machine index.
- Added - Tap logo, Forum Support will open a browser and take you to the apps support forum.

## 0.7.0 [08-26-2016]

- Initial Alpha release.