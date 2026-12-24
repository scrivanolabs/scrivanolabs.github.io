# Version 0.25.4
- NEW: shortcuts for insert/delete page commands.
- FIX: ctrl+drag to zoom using a mouse.
- FIX: content drift when scrolling with fractional scaling.
- Other minor improvements.

# Version 0.25.3
- NEW: Input stabilisation for ink strokes.
- NEW: Menu to lock zoom and scrolling.
- NEW: Pan tool for scrolling only.
- NEW: Dialog to export a selection of pages.
- FIX: Rendering of ink strokes with sharp turns.
- FIX: Rendering of PDF documents at different zoom levels.
- Performance improvements for smoother scrolling/zooming.
- Reduced memory consumption when rendering PDFs.
- Minor UI adjustments for better consistency.
  
# Version 0.24.6
- FIX: rare crash while using undo button.
- Further improvements for pen input handling on Windows.
  
# Version 0.24.5
- FIX: unreliable pen input on some devices.
  
# Version 0.24.4
- NEW: Support for text boxes with rich text formatting.
- FIX: Restore text box dimensions when undoing changes.
- FIX: Crash when cutting selection across pages.
- FIX: Potential crashes in the rendering logic.
- FIX: Bugs in the undo/redo logic.
- FIX: Crash when using the vertical space tool.
- REMOVE: Vsync option in the Settings.
- Reduced ink latency on Wayland.
- Allow touch gestures to manipulate selections and scroll outside them.
- Other minor bug fixes and improvements.

# Version 0.23.5
- FIX: tablet input not working.
- FIX: crash while exporting PDF.
- FIX: crash when running under Wayland.
  
# Version 0.23.3
- NEW: support for opening documents in multiple windows.
- NEW: change rendering backend to DirectX (Windows only).
- NEW: new inertia-based logic for better scrolling of the canvas.
- NEW: support for automatic theme switching based on system settings.
- FIX: Ctrl-drag duplicate selection.
- Many improvements to rendering performance.
- Added a shortcut to switch between dark and light mode.
- Improved startup time and performance.
- Reduced RAM consumption.
- Decreased minimum app window width.
- Improved PDF rendering of single-point ink strokes.
- Increased resolution of PDF-rendered pages.
- Sidebar tabs are now remembered between sessions.
  
# Version 0.22.7
- NEW: automatic shape recognition for builtin shapes.
- NEW: polygon shape tool to create custom polygons.
- NEW: adjustable number of pens in toolbar.
- NEW: drag to reorder tabs.
- NEW: support for isometric backgrounds.
- NEW: native Windows ARM64 version.
- FIX: Copying a selection with Ctrl+drag now works reliably.
- FIX: opening files while Scrivano is already running.
- FIX: bug that cause the app to hang if a lot of documents were opened quickly.
- FIX: title bar remained light/dark when toggle dark mode.
- FIX: small rendering glitches when viewing PDF files.
- New partial eraser algorithm for better precision.
- Page Up and Page Down now jump to the start of the previous/next page.
- Shift + scrolling now does horizontal scrolling.
- Arrow shapes inherit the same snapping behavior as lines.
- Sticker now have the same background as the current page.
- Improve input processing for smoother ink strokes.
- Improved resiliency of file saving.

# Version 0.21.5
- NEW: Scribble in zigzag fashion to erase strokes.
- NEW: Shortcut dialogue to customise keyboard shortcuts.
- NEW: Ctrl+Alt+Plus/Minus to scale selection.
- NEW: Ctrl+Plus/Minus to zoom on canvas.
- NEW: Alt+Up/Down to control pen thickness.
- NEW: drag to zoom in/out by holding Ctrl.
- NEW: Option to choose to enable/disable the default cursor while writing.
- FIX: Close the default empty document when opening a file from explorer.
- FIX: Imprecision of partial eraser in some cases.
- Rendering improvements for Windows ARM64.
- Better support for Wayland environments.
- Minor performance improvements.
- Minor fixes for UI.

# Version 0.20.8
- NEW: Ctrl+click to open documents in background in sidebar.
- FIX: flickering of ink on some devices.
- FIX: rendering issues with multiple PDFs.
- FIX: restore shift modifier for selection with stylus.
- FIX: smoothness of highlighter on Windows.
- Disable tablet input compression on Windows.
- Other minor fixes.
  
# Version 0.20.6
- FIX: performance regression in fullscreen mode (Windows only).

# Version 0.20.5
- NEW: sidebar to manage and open documents.
- NEW: show recent files in sidebar.
- NEW: show favourite files and folder in sidebar.
- NEW: number of pen colors increased 5.
- NEW: add ability to open files using system dialog.
- NEW: option to disable angular snapping for selection.
- NEW: option to set alignment for writing canvas.
- NEW: selection handle to rotate changed to middle left.
- FIX: opening files from file explorer on Windows.
- FIX: crash when closing document with active selection.
- FIX: don't close discarded documents on exit.
- FIX: bugs when using the rectangular selection tool.
- Selection menu now follows dark theme.
- Improved error messages for file saving/loading.
- Change default page separators color.
- Set default exported name to current doc title
- Minor changes to input processing.
- Window can be snapped to half width on smaller screens.
- Other minor improvements and bug fixes.
  
# Version 0.19.12
- FIX: bug that prevented autosaving to work reliably.

# Version 0.19.11
- FIX: bug that causes canvas to get stuck when pinching
  
# Version 0.19.10
- NEW: option to change the opacity of the highlighter.
- NEW: option disable line snapping to shapes.
- NEW: animation when a line snaps to a shape.
- NEW: use middle button to close tabs.
- NEW: right angle triangle shape.
- NEW: option to choose positions of scrollbars.
- NEW: option to disable input smoothing to reduce storage space.
- NEW: hold spacebar key to drag the canvas instead of drawing.
- FIX: file names are validated before saving.
- FIX: bug that slowed down rendering.
- FIX: panning/zooming when using laser and selection tools.
- FIX: select strokes inside image without selecting image.
- FIX: rare crash when drawing shapes.
- FIX: crash when switching tabs while selection is active.
- FIX: selecting lines with rectangular selection tool.
- Swap eraser and shapes buttons in toolbar.
- Disable scrolling with keyboard when drawing or erasing.
- Use Ctrl+Y for undoing instead of Ctrl+Shift+Z on Windows.
- Better error messages.
- Improvements to cursor handling.
- Zoom level reflects the real size of paper on screen.
- Try to match imported PDF size in empty documents.
- Disable zoom with 3 fingers to avoid conflict with system gestures.
- Added small delay before showing cursor when writing stops.
- Changed default ink colors for new users.
- Minor performance improvements.
- Minor UI tweaks.

# Version 0.18.14
- FIX: bug that caused lines to always appear behind other strokes.

# Version 0.18.13
- FIX: images are now copied to the system clipboard.
- FIX: toggling fullscreen now works correctly on Windows.

# Version 0.18.12
- FIX: crash in rendering logic.

# Version 0.18.11
- FIX: rare crash when drawing.
- FIX: PgUp/PgDown keyboard shortcuts.
  
# Version 0.18.10
- FIX: dpi of window didn't change when switching monitors (Windows only).
  
# Version 0.18.9
- NEW: tabs to open multiple documents at the same time.
- NEW: option to hide tab bar when scrolling.
- NEW: system file dialog is used for importing and exporting files.
- FIX: automatic deselect of selection tool.
- FIX: rare crash when rendering PDF documents.
- FIX: memory leak when loading documents.
- Improved general stability of the app.
- Reduced memory consumption of the app.
- Improved startup time of the app.
  
# Version 0.17.8
- FIX: bug that caused ink strokes to dissapear.
- FIX: bug that prevented documents from autoresizing when adding a page.
- FIX: bug that prevented drawing after using scrollbars with a touch device.

# Version 0.17.7
- FIX: bug that prevented drawing after using scrollbars with stylus.
- FIX: rare crash when closing application.
- FIX: bug that caused ellipses to dissappear when rotated.

# Version 0.17.6
- NEW: use left/right arrows to scroll horizontally.
- NEW: use PageUp and PageDown shortcuts to navigate pages.
- NEW: custom page sizes.
- NEW: left line margin option for pages.
- FIX: bug that prevented selecting some images.
- FIX: disappearance of selection handles when rotating.
- FIX: crash when erasing content in the document.
- FIX: bug that caused app to crash when using stickers.
- FIX: bug that caused app to misbehave when loading images.
- REMOVE: experimental support for two fingers eraser gesture.
- Significant reduction in time taken to load files (up to 50% faster).
- Tap with two fingers to undo is now disabled by default.
- Major reduction in time taken to save documents (up to 90% faster).
- Improved input prediction algorithm.
- Added more information about third party libraries.
- Improved saving mechanism to be more robust.
- Removed cancel button from format dialog.
- Don't show .scrvn extension in file dialog.
- Small UI tweaks.
- Improved smoothness of pinch to zoom.  
- Change default auto saving interval to 5 minutes.
- Change default pen to ballpoint.
- Minor performance improvements.
  
# Version 0.16.16
- FIX: graphical glitches on some devices (Linux only).
- Canvas is no longer pixelated when zooming in/out (Linux only).

# Version 0.16.15
- FIX: bug that caused accidental pen strokes.
- FIX: crash when using the eraser.
- Ballpoint pen is now the default.
- Two fingers tap is disabled by default.

# Version 0.16.14
- FIX: Crash when using stickers.
- Change default window visibility to maximized.
- Minor improvements to the file format.

# Version 0.16.9
- FIX: press and hold algorithm on high refresh rate devices.
- FIX: maximum and minimum zoom level now stay consistent.
- FIX: app not closing with an empty document.
- FIX: scrolling is now disabled when using laser (Linux only).

# Version 0.16.7
- NEW: option to insert empty pages and delete existing ones.
- NEW: added an indicator for page numbers and zoom level.
- NEW: click on zoom indicator to reset zoom level to match window width.
- NEW: added three options for window visibility at start: Windowed, Maximized, FullScreen.
- NEW: added option to disable VSync when drawing (Windows only).
- NEW: added dialog warning a document is being saved on exit.
- FIX: selection now becomes inactive when deleting strokes (if appropriate option is enabled).
- FIX: auto save on exit now works correctly.
- FIX: grid snapping enabled when copying and pasting elements.
- FIX: erase highlighter only option didn't work sometimes.
- FIX: crash using partial eraser.
- FIX: selecting highlighted strokes without converting them to pen strokes.
- FIX: ensure documents are fully saved when autosave is in progress.
- Improved ink prediction algorithm.
- Increased time taken to enter "non-snapping" mode when using press and hold twice.
- Using press and hold twice now disables snapping to shapes.
- Tweaking of press and hold for drawing lines algorithm.
- Minor performance improvements during scrolling.
- Improved visibility of page separators when using custom background colours.

# Version 0.15.5
- NEW: option to enable automatic straightening of lines using the highlighter.
- NEW: Position of documents is now remembered between sessions.
- FIX: Crash in the rendering engine.
- FIX: Rare crash while saving a document.
- FIX: ability to select ink inside shapes.
- FIX: bug when copy and pasting ink.
- FIX: bug causing undo/redo buttons to become disabled.
- FIX: bug that caused input lag on some devices when input prediction was enabled.
- Major performance improvements to the rendering engine.
- Improved handling of background tasks such as autosaving and exporting to PDF.
- Added notification bar when a PDF is exported.

# Version 0.14.7
- NEW: area eraser mode to delete all strokes inside or intersecting a path.
- NEW: option to enable eraser for highlighted strokes only.
- NEW: option to change eraser size.
- NEW: option to enable/disable automatic switching of tools.
- NEW: option to exclude images when using the selection tool.
- NEW: automatic snapping of lines to other lines or shapes.
- NEW: 2D axis shape.
- NEW: selection now automatically snaps to grid when grid snapping is enabled.
- NEW: option to draw using fingers.
- NEW: optional input prediction algorithm to reduce input latency.
- NEW: experimental two fingers gesture to erase ink.
- NEW: option to disable hiding the cursor when drawing.
- FIX: bug that caused background to not move when stickers are made visible.
- FIX: bug that caused stickers and pasted strokes to dissappear.
- FIX: rare crash during PDF importing.
- FIX: bug that caused the app to crash when using the partial eraser.
- FIX: rare crash when using undo/redo buttons.
- Major internal rewrite of application's data structures.
- Noticeably improved speed and power consumption of rendering engine.
- Ink strokes are now smoothed out when drawing with a mouse.
- Increase performance of vertical space tool on multicore machines.
- Improved drawing of shapes with grid snapping enabled.
- Shortcuts for side menu are now shown on hover.
- Minor bug fixes and improvements.

# Version 0.13.8
- FIX: crash when using "Erase everything" option.
- FIX: improved scrollbar behaviour to prevent accidental scrolling.
- FIX: dashed and dotted styles are now remembered when switching between pens.
- FIX: drawing lines with highlighter by pressing and holding.
- FIX: custom fill colors are now correctly assigned when using dark mode.
- Improve PDF rendering quality on high DPI screens.
- Other minor tweaks.

# Version 0.13.6
- FIX: bug that caused scrolling and pinching to stop working (Windows only).

# Version 0.13.5
- FIX: bug causing change in ink color and thickness when inserting stickers.
- Improved rendering quality of thick ink strokes.
- Minor improvements for rendering of selected strokes.

# Version 0.13.4
- NEW: Custom background and pattern colours.
- NEW: Fountain pen style.
- NEW: Added the possibility of customising fill colour and opacity.
- NEW: Press and hold pen to prevent lines from automatic snapping.
- NEW: HEX code field in colour picker.
- NEW: ability to start application in fullscreen mode.
- FIX: bugs with undo/redo when using the partial eraser.
- FIX: rotation of ellipses now works correctly.
- FIX: prevent accidental strokes when using main colour picker.
- FIX: bug that caused the screen to go back when resizing windows.
- Moved default format settings to a new dialog.
- Eraser type and selection are now remembered between different app sessions.
- Improved selection of shape strokes when using lasso.
- Improved selection implementation for small strokes.
- Improved rendering of ink strokes.
- You can now scroll and pinch when using laser mode.
- Minor improvements in the detection of two fingers tap gesture.
- Small improvements to the file dialog.
- Reduced delay that prevents scrolling after drawing on canvas.
- Minor improvements to the highlighter tool.
- Linux only: internal changes to build system for future Flatpak release.
- Other minor improvements.

# Version 0.12.6
- FIX: bug that caused canvas to move at the bottom of the document.
    
# Version 0.12.5
- FIX: Exporting PDF files with dark theme now works again.
- FIX: Occasional crashes when opening PDF files.
- Slightly improved startup times.
- Increased resolution of PDF rendering.

# Version 0.12.4
- NEW: Ability to import PDF files.
- NEW: Ability to change orientation of documents.
- NEW: Use "desktop-like" scrolling behaviour with touchpads and mice.
- FIX: Duplicating images now preserve the angle of rotation.
- FIX: Crash at starup when using Wayland (Linux).
- Major improvements for rendering large documents and smoother pinch to zoom.
- Minor improvements in the behaviour of the partial eraser tool.
- Window is automatically centered on startup.
- Document zoom level is now set to 90% of thes screen width at startup.

# Version 0.11.3
- NEW: Tap to select an image when using selection tool.
- NEW: Ability to open files directly from the system's file manager.
- NEW: Ability to rotate images.
- NEW: Ability to disable pressure sensitivity.
- FIX: Title bar color now follows app's theme (requires restart).

# Version 0.10.13
- FIX: Bug that caused application to hang on AMD machines
- FIX: Bug that file dialog to stop working when a folder was deleted on the disk
- Improved detection of tap with two fingers gesture.

# Version 0.10.10
- NEW: Tap with two fingers to undo.
- NEW: Keyboard shortcuts for toolbar buttons (hover to see).
- FIX: Automatically switch to previous tool when selecting using dedicated pen button.
- FIX: Rendering artifacts on some devices.
- File dialog is now faster and more responsive.
- Reduced startup time.

# Version 0.10.3
- NEW: Added tooltips for toolbar buttons when hovered.
- FIX: Bug that prevented images from being deleted when selected.
- Reduced latency of ink strokes on Windows 11.
- Disabled visual feedback when pen is pressed on the canvas on Windows.
- Improved precision of eraser tool.

# Version 0.9.11
- NEW: Partial eraser for erasing parts of a stroke or shape.
- NEW: Added option to clear the entire document.
- FIX: changing width of a selected stroke now works properly.
- FIX: bug that cause some parts of the canvas to become invisible when zooming out.
- PDF are now exported in dark mode when it is enabled.
- Spacing for thin dashed strokes has been adjusted.
- Arrow heads now have a more appropriate for small thicknesses.
- Fixed some typos in the about dialog.
- Other minor adjustments.

# Version 0.9.9
- Fixed critical bug that prevented the application from crashing during startup

# Version 0.9.8
- Fixed bug that caused the canvas to not add pages automatically.

# Version 0.9.6
- Smoother and faster scrolling.
- Faster processing of changes when inserting vertical space in large documents.
- NEW: unidirectional and bidirectional arrows (can also be snapped to grid).
- NEW: insert space tool now snaps to grid if grid snapping is enabled.
- Fixed crash when loading new documents.
- Fixed crash when changing page size.
- Other small bugfixes.

# Version 0.9.3
- First release.
