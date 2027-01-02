# Changelog

All notable changes to Niko's Cam are listed here, newest first. The GitHub Release
for each version uses its section of this file as the release notes.

## [4.13.1] - 2027-01-02

A fix for 4.13.0: zoomed shots now really use the RAW pipeline.

### Photos
- **Zoomed shots get RAW frames.** 4.13.0 planned the RAW route at every zoom, but it still asked the camera for RAW frames only at exactly 1x, so zoomed shots fell back to the old zoom route. Now the back camera asks for RAW at every zoom.
- **0.5x uses the ultra-wide's own RAW.** The preview may pause for a moment as you zoom past 1x while the camera switches its RAW stream.

### Behind the scenes
- When a planned RAW photo can't happen, its record now says why ("raw planned, not asked (...)", "camera sent no raw frames" or "a frame went missing"), instead of falling back quietly.

### What to check
- The WD-40 label at 4x and 5x beside the stock camera: the record should say "route raw", with "detail x..." in it.
- 0.5x and 2x in a dim room and in bright light: "route raw" in the record.
- Zooming past 1x and back: the preview should only pause briefly.

### Known issues
- Built and checked with the automatic tests only, not yet on a phone.
- Android still chooses which lens takes a zoomed shot. If the camera's picture and the RAW don't line up, the record says "off match" and the shot keeps the older route.

## [4.13.0] - 2027-01-02

The zoom fix and the first part of Niko's Cam 5.0 stage 4, as a test version: every zoom level now gets the same photo pipeline as 1x.

### Photos
- **One pipeline for every zoom.** From 0.5x to 10x, a zoomed photo is made the way a 1x photo is: from the sensor's RAW frames of whichever lens the phone is using, merged, with the same colour, tone and noise cleaning. Before, zoomed shots were the camera's finished pictures enlarged and sharpened twice, which made them grainy with bright outlines around text.
- **Fine zoom detail without halos.** The RAW is cropped to the zoom, and the fine detail it cannot hold is taken from the camera's own zoom picture of the same moment, lined up piece by piece and kept inside that picture's own light and dark levels. Where the two pictures do not match (something moved), the RAW is kept as it is.
- **One lighter sharpen, sized to the enlargement.** Pictures that still take the older route get one lighter sharpen that works at the size the detail really has, so it no longer sharpens grain.
- **The same noise cleaning at every zoom.** Zoomed shots no longer ask the camera for its lightest noise cleaning.
- **Bright scenes take the RAW route too**, when almost nothing in the view is blown white, at every zoom.
- **Smoother colour in RAW photos** from the sensor's own noise readings, and **calmer purple and green fringes** along bright edges.

### Behind the scenes
- A zoomed RAW photo's record says how much it was enlarged and how many pieces took the camera's detail ("detail x4.1 12/16"), and "zoom sharpen none (raw detail)".

### What to check
- The same WD-40 label at 4x beside the stock camera: finer text, less grain, no white outlines, neutral silver.
- 0.5x, 2x, 5x and 10x in bright light and in a dim room: each should look like the same camera as 1x.
- A bright 1x photo: same look as before, a little cleaner.

### Known issues
- Built and checked with the automatic tests only, not yet on a phone.
- Android still chooses which lens takes a zoomed shot; Niko's Cam can't keep the 5x lens on in dim light.
- White balance is still the camera's own; colour matched to the stock camera comes once there are test shots to measure.
- Zoomed RAW photos take a little longer to finish.

## [4.12.0] - 2027-01-02

The third part of Niko's Cam 5.0, as a test version: warm light keeps its colour, a darker and more natural Night, cleaner zoomed edges and less colour speckle.

### Photos
- **Warm light stays warm.** On the RAW route, a lamp-lit photo now blends the phone's two colour calibrations, lamp and daylight, by how warm the light is, the way Android's own RAW files are read. Skin and wood under a lamp look as they should. Daylight photos keep the colour they had.
- **A darker, more natural Night.** Night brightens only as much as the darkness calls for (nothing in a fairly lit room, up to 4x in the dark instead of 5x). Blacks stay near black, and lamps and windows are brightened far less than the shadows, so a night photo still looks like night.
- **One final sharpen for zoomed shots.** The normal and the zoom sharpening now run as one pass with a guard that stops bright rims and dark halos along edges.
- **Less colour speckle.** Colour noise is cleaned on every route, Night and single shots too, before any shadow or face lift can brighten it.

### Behind the scenes
- A RAW photo's record says when the lamp and daylight colours were blended and for what light ("dng3100K"). A zoomed photo's record says "sharpen once, halo guard".

### What to check
- A room lit by a warm lamp, RAW route (1x): skin and wood should look warm and natural, not grey or green.
- Night in a dark room and on a dark street: darker than 4.11.0, with black blacks and lamps that are not blown out.
- A zoomed shot of text or a building edge at 3x: crisp, without a white outline.
- A dim photo with a plain dark area: fewer coloured speckles.

### Known issues
- Built and checked with the automatic tests only, not yet on a phone.
- This is a test version on the way to 5.0. Colour matched to the stock camera and bright bulbs at 3x come once there are test shots to measure.

## [4.11.0] - 2027-01-02

The second part of Niko's Cam 5.0, as a test version: no pure-black shadows, more light for dim zoom, and moving faces that stay sharp.

### Photos
- **No pure-black shadows on any route.** Shadows still go dark, but at most about 1 pixel in 1,000 turns pure black, as on the stock camera. The darkest shades are lifted a touch with a soft curve, so a near-black gradient stays a gradient. Filters keep their own blacks.
- **More light for dim zoom.** Zoomed in a dim room, or when the phone hands a 5x shot to the main lens because the 5x lens is too dark, the camera takes 8 frames instead of 5. On the main lens each frame can be up to twice as long, still within the shake limit.
- **Moving faces stay sharp.** A burst is now built around the frame with the sharpest face, and frames where the face is blurred are left out, so a face that moves no longer comes out doubled.

### Behind the scenes
- Each photo's record now says how much of it was pure black and which route it took ("black 0.42% -> 0.00% (fuse)"), which lens took a zoomed shot ("main lens for the telephoto"), and each frame's face sharpness in a burst.

### What to check
- A dark desk or room at 1x: the shadows should be dark but not solid black patches.
- A dim room at 5x: the photo should be cleaner than 4.10.0. The photo details say which lens took it.
- A person moving a little at 2x: the face should be sharp, not doubled.
- The same three shots on the stock camera, to compare.
- Share the full log after a few shots: look for the "black" and "sharp ... face" lines.

### Known issues
- Built and checked with the automatic tests only, not yet on a phone.
- This is a test version on the way to 5.0. Android gives apps no way to keep the 5x lens on, so in the dark the phone may still switch to the main lens; the extra and longer frames make up for it.
- Bright bulbs at 3x come in a later stage.

## [4.10.0] - 2027-01-02

The first part of Niko's Cam 5.0, as a test version: the viewfinder keeps moving while a photo is taken, the zoom number rolls, and holding the shutter records a video.

### Shooting
- **The viewfinder keeps moving through a shot.** The frames taken at the viewfinder's own brightness now also go to the screen, so the picture no longer stands still after the press. The darker and brighter frames never show on screen, so nothing jumps.
- **Hold the shutter for a quick video.** In Photo, touch and hold the shutter to record, and let go to stop. A double buzz says recording started. It stays in Photo and uses your current look.
- **Night sits to the right of Photo,** as on the stock camera. The modes now run Photo, Night, Video, Pro, Time-lapse.

### Screen
- **The zoom number rolls** digit by digit when it changes, instead of jumping. With the phone's animations off it simply changes.
- **A swipe down no longer opens the settings sheet,** because the sheet rises from the bottom. The gear opens it with one tap, and a swipe down still puts the looks away.

### Behind the scenes
- The ShotTiming line in the log now also counts the app screen's own frames after the press and says when the viewfinder came back after the frames were taken, so the rest of the pause can be pinned to the camera or the app.

### What to check
- Take a few photos at 1x and 5x: the viewfinder should keep moving after the shutter blink. A screen recording of one 1x and one 5x shot helps.
- Touch and hold the shutter in Photo for a few seconds, then let go: a video should be saved, and the camera should be back in Photo.
- A very quick hold, about half a second, should still save a short video or nothing, with no stuck recording.
- Swipe through the modes: Photo, Night, Video, Pro, Time-lapse.
- Pinch to zoom and slide the zoom pill: the number should roll smoothly.
- Share the full log after a few shots: look for the "ShotTiming" lines.

### Known issues
- Built and checked with the automatic tests only, not yet on a phone.
- This is a test version on the way to 5.0. Photo processing is the same as 4.9.1.
- Video is now three swipes from Photo; holding the shutter is the quick way in.

## [4.9.1] - 2026-12-28

The viewfinder no longer jumps brighter and bluer after each photo, and dim zoomed shots keep the shadows the viewfinder showed. Last update of 2026.

### Shooting
- **Steadier viewfinder after the shutter.** While a photo's frames are taken, the viewfinder keeps its brightness and colour where they were, and lets go just after the last frame. Before, it came back about a quarter brighter and then briefly blue (4.8 and 4.9.0 both did this). Flash, Night, the front low-light route and Pro's manual exposure work as before.

### Photos
- **Zoomed shadows like the viewfinder.** From 2x up in scenes with nothing blown out, the frames now use the viewfinder's own tone, so dark areas keep the detail you saw instead of turning pure black.
- **Dim 5x shots sharpened for the lens really used.** In a dim room the phone takes a 5x shot with the main lens, not the 5x lens. The app now reads which lens took the photo and sharpens for how much it was really enlarged.

### Behind the scenes
- The log now has one line per photo with the viewfinder's longest pause after the press, the focus wait and how long the frames took, so the remaining pause can be measured.

### What to check
- Take a few photos at 1x and 5x: after the shutter blink, the viewfinder should come back at the same brightness and colour, with no blue moment.
- Dim room at 3x to 5x: dark areas should look like the viewfinder, not solid black. Compare with stock at 100 %.
- Dim room at 5x: compare hair and skin with 4.9.0 and with stock.
- Share the full log after a few shots: look for the "ShotTiming" and "Zoom lens in use" lines.
- Flash, Night and a selfie still work as before.

### Known issues
- Built and tested with unit tests only, not yet on a phone.
- The viewfinder still pauses for a moment after the press; this update stops the jump that follows the pause, and the new log line measures the pause for a later fix.
- At 1x, very dark corners can still go pure black (unchanged from 4.9.0).
- In very dim rooms, zoom past 2x still has more noise than stock; more light per zoomed photo is planned for 5.0.

## [4.9.0] - 2026-12-27

Deleting from the photo screen works again, and zoomed photos come out clean instead of painted. The screens are the same as 4.8.0.

### Photos
- **Zoomed photos without the smear.** From 2x up, when nothing in the scene is blown out, the camera takes five frames at the viewfinder's brightness and merges them, so faces and hair keep their texture. Bright scenes like a window or the sky keep the 4.8 blend so highlights still hold, with the frames now lined up piece by piece.
- **Shorter frames the further you zoom,** about 1/60 s at 5x, so the hand's shake doesn't blur them.
- **Sharpening only where the picture was enlarged.** The 5x lens gets none of the extra zoom sharpening (it enlarges nothing), 2.5x gets a little, 10x more.
- **One white balance per photo.** Every frame of a merged photo uses the white balance the viewfinder had settled on, so the frames can't disagree in colour.
- Under 2x and on the front camera, everything else is made exactly as in 4.8.0.

### Fixed
- The "Delete this photo?" question sat under the gesture bar, so its buttons couldn't be pressed. It now sits above it, and Back keeps the photo.
- The other questions (deleting several photos, deleting a LUT, Save over in Watermark) also stay above the gesture bar.

### Behind the scenes
- Each photo's details now list the noise reduction and sharpening every frame was taken with, the viewfinder's frame rate, and each sharpening pass.

### What to check
- Open a photo, tap Delete: the question's buttons sit above the gesture bar. Delete, then Undo, then delete again and confirm the phone's own prompt.
- With the question open, swipe Back: the question closes and the photo stays.
- Select several photos in All photos and delete them; delete an imported LUT; try Save over in the Watermark tool.
- Indoors, take the same face at 1x, 2.5x and 5x: hair and skin should look natural, not painted. Compare 5x with the stock camera at 100 %.
- At 3x, point at a bright window: the sky and window should keep their detail.
- At 5x in a dim room, check the noise against 4.8.0.
- A lamp-lit room at 1x: the colour should match the viewfinder.
- The update installs over 4.8.0 without asking to uninstall, and settings and LUTs are still there.

### Known issues
- Built and tested with unit tests only, not yet on a phone.
- Zoomed photos in dark areas are as dark as the viewfinder shows; 4.8's brighter-frame lift is no longer used when zoomed in a scene with no clipped highlights.
- Zoom between 2x and 4.9x merges frames but doesn't add detail beyond one sharp frame yet (planned for 5.0).
- Cropping a photo in the editor also cuts its watermark strip, as before.

## [4.8.0] - 2026-12-22

A full redesign of the screens: everything follows your finger, the main controls sit in thumb reach, and nothing covers your photo. How photos and videos are made has not changed.

### Camera
- **The shutter never moves.** It stays in the same place in every mode and with every panel open.
- **Looks in thumb reach.** The look's name sits just above the shutter. Swipe it to change the look with the light sweep, or tap it to see all the looks, with Adjust, strength and Done under the shutter.
- **Slide to zoom.** Slide along the zoom pill; it says the zoom and clicks into place at each lens.
- **Mode words follow your finger**, on the words and on the picture.
- **Pro.** One ruler on the picture's bottom edge, with your values above the shutter.
- **Photo settings moves with your finger.** Push it down to close it.

### Photos
- **A photo grows out of its small picture** and goes back into it. Pull it down to close.
- **Nothing covers the photo or its watermark.** Edit, Share, Details and Delete sit under it.
- **Select is at the bottom** in all photos.

### Editor
- **New layout.** The whole photo stands above the tools: Filters, Adjust, Crop, Spots, Details and Watermark. Undo, Redo and Save copy are at the bottom.
- **Undo covers spots too**, and deleting an imported LUT asks first.

### Fixed
- A new photo could show as "167 / 255" instead of "1 / 255". The newest photo is now always first.
- Buttons covered the bottom of the photo and its watermark.

### What to check
- Take a photo and tap its small picture straight away: it should grow out of it and say "1 / " and your number of photos.
- Pull the photo a little and let go, then a lot: it should go back, then close into the small picture, with the camera ready.
- Swipe the look's name above the shutter, then tap it and try Adjust, strength and Done.
- Slide along the zoom pill and stop at each lens.
- Open a photo in the editor, use each tool once, undo and redo, then Save copy: the original should be unchanged.
- Delete a photo and tap Undo.
- Record a video and play it: it should be exactly as before.
- The update installs over 4.7.0 without asking to uninstall, and your settings and imported LUTs are still there.

### Known issues
- This redesign was checked with tests and drawn screens, not yet on a phone.
- Cropping a photo in the editor also cuts its watermark strip, as before.
- Right after "Save over" in the Watermark tool, the photo screen can show the old watermark for a moment.

## [4.7.0] - 2026-12-20

Zoomed and very dark shots get the RAW route, the gallery opens on the photo, and a photo's watermark can be changed later on the same file.

### Photos
- **Zoomed shots up to about 2x use the RAW route.** In 4.6.0 any zoom kept a shot on the older processing. From 1x to just under 2x on the main camera, dim and high-contrast shots now come from RAW frames too, framed exactly like the zoomed picture. From 2x the camera reads the sensor at full detail for zoom, so those shots stay as before.
- **Deep black areas.** When the screen shows a real share of near-black areas next to ordinary shadows (a dark logo, a black screen, a dark coat), the photo is taken from RAW frames, so the black parts keep their texture instead of turning flat black.

### Gallery
- **Photo first.** Opening a photo shows it big, with Edit, Share (now with its word) and Delete under it, and a row of your five most recent photos with a Show all photos button. Tap a recent photo to jump to it.
- **A photo grows out of its square.** Open a photo from the grid and it grows out of its tile; close it and it goes back into the tile it came from. The grid stays underneath. With the phone's Remove animations setting on, it just appears and goes.

### Watermark
- **Change a photo's watermark later.** In the editor, the new Watermark tab shows the photo with each watermark (or none) and saves your pick over the same photo, so you never get a second copy. Photos taken with 4.7.0 or newer can be changed; older ones can't, because the picture under their watermark wasn't kept.
- To make this possible, a photo with the viewfinder-style watermark keeps a copy of the picture under its bottom strip and corners inside the file, which makes the file about 1 MB bigger. Framed photos and photos without a watermark keep only a few bytes.

### What to check
- A dim or high-contrast shot at 1.5x and 1.9x: it should look as clean as the same shot at 1x, framed like the screen.
- A dark logo, a black TV or a dark coat in a normal room: the black areas should show texture, not one flat black.
- Open a photo from the grid, swipe a few, then go back: it should grow out of its tile and go back into the tile of the photo on screen, with no flash.
- In the editor, change a new photo's watermark from the viewfinder style to the white frame, then to none, then back: each time it should stay one photo in the gallery, with HDR brightness kept on an HDR screen.
- The update installs over 4.6.0 without asking to uninstall.

### Known issues
- Each watermark change saves the picture once more at your photo quality, so changing it many times can soften it slightly.
- Photos taken before 4.7.0 can't have their watermark changed.
- Shots at 2x and beyond still use the older processing, so crushed shadows can still show there.
- Dim selfie skin and hair, and the frames the app drops at launch, are still as in 4.6.0.

## [4.6.0] - 2026-12-19

More photos are made from the sensor's RAW data, which keeps shadows that the camera's own processing turned black. Bright, even scenes are processed as in 4.5.0.

### Photos
- **Dim indoor shots use the RAW route from ISO 400.** Before, only shots at ISO 800 and above took it. Evening rooms and desks under a lamp now get the same clean shadows the darkest shots already had.
- **Bright and dark in one frame.** When the scene has a real patch of bright light (a lamp strip, a window, a lit mirror) beside a real share of shadow (dark clothes, a dark floor), the photo is now taken from RAW frames shot a little darker than the screen, at any brightness. The app brings the picture back to the screen's brightness itself, so the shadows keep their detail and the bright light fades smoothly to white instead of a flat white patch.
- **Quick repeat shots stay on the RAW route.** Before, a second dim photo taken a second or two after the first fell back to the older processing and could come out crushed. Now the second shot takes RAW frames too, when the phone has the memory for both.
- **Fewer blotches in dark areas.** On the older processing route, the way frames are mixed in the shadows is smoothed over a wider area, so noise no longer turns dark floors, hair and clothes into patches. Brighter parts of the photo are mixed exactly as before.

### Screen
- **Deep Night.** The night chip in Photo now says "Deep Night on". When a dark scene turns it on, the moon swings up into place; tapping it to skip one photo draws a line through the moon.
- **Tap to focus.** The ring draws itself where you tap, a gap turns while the lens searches, and the ring closes and turns yellow when focus lands.
- **Swiping looks.** The yellow dot under the picture stretches toward the next look and settles there, instead of jumping.
- **Switch camera.** The arrows make a half turn each time you switch between the back and front camera.
- **AE/AF lock.** The lock pill springs in and its small lock clicks shut.
- With the phone's Remove animations setting on, all of these show their end state at once.

### What to check
- A mirror selfie by a lit strip or a lamp, in dark clothes: the clothes should show texture, and the light should fade to white rather than end in a hard flat edge.
- A dim room or a desk under a lamp, about the brightness that gave ISO 400 to 800 before: shadows should look cleaner than in 4.5.0.
- Two dim shots about two seconds apart: both should look alike.
- Tap to focus, swipe between looks, switch camera, long-press to lock, and a dark scene for the Deep Night chip: each should move smoothly, with no stutter.
- Bright, even scenes (posters, a well-lit room): they should look the same as in 4.5.0.
- The update installs over 4.5.0 without asking to uninstall.

### Known issues
- On a bright-and-dark shot, the preview that shows straight after the tap can look darker for a moment until the photo is finished.
- Dim selfie skin and hair, and the frames the app drops at launch, are still as in 4.5.0; they are planned for 4.7.
- When you take many photos faster than the phone can finish them, a few of the last ones may be saved as the camera's own photo, without your look applied.

## [4.5.0] - 2026-12-18

Steadier handling, with photos processed exactly as in 4.4.1.

### Handling
- **Portrait photos stay portrait.** Before, a photo taken lying down, top-down or with the phone tipped a little could save sideways. Now the camera only turns to landscape when the phone is clearly on its side (about a 28 degree lean) for a moment, and a phone held near flat keeps the way it was last held upright.
- **Smoother panning.** While the phone is turning, the app reads the live picture for its own screen effects at most once a second, never twice in the same moment, and scene recognition waits until you stop. The viewfinder should no longer stutter as you pan.

### What to check
- Lie down and take a selfie, then hold the phone flat over a desk and take a photo: both should save the right way up.
- Turn the phone to landscape and take a photo: it should save as landscape after a short moment, not on a small wobble.
- Pan slowly across a room, with and without a look on: the viewfinder should move smoothly.
- Point at a face right after a pan and take a photo: the face should be metered as before.
- The update installs over 4.4.1 without asking to uninstall.

### Known issues
- Shadows in dark back-camera shots can still look crushed, as in 4.4.1. The RAW route keeps them, and widening it is planned for 4.6.
- When you take many photos faster than the phone can finish them, a few of the last ones may be saved as the camera's own photo, without your look applied.

## [4.4.1] - 2026-12-17

Closer to the stock camera's feel: the shutter never says no, focus lands at once, and HDR and Night decide for themselves. Built on 4.4.0, with its photo processing unchanged for normal shots.

### Shutter and focus
- **The shutter always takes the shot.** Before, a tap did nothing while four photos were still finishing. Now a shot taken while the phone is still busy is a single frame instead of a burst, and the gallery thumbnail ring keeps turning until the earlier photos are done.
- **Focus lands at once.** A double-tap no longer flips the camera, so a focus tap no longer waits a moment for a possible second tap. Use the flip button to change camera.

### HDR and Night decide for themselves
- **No Burst HDR switch.** The line under the picture shows only the look and the gear; the Photo sheet has no Burst HDR row. Each photo gets as much HDR as its scene needs, as 4.4.0 did with the switch on.
- **Dark scenes take a night shot in Photo.** On the back camera, when the scene stays dark for a moment, a moon chip says "Night shot on" and the next photo is a night shot. Tap the chip to skip it for one photo. The hint asking you to switch to Night is gone.
- **No 3 s, 6 s or Deep choice in Night.** How long a night shot takes now follows the light and how steady the phone is (longer when braced or very dark, shorter when the hand shakes). Night always uses the app's own night merge.

### Brightness and looks
- **See-through brightness cue.** The track is a thin line with a soft shadow and a sun outline, with no grey circles, and the number shows only while you drag.
- **Look strength sits above the shutter.** It is a row of small yellow tick marks where your thumb already is, and it looks nothing like the brightness cue. The strength bubble in the picture's corner, the strength chip on the name card and the arrow buttons are gone. Swipe the picture to change look; the dots show where you are.
- **The look name card fades** about a second after you change look, so the picture is clear again.

### What to check
- Tap the shutter fast, eight to ten times in a row: every tap should take a photo, and the last few should look normal.
- Tap to focus anywhere: the focus ring should appear right away. Double-tap should not flip the camera.
- Point the back camera at a dark room in Photo: the moon chip should appear after a moment and the photo should come out like a Night photo. Tap the chip and take one photo: it should be a normal photo, and the chip should go back to "Night shot on" after.
- In Night mode, take a shot handheld and one with the phone resting: the resting one may take longer and should be cleaner.
- Drag the brightness cue: it should be easy to see on bright and dark scenes, with the number showing only while you drag.
- Open looks, swipe the picture between looks, then set strength with the tick marks above the shutter. The name card should fade after a second.
- The update installs over 4.4.0 without asking to uninstall.

### Known issues
- A night shot taken from Photo has not yet been checked against the viewfinder on a real phone; it may look brighter than the screen.
- When you take many photos faster than the phone can finish them, a few of the last ones may be saved as the camera's own photo, without your look applied.
- Shadows in dark back-camera shots can still look crushed, as in 4.4.0.

## [4.4.0] - 2026-12-17

Faster and smoother, with photos processed exactly as in 4.3.4 except dark low-light selfies.

### Faster
- **Shutter is free sooner.** The shutter button and screen come back as soon as the photo is saved, instead of waiting for the final processing. The finished photo still replaces the saved one in the background, with the same steps as 4.3.4.
- **Smoother opening.** The app ships a startup profile so its own code is ready sooner, and the splash screen stays until the camera screen is built, instead of showing a screen that stutters while it loads.

### Smoother
- **Soft spring motion.** The Photo sheet, quick sheet, side rail and Settings page now grow in on a soft spring, with no visible bounce. Closing is unchanged. With reduced motion on, they appear without animation, as before.
- The single settings gear from 4.3.4 stays as it is.

### Fixed
- **Dark low-light selfies.** A selfie in dim light where the camera slows the shutter instead of raising sensitivity (for example ISO 384 at 1/15 s) was treated as bright and could come out with a black face. Those selfies now count as dim and get the same single-frame dim-selfie handling as darker selfies. Bright selfies and all back-camera shots are unchanged.

### What to check
- Take several photos in a row: the shutter should be ready again right after each one, and each photo should look the same as it would in 4.3.4.
- Open the Photo sheet, the quick sheet and Settings: they should grow in smoothly and close as before.
- Open the app from cold: the splash should stay briefly, then the camera should appear without a stutter.
- Take a selfie in a dim room or car: the face should match what the screen showed.
- The update installs over 4.3.4 without asking to uninstall.

### Known issues
- Shadows in dark back-camera shots can still look crushed, as in 4.3.4. This is planned for a later update.

## [4.3.4] - 2026-12-16

Back on 4.3.0's photo processing, with 4.3.3's screen changes kept and one settings icon. 4.3.1 to 4.3.3 were built on older 3.4.0 code by mistake, so they dropped everything from 3.5.0 to 4.3.0 and brought back things you had removed.

### Back from 4.3.0 (missing in 4.3.1 to 4.3.3)
- **3.1 photo look restored** (4.0.5): the older stacked tone steps stay off, so no beard and hair blotches.
- **Long frame on the back camera** (4.1.0): one longer frame for cleaner shadows.
- **Selfie work** (4.1.1): face tone for dark faces and the sharpest frame as the reference.
- **Filters as a pure layer** (4.1.2): the camera shoots the original look and the filter sits on top, and the viewfinder runs the same filter maths as the saved photo.
- **Dim-light raw route** (4.2.0): rear 1x shots in dim light go through the raw path, with scene HDR, zero-lag reference frames, GPU finish and the smoother shutter blink.
- **JetBrains Mono** watermark font (4.3.0).

### Removed again (came back in 4.3.1 to 4.3.3)
- **Panorama and Slo-mo modes.** Modes are Night, Photo, Macro, Pro, Time-lapse and Video.
- **Four switches:** Looks engine (beta), Swipe looks on the picture, Simple Pro tools and Front low-light route. They stay on with no switch, and a phone that turned one off in 4.3.1 to 4.3.3 gets it back on once at the first 4.3.4 launch.
- **HDR levels:** no Burst HDR strength row and no Ultra HDR level row. HDR decides by scene.

### Kept from 4.3.3
- No grip pill in the top row.
- The Photo sheet shows Photo and Pro rows together, with no tab switch.
- Snappier animations and a faster launch, with imported looks loading off the main thread.

### Changed
- **One settings icon.** The gear at the end of the line under the picture is the only settings icon on the camera screen. It sits on the Look / Burst HDR bar in Photo, Macro and Night, and at the end of the Pro tiles and the numerals line in Pro, Video and Time-lapse. It opens the Photo sheet: Photo settings, Pro settings, and App settings for everything else. In 4.3.1 to 4.3.3 the gear opened full Settings directly and was missing in Pro, Video and Time-lapse.
- The flash button stays where 4.3.0 had it: top left in Photo, Macro and Pro, crossed out while Off.

### Fixed
- **Imported looks at launch.** A saved imported look no longer comes back at launch when "Keep my look between launches" is off. (4.3.3 restored it at every launch.)
- **4.3.3's notes were wrong about Pro.** The Pro section shows Burst HDR, Ultra HDR, quality, histogram, level, peaking, zebra, points and the Look, Tone, Photo intelligence and Settings links, not EV, WB, Focus and ISO.

### What to check
- Take a dim selfie and a dim back-camera shot: they should look like 4.3.0 again.
- The mode strip has no Pano and no Slo-mo.
- Settings has no Looks engine, Swipe looks, Simple Pro tools or Front low-light route switches, and the Photo sheet has no HDR level rows.
- The gear shows in every mode and opens the Photo sheet. App settings in the sheet opens full Settings.
- Pick an imported look, close the app and open it again. The look should be gone unless "Keep my look between launches" is on.
- The update installs over 4.3.3 without asking to uninstall.

### Known issues
- None known.

## [4.3.3] - 2026-12-16

UI polish: unified settings, flash always visible, snappier animations, faster launch.

### Changed
- **Single settings entry.** The small white grip pill in the viewfinder top row is removed. The gear icon at the right end of the Look · Burst HDR bar is now the only way to open settings — cleaner HUD, one less button to explain.
- **Flash icon always visible.** The flash icon shows in the top-left of the viewfinder at all times in Photo, Macro and Pro modes. Dimmed when off, accent-coloured when Auto or On — no more hunting for it.
- **Settings sheet shows Photo and Pro together.** Opening the settings sheet now shows both the Photo section (Flash, Timer, Ratio, Grid) and the Pro section (EV, WB, Focus, ISO) without needing to switch tabs. Pro controls are reachable from any mode.
- **Snappier animations.** UI tap response and panel transitions are noticeably faster (20–30% shorter across the board). The pill/tab spring has a crisper snap. App launch animation tightened from 450 ms to 280 ms.

### Fixed
- **Faster app launch.** LUT files and legacy data cleanup now load on a background thread instead of the main thread, reducing startup jank on phones with many imported looks.
- **Reduced unnecessary redraws.** The camera data bar no longer triggers a full UI redraw when telemetry values are unchanged, cutting render-thread work during live preview.

### What to check
- Viewfinder top row has no grip pill; only the data bar gear opens settings.
- Flash icon visible top-left in Photo mode when flash is Off (dimmed). Accent-coloured when flash is Auto or On.
- Opening settings sheet in Photo mode shows Flash/Timer/Ratio/Grid AND EV/WB/Focus/ISO without tapping a tab.
- Opening settings sheet in Video mode: Photo rows still present; Pro rows may be empty — confirm no crash.
- UI transitions feel noticeably snappier (taps, panel open/close, tab switches).
- After a cold launch with several imported looks, viewfinder appears without lag.

### Known issues
- None known.

## [4.3.2] - 2026-12-16

Hotfix: 4.3.1 shipped with the wrong applicationId and could not OTA-install over 4.3.0. Correct id restored.

### Fixed
- **OTA broken from 4.3.0.** The 4.3.1 APK carried the old applicationId (`com.aistudio.nikoscam.vxkmpq`); Android rejected it as a different app. 4.3.2 ships with the correct id (`com.nikezverapps.nikocam`) and OTA from 4.3.0 works again.

### What to check
- On a phone running 4.3.0, tap Check for updates. The 4.3.2 update should be offered and install without asking you to uninstall first.
- After updating, About screen shows 4.3.2.
- Settings gear is at the right end of the Look · Burst HDR bar, and viewfinder is clear.

### Known issues
- None known.

## [4.3.1] - 2026-12-16

Settings gear moved from the viewfinder overlay to the Look / Burst HDR data bar. The viewfinder glass is now clear.

### Changed
- **Settings gear relocated.** The ⚙ icon no longer floats over the live viewfinder. It now sits at the right end of the Look · Burst HDR row, keeping all controls in one zone below the picture. Tap it to open Photo Settings (Flash, Timer, Ratio, Grid). Tap the ⚙ inside that sheet to reach full App Settings.

### What to check
- Open the camera in Photo mode. Confirm there is no gear icon floating on the viewfinder.
- Tap the ⚙ at the right end of the Look · Burst HDR bar. Photo Settings sheet should open.
- Inside the Photo Settings sheet, tap the ⚙ in the header. Full App Settings should open.
- Switch to Pro or Video mode. Confirm the data bar shows numerals with no gear (gear only appears in Photo and Night modes).

### Known issues
- None known.

## [Unreleased]

- Nothing yet

## [4.3.0] - 2026-12-15

All six watermark layouts have been redesigned. Every layout now uses JetBrains Mono — a crisp, purpose-built monospaced typeface — for all text, giving the stamps a consistent, technical identity. The Gallery Mat layout is new in the picker, replacing the Palette Frame option.

### Added
- **Gallery Mat layout.** A clean white mat border surrounds the photo, with a footer strip below: the app badge on the left, brand name and shot details in the centre, and the timestamp right-aligned. The look suits printing and sharing where you want breathing room around the image.

### Changed
- **JetBrains Mono across all layouts.** Brand names, detail lines, tabular data and decorative text all use the bundled JetBrains Mono typeface (Regular and Bold weights) instead of system fonts.
- **Picker updated.** Gallery Mat replaces Palette Frame in the layout picker. Palette Frame is still applied to any photo where it was saved.

### Known issues
None known.

### What to check
- All six layouts in the picker: Frame, AMOLED, Data Block, Film, Gallery Mat, Viewfinder HUD.
- Text in every layout should appear in JetBrains Mono — recognisable by its clean, uniform spacing.
- Gallery Mat: white border, footer with badge + brand + details + timestamp.
- Photos stamped with Palette Frame before this update should still open with the Palette Frame look applied.

## [4.2.1] - 2026-12-15

The watermarks you stamp on your photos have a cleaner, more considered look. The Signature layout gets the biggest change: the app badge sits at the top on its own, the app name appears on a ruled line with thin horizontal lines extending to either side, and the camera details sit on a quieter line below. The separator between details throughout all layouts changes from the middle dot · to the bullet •, which reads more crisply at small sizes.

### Changed
- **Signature layout redesigned.** The single combined line "NIKO'S CAM | model | focal | aperture" is replaced by two lines: the brand name centred with thin horizontal rules, and a smaller "device • focal • aperture" detail line beneath.
- **Detail separator is now •.** All layouts that show camera details use the bullet (U+2022) instead of the middle dot (U+00B7). Photos stored with the old dot are still read correctly.

### Known issues
None known.

### What to check
- Signature layout: the badge, ruled brand line, and detail line should all be visible and centred.
- Apply any watermark layout to a photo taken before this update — focal length, aperture, shutter speed and ISO should still appear correctly.
- Film layout sidebar: shot numbers should still show on old photos.

## [4.2.0] - 2026-12-15

Dim rear photos are now made from the sensor's raw data, the way computational cameras build a low-light shot: several frames are lined up piece by piece and blended before the camera's own processing, so the photo keeps the viewfinder's look with less noise. The app decides this by itself from the light and the scene, with no new setting.

### Changed
- **Raw route for dim rear photos.** In Photo mode at 1x, when the room is dim (effective ISO 800 or more) and almost nothing in the viewfinder is blown out, the back camera takes 3 to 5 raw frames at the viewfinder's exposure (more in darker light) and blends them before any processing. The brightness and colour still follow the viewfinder. Bright scenes, scenes with a lamp or window blown out, flash, zoom, 0.5x, close-up, Night, manual exposure and RAW saving keep the 4.1.2 route.
- **Frames line up piece by piece.** Raw frames are aligned in small tiles instead of with one shift for the whole frame, so a slight turn of the phone or a near subject no longer leaves the corners or the foreground noisier.
- **Sharpest raw frame leads.** The raw blend is lined up with the sharpest frame and leaves clearly blurred ones out, as the normal blend already did.
- **The capture record says which way a shot went** ("route raw: dim, iso1331, 0.2% clipped, x4" or "route 3.1: high contrast ..."), how many tiles moved, and which frame was sharpest.
- "Merge frames in dim light" is respected: with it and HDR off, a dim shot stays one instant frame.

### What to check
- Back camera, a dim indoor scene with no bright lamp in view, handheld at 1x: compared with 4.1.2, cleaner shadows and fine detail, the same brightness as the viewfinder, no square patches of different grain. The record says "route raw".
- The same room with a lamp or window in view: the record says "route 3.1: high contrast" and the photo looks like 4.1.2.
- Bright daylight: looks the same as 4.1.2 ("route 3.1: bright").
- Open the camera, switch to the front camera and back, and to Video and back: no slower than 4.1.2, the viewfinder as smooth, Ultra HDR still on.
- Several dim shots in a row, handheld and a little shaky: none softer than in 4.1.2, and the next shot can be taken straight away.
- Settings > About: the app shows 4.2.0.

### Known issues
- Dim scenes with a bright lamp or window still use the 4.1.2 route. Raw for them needs the app's own tone step, planned next.
- Selfies do not take the raw route yet.
- A raw-route shot takes a moment longer to finish saving than a 4.1.2 shot, since the raw frames are blended on the phone.
- If the raw render cannot line up with the camera's own frame, the photo falls back to a blend of the same normal frames, which can be a little noisier than 4.1.2's longer shadow frame. The record then says "raw off".

## [4.1.2] - 2026-12-14

Filters now sit purely on top of the photo, and the viewfinder shows each filter exactly as the saved photo gets it. Dim selfies, merged shots and the longer shadow frame follow general rules across scenes, and the shutter press is a quick, smooth blink.

### Changed
- **Filters are a layer on top.** The picture under a filter is the same picture the shot saves with no filter, and the filter is applied on top, nothing more and nothing less. Nothing after the filter brightens, darkens or softens the photo any more. A photo that looks too dark is fixed in processing, never by changing the filter.
- **The viewfinder shows the filter exactly.** The live view now runs the same filter maths as the saved photo: imported .cube filters show exactly, the sharpness slider shows its detail live, grain is sized to the saved photo (close-up included), wide-colour (Display P3) photos are graded the same way in the viewfinder, and Dream Veil's glow is drawn as the photo draws it, from the filtered picture and just as wide. The preview updates straight away when Ultra HDR, RAW or the lens changes.
- **Close-up and 0.5x with a filter.** A photo with only a filter keeps the close-up crop and the 0.5x edge correction that the viewfinder shows.
- **Smoother shutter.** The ripple-like picture that flew into the thumbnail is gone. The press now shows a short, soft dim of the viewfinder, and nothing at all when the phone's animations are turned off.

### Fixed
- **Dim selfie face on every route.** The face is now brought to the brightness of the face on the screen on every front-camera route, including the multi-frame one, where 4.1.1 skipped it.
- **Curved line or ghost across the face in merged selfies.** Inside a face, where the frames disagree, the main frame now wins, and a single odd patch of alignment no longer leaves a seam.
- **Dark rear shots in dim rooms.** The longer shadow frame can now lift the shadows up to the viewfinder's level (never above it), and it is no longer skipped for scenes with posters or pictures of animals.
- **Noisy screen-flash selfies.** A selfie lit by the screen is blended from several frames again, as in 3.6.1, instead of one noisy frame.

### What to check
- The same scene with and without a filter (a built-in one and an imported .cube): the filtered photo looks like the plain photo with the filter on top, no darker, and matches the viewfinder.
- Open the camera with a filter already chosen, compare the viewfinder with the saved photo, switch lenses and compare again.
- Dream Veil on a scene with bright lamps or a window: the glow in the viewfinder is as soft and as wide as in the saved photo, close-up included.
- Move the sharpness slider: the detail changes live in the viewfinder, and the saved photo is not softer than the viewfinder suggests.
- Close-up mode and 0.5x with a filter: the saved framing matches the viewfinder. Close-up with a grainy filter: the grain looks about as strong as in the saved photo.
- Front camera, mirroring on, dim room, with a filter: the photo under the filter matches the same shot without one.
- Front camera, dim room, still and with a little head movement: the face is as bright as on the screen, with no line or ghost across the cheeks or glasses.
- Front camera with the screen flash in a dark room: the face is clean, not streaky.
- Back camera, a dim room: the shadows are not darker than the viewfinder.
- Press the shutter a few times: a short soft dim, no ripple. With animations off in the phone's settings: no animation.
- Settings > About: the app shows 4.1.2.

### Known issues
- The viewfinder shows the sharpness slider at screen scale, like the photo zoomed in, so on the whole photo it looks a little subtler. The grain's exact pattern in the viewfinder differs from the photo's, since both are random noise.
- Without a filter, a 0.5x photo still skips the edge correction and a close-up photo still keeps the full ultra-wide frame, as in earlier versions. Planned for a later update.
- A dim front shot can still use a shorter shutter than the viewfinder, and lights that flicker are not yet taken into account.

## [4.1.1] - 2026-12-14

Dim-room selfies with the face as bright as the screen, sharper handheld shots, and a longer shadow frame that now really cleans the shadows.

### Fixed
- **Dark face in dim-room selfies.** The whole selfie matched the screen but the face came out about 0.7 stops darker. The photo is now brightened slightly overall (never more than a quarter stop over the screen), then the face itself is brought up to the face on the screen. Blacks stay black.
- **Blurred handheld shots.** Each photo in a burst is now checked for sharpness: the sharpest one leads the blend and clearly blurred ones are left out. When the hand is shaky on a lens without stabilisation (like 0.5x), the photos use a shorter shutter.
- **Longer shadow frame barely used on steady shots.** Its safety limit held it to under a tenth of its strength. The limit now lets the darkest tones rise very slightly and the middle tones move a little, while the deep shadows stay no brighter than the viewfinder's.

### What to check
- Front camera, a dim room: the face is about as bright as on the screen, the rest of the photo is not brighter than the screen, beard and hair keep their detail and no part of the face turns grey or flat.
- Front camera, a dim room with a lamp or window behind you: the hair and the room are not brighter than the screen showed.
- Back camera at 0.5x, handheld with a little movement, next to the stock camera: the shot is about as sharp.
- Back camera, a very dark room, handheld and a little shaky: the shot is not darker or grainier than in 4.1.0.
- Ultra HDR on, a handheld shot with lamps in it, opened in Google Photos: no glow sitting beside the lamps.
- Back camera, steady, a dim room with dark corners: the corners are cleaner than in 4.1.0 and not grey.
- Back camera, bright daylight: looks the same as 4.1.0.
- Ten quick shots in a row on each camera: every one is in the gallery.
- Settings > About: the app shows 4.1.1.

### Known issues
- The very darkest parts of a dim selfie face can stay darker than on the screen: the camera's own photo has already made them black, and brightening them would only turn them grey.
- A blend with fewer photos (blurred ones left out) can show a little more grain.
- Screen flash and the early dark frames from before the press are unchanged from 4.1.0.

## [4.1.0] - 2026-12-13

Cleaner shadows on the back camera and clean dim-room selfies: the camera now takes a real longer exposure for the shadows instead of brightening them afterwards.

### New
- **Scene-adaptive HDR (back camera).** When a scene has deep shadows, the bright photo of the HDR blend becomes a longer exposure (up to 1/15 s in hand, longer on a tripod). It is used only in the shadows, never on bright lights or moving things, so dark areas come out cleaner with less grain, while blacks stay as deep as the viewfinder shows and the photo keeps the viewfinder's brightness. Bright, even scenes are unchanged.

### Fixed
- **Smeared, streaky skin in dim-room selfies.** 4.0.5 let the camera pick a shorter shutter at twice the screen's gain and then cleaned the noise hard. Each photo now takes the exposure the screen shows (about 1/15 s) with light processing, and up to six are blended, so dark areas keep their shades instead of going pure black. A face is only brightened when it is darker than the room behind it.

### What to check
- Back camera, dim room, handheld, next to the stock camera at 100% zoom: shadows are as deep (not grey) and cleaner, with no fringe or glow around lamps and no blur.
- Back camera, the same room with the phone resting on something steady: the shadows are cleaner still and the shot is sharp.
- Back camera, bright daylight and the sky: looks the same as 4.0.5.
- Front camera, dim room: the face is about as bright as on the screen, the skin shows real texture with no smear or vertical streaks, and the beard and hair keep their detail. Hold still for about half a second.
- Front camera, bright room: looks the same as 4.0.5.
- Ten quick shots in a row on each camera: every one is in the gallery.
- Settings > About: the app shows 4.1.0.

### Known issues
- Screen flash still sets its photos from the reading taken before the screen lights up, so the extra light does not yet lower the noise.
- The longer shadow frame is on the back camera only. The early dark frames that stock cameras keep from before the press are planned for later.
- The pictures are close to 3.1 but not identical, as in 4.0.5.

## [4.0.5] - 2026-12-13

Photos go back to the 3.1 picture: real blacks, natural skin texture and hair detail, on the front and rear cameras.

### Fixed
- **Flat grey blobs in hair, beard and clothes.** Shadows are no longer lifted into a grey floor; dark areas keep real black and their shades, like 3.1.
- **Smeared, watercolour skin on selfies.** Skin keeps its full detail and sharpening again, and the extra noise reduction from 4.0.4 is gone.
- **Glow around edges and a flat, squashed look.** The local shadow lift, mid-tone hold and base look added after 3.1 are off.
- **Dim selfies.** In a dim room the front camera again saves the camera's own photo, as 3.1 did, instead of a blend of four photos.
- **Frame blending.** All frames are taken with the camera's own tone curve and planned exposures again (no late reference frame), as in 3.1.
- **Ultra HDR.** Blended photos keep their HDR brightness again, still capped so the sky never glows past what the plain picture shows.

### What to check
- Front camera, bright room: skin looks natural, not smeared or plastic, and the face is about as bright as on the screen.
- Front camera, dim room: the photo saves at once, the face is not darker than the screen, and the selfie faces the right way in other gallery apps too.
- Front camera, dim room with screen flash: the screen lights up, the photo saves and the face is lit.
- Back camera, bright sky with dark shadows, Burst HDR off and then on: clouds keep detail, shadows have detail and are not grey blobs, the shutter does not feel slow.
- Back camera at 2x or more, and one shot with a Look on: sharp with no halos, and the Look's colour is as expected.
- Ultra HDR on: open a sky photo in Google Photos and in our gallery; the sky must not glow far brighter than the plain picture.
- Night / Deep Night, and RAW saving on: the shot finishes and both files appear.
- Ten quick shots in a row on each camera: every one is in the gallery.
- Settings > About: the app shows 4.0.5.

### Known issues
- The pictures are close to 3.1 but not identical: the Looks engine, the graphics-chip finish and some safety and flash fixes from later versions stay.
- Going back to the 4.0.4 processing needs a new build (the restore has no Settings row).
- On a blended shot with a dark frame, the HDR brightness map can sit slightly off the re-toned highlights, as it did in 3.1.

## [4.0.4] - 2026-12-13

Cleaner selfies: shadows and skin stop turning blotchy, bright coloured lamps stay soft, and the face match finally runs on the front camera.

### Fixed
- **Blotchy, waxy skin and crushed hair on selfies.** The shadow lift no longer pushes crushed, noisy dark pixels up into patches. Where the normal frame is crushed, the brighter frame now takes over smoothly, and the bright frame of a front selfie is a little brighter (+1.3 stops) so shadows have real detail to use.
- **Less noise in selfie shadows.** The single dark and bright frames of a front selfie get the camera's high quality noise reduction.
- **Hard, clipped patch around a bright coloured lamp.** The highlight check now looks at the brightest colour channel and the mask edges are feathered, so a cyan or orange lamp stays a soft glow instead of a flat disc with a speckled patch. White walls and clouds stay white.
- **The face brightness match now runs on the front camera.** In 4.0.3 it never ran on this phone, because the front sensor is not 4:3.
- **Colour shifts inside a burst.** The white balance the viewfinder settled on is kept for every frame of the burst.
- **Block seams from frame alignment.** When more than 30% of tiles move, the whole picture uses one shift instead, and neighbouring tile shifts are smoothed.

### What to check
- Take a selfie indoors with a coloured lamp in view: the skin should look smooth, not waxy or blocky, the hair should keep detail, and the lamp should be a soft glow.
- Take a selfie in a dim room: it should look as bright as the viewfinder, with clean shadows and no new grain step.
- Take a selfie against a window or bright clouds: the clouds keep their detail and the whites stay neutral, not bluish.
- Take a rear shot of a scene with moving leaves or people: no ghosting or seam lines.
- Open an Ultra HDR shot in your gallery app: no halo, no sudden brightness jump.
- Settings > About: the app shows 4.0.4.

### Known issues
- These fixes are tuned from numbers and test pictures, not yet judged on a phone, so the limits may need a nudge.
- In very dim rooms the shadow lift is gentler, so a selfie can come out a touch darker than the viewfinder.
- The high quality noise reduction for dark and bright frames runs only on the front camera below 2x zoom; rear fusion shots are unchanged.
- The cyan flare some selfies show next to a lamp is a reflection inside the lens, which no software step removes.

## [4.0.3] - 2026-12-13

Selfies get the viewfinder's exposure and a face that is not left dark, and the frame merge gets cleaner colour in the shadows.

### Fixed
- **Selfies no longer come out far brighter and muddier than the viewfinder.** A normal front selfie took a single frame that the camera exposed on its own (about three stops brighter than the viewfinder), and the match then pulled it back down. That frame now uses the viewfinder's exposure, with a shorter shutter when your hand is shaky.
- **Faces under bright lamps are lifted toward the viewfinder's face brightness.** Only the face area is brightened, never above what the viewfinder showed and never in the bright parts.
- **Colour blotches in dim shadows.** Merged dim shots get a gentle colour clean-up in the shadows that leaves edges and brightness alone.
- **Dark hair and shadows are no longer crushed by the brightness hold.** The hold fades out in the deep shadows.
- **Merge:** frames are aligned per tile instead of one shift for the whole picture, merge weights follow the noise, and a frame whose colour differs from the normal frame (a flare or a colour shift) is left out of that area.

### What to check
- Take a backlit selfie under ceiling lamps: the face should look as bright as the viewfinder's face, hair and glasses without a pale halo, lamps not flat white.
- Take a dim indoor selfie: skin keeps its warmth, no colour blotches, no ghosting on hair or fingers. Shake the phone a little: the shot should stay sharp.
- Take a selfie with a bright lamp in frame: no new coloured flare or ghost.
- Take a daylight shot with blue sky and clouds: clouds keep their detail, no seams or blocky shadows in the sky.
- Open an Ultra HDR shot in your gallery app: no halo, no sudden brightness jump.
- Settings > About: the app shows 4.0.3.

### Known issues
- The new selfie, colour and merge steps are tuned from numbers, not yet judged on a phone, so the limits may need a nudge.
- A selfie that is not mirrored and needs no other processing is saved as the camera's own file, so the face lift and colour clean-up do not run on it (the viewfinder exposure still applies).
- The cyan blob some selfies show near lamps may be a flare of the lens itself; this release only stops merge frames from making it bigger.

## [4.0.2] - 2026-12-13

Saved photos now sit on the viewfinder's brightness, and crushed blacks are lifted a little.

### Fixed
- **Photos no longer come out brighter than the viewfinder.** After the picture was matched to the viewfinder, the shadow-detail step lifted every shot by about half a stop. The picture now returns to the viewfinder's brightness, keeping the local detail.
- **Pure-black patches in shadows.** Pixels that came out crushed to solid black are lifted up to 10 levels when the viewfinder shows no such blacks, so faces and dark clothes keep some detail.

### What to check
- Take a daylight shot and a dim-room shot: the saved photo should look as bright as the viewfinder, not brighter.
- Take a backlit face or a shaded corner: the face should not be darker than the viewfinder and shadow detail should still show.
- Take a very dark scene, like a night sky or a TV in a dark room: the blacks should stay black, not grey and milky.
- Take a bright sky with clouds: the clouds keep their detail. Open an Ultra HDR shot in your gallery: no halo.
- Settings > About: the app shows 4.0.2.

### Known issues
- Matching the viewfinder brightness takes back part of the shadow brightening, so shadows look a little less lifted than in 4.0.1.
- Very dark scenes can look slightly grey because of the small black lift.

## [4.0.1] - 2026-12-13

Photos look like the viewfinder again: the soft background behind people is gone, and dim selfies are merged from several frames like every other shot.

### Fixed
- **No more cut-out look on selfies.** The soft background effect could leave hair edges looking cut out and the background smeared. It is removed, so the person and the background are left exactly as the camera saw them.
- **Dim selfies are merged.** In low light, selfies took one single frame. They now go through the same frame merge as every other photo, so shadows and faces are cleaner.

### Removed
- **Soft background behind people** (added in 4.0.0) and the hidden "Front low-light route" switch.

### What to check
- Take a selfie indoors in the evening: it should match the viewfinder brightness, with a clean face and no cut-out hair edge. Compare the noise with a 4.0.0 selfie.
- Take a bright selfie and a rear shot in daylight: same look as before, and the selfie is not flipped the wrong way.
- Open an Ultra HDR photo of a person in your gallery app: no halo, and the background is sharp, not blurred.
- Settings > Advanced: no "Front low-light route" row, and the app shows 4.0.1.

### Known issues
- The extra face brightening for very dark selfies (a 4.0.0 feature) no longer runs; dim faces rely on the frame merge instead.

## [4.0.0] - 2026-12-13

A new app ID, photos built from the sensor's RAW data, a soft background behind people, and the retuned looks.

### Install this one by hand
- **4.0.0 is a new app (com.nikezverapps.nikocam).** The in-app updater can't move you to it. Download the APK from this release, install it, then uninstall the old Niko's Cam. Your photos stay in the gallery; settings start fresh.

### Added
- **Photos from RAW.** In Photo mode at 1x, front and rear, the burst is merged from the sensor's RAW frames and turned into the picture on the graphics chip, so dim shadows keep detail the camera's own JPEGs crush. Each picture is checked against the camera's JPEG first; if the framing or colour doesn't match, the JPEG path is used as before.
- **Soft background behind people.** In Photo mode, when the on-phone model finds a person with a visible face filling a fair part of the frame, the background is softened like a wide lens. The person is left exactly as they were. No new mode.

### Fixed
- **Swiping between photos works again.** In the photo viewer the zoom was taking every finger drag, so the next photo never came. Now one finger swipes, two fingers zoom.
- **Smoother gallery viewing.** The photos either side are loaded ahead, a zoomed photo can't be dragged off the screen, a photo you swipe away goes back to whole, zooming in loads the full-size picture so detail stays sharp, and a photo opened from the grid opens at once.
- **Grid tiles update after finishing.** A photo that finishes while the gallery is open now shows its finished picture, not the instant one.

### Changed
- **Looks retuned as one family.** 12 of the 20 looks get subtler, vibrance-led recipes; The Big Screen, The Late Scene and The Last Light stay as they were. Colour looks hold back half their colour on skin.
- **The newer look engine is used for every phone.**

All new processing runs in the background (default on, no Settings rows).

### What to check
- Install 4.0.0 next to the old app, open it, then remove the old one.
- A selfie and a rear shot in a dim room at 1x: shadows show more detail and less grain than 3.6.1. The photo record's pipe line starts "raw on".
- A portrait of someone at arm's length in Photo mode: background soft, face and hair edges clean, no halo. The record shows "portrait".
- A landscape, a person far away, or hands holding a menu with no face: no blur at all.
- Take a dim 1x selfie and press back straight away: the photo still finishes, with no error.
- A few looks (Green Label, Warm Memory): subtler colour, skin stays natural.
- Gallery: swipe left and right through photos, pinch to zoom and pan, swipe on and come back (the photo is whole again).

### Known issues
- RAW photos cover Photo mode at 1x only. HDR bracket shots, Night, zoom, Macro and flash still use the camera's JPEGs.
- The RAW frames are still merged on the main processor; only turning them into the picture runs on the graphics chip. Timing is in the photo record.
- The soft background uses the person outline only, with no depth: everything behind is blurred evenly, and objects held out in front of the person can blur too.
- A photo with the soft background is saved without the extra HDR brightness layer, so it looks the same on every screen.
- A Photo shot that needs no processing at all (no HDR, no look, nothing to change) skips the soft background.

## [3.6.1] - 2026-12-13

Front camera fixes from the 3.6.0 test: dim selfies, the screen light and the words on the lit screen.

### Fixed
- **Dim selfies no longer go dark.** The front camera's frames in a dim room now get the camera's light processing, the same the viewfinder uses, so the darkest parts keep their detail instead of going to black.
- **Skin and hair detection starts.** In 3.6.0 the release build renamed a part the on-phone model needs, so it never ran. The photo record now also says why if it fails.
- **Words on the lit screen are readable.** Mode names and the status lines turn dark while the screen is lit warm.

### Changed
- **Slower, steadier dim selfies.** Frames use the viewfinder's own 1/15 s (1/30 s when your hand is moving) at a lower ISO, and 4 to 6 frames are merged.
- **Screen light only when it helps.** With Flash on, the screen lights only in a dark scene. When it fires, the whole screen lights up, viewfinder included, and shows "Hold still".

All changes run in the background (default on, no Settings rows).

### What to check
- A selfie in a dim room: face brighter, shadows show detail, less grain than 3.6.0.
- A selfie with Flash on in daylight: no screen light.
- A selfie with Flash on in a dark room: whole screen lights warm with "Hold still".
- While the screen is lit warm, mode names and status text are easy to read.
- A portrait: the photo record shows skin and hair in the scene line, or "model" and a reason.

### Known issues
- Selfies far from the screen, or group selfies, get little help from the screen light; the RAW merge for selfies comes next.
- A selfie at 1/15 s can blur if you or the subject move.

## [3.6.0] - 2026-12-13

Faster shutter, finishing on the graphics chip, and skin, hair and sky handled apart. Also brings everything planned for 3.5.4.

### Added
- **Zero shutter lag.** When a shot's planned exposure matches the viewfinder, the camera uses the frame from the moment you pressed, not one taken after. The photo record shows the gap it saved.
- **Finishing on the graphics chip.** Local contrast, sharpening and zoom sharpening now run on the GPU. Each step is first checked against the old result on a small crop; if it differs, that step stays on the main processor.
- **Skin, hair and sky handled apart.** An on-phone model finds skin and hair, and sky is found from the top of the frame. Skin gets less contrast, sharpening and filter colour; hair keeps its own colour through the colour steps; sky gets less contrast and no sharpening.
- **Flash selfies merge 3 or 4 frames** instead of one.
- **Filter guard.** Strong looks no longer clip highlights or crush shadows, and a look's vignette eases off where the corners were already dark.

### Changed
- **HDR follows the scene.** The HDR strength settings are gone; the strength is picked for each scene automatically.
- **Flash button.** Always shown and off each time the app opens. It is hidden in Macro and when close-up switches on.
- **Fewer Settings rows.** Looks engine, Simple Pro tools and Swipe looks are always on, with no rows.

### Removed
- Panorama and Slow motion modes. Timelapse stays.

All new processing runs in the background (default on, no Settings rows).

### What to check
- Press the shutter on something moving: the photo matches the moment you pressed.
- A portrait in good light: skin looks smooth and natural, not crunchy, while hair and clothes stay sharp.
- A filtered portrait (for example Green Label): skin keeps a natural tone and hair keeps its colour.
- A landscape with sky: the sky is clean, with no halo or grain along the skyline.
- Shot-to-save time compared with 3.5.3: it should be shorter.
- A flash selfie in a dark room: sharper and cleaner than before.
- Macro: no flash button. Reopen the app: flash is off.

### Known issues
- Not judged on a phone yet. Each new step has a hidden switch and starts on.
- RAW frames are not merged into the photo yet; that waits for phone testing.
- The app is about 30 MB bigger because of the skin and hair model.
- Sky is found by brightness and colour, so a pale blue wall at the top of a frame can be taken for sky.

## [3.5.3] - 2026-12-12

Natural hair and skin colour in dim merged photos.

### Fixed
- **Blue-tinted hair and orange skin in dim merged photos.** When several frames were merged, the camera's tone curve was put on each colour channel apart. In the darkest tones that curve bends steeply, so a dark colour drifted: dark hair went blue and skin went orange. The curve is now applied as one brightness change per pixel, so each colour keeps its hue. Greys and neutral tones come out the same as before. This covers the front and rear cameras.

It runs in the background (default on, no Settings rows).

### What to check
- An indoor portrait or selfie in a dim room: dark hair stays brown or black, not blue, and skin is not pushed orange.
- Hair in different light (window light, warm lamp, shade): the hair colour matches what you see.
- A low-light shot of a grey or white wall: the same tone as 3.5.2, with no new colour cast.

### Known issues
- Not judged on a phone yet. It has a hidden switch and starts on.
- Processing still runs on the phone's main processor, not the GPU.
- Strong filters can still clip highlights and crush shadows (seen with Green Label), and Warm Memory's vignette darkens the corners of flash photos. A fix for both is next.

## [3.5.2] - 2026-12-12

Cleaner selfies in dim rooms, and no coloured fringe along dark edges.

### Fixed
- **Dim selfies.** The front camera took its photo at a shutter four times shorter than the viewfinder (1/120 s at ISO 1212 against 1/32 s at ISO about 450) and brightened it afterwards, which gave the painted look and blew out white clothes. Each frame now takes the viewfinder's own exposure, held to 1/30 s, and three frames are merged (four in very dim light).
- **Coloured fringe along dark edges.** The local contrast pass worked on each colour channel apart, so dark hair against an orange wall got a tinted halo. It now lifts brightness only.
- **3.5.1 notes corrected.** 3.5.1 merged dim selfies only from about ISO 800 in the viewfinder, so in an ordinary dim room it still took one frame. 3.5.2 merges in every room where the front low-light route runs.

Both run in the background (default on, no Settings rows).

### What to check
- A handheld selfie in the same dim room as the 3.5.1 test: the face shows skin texture instead of smudges, the white shirt keeps its folds, and the photo is about as bright as the viewfinder.
- The record for that selfie shows 3 frames and a shutter near 1/30 s.
- A Burst HDR selfie against a coloured wall: no orange or other coloured outline around hair or face.
- A quick selfie while moving: no double edges from the merge.

### Known issues
- None of these fixes has been judged on a phone yet. Each has a hidden switch and starts on.
- A selfie now takes about three frames' time at up to 1/30 s each, so hold still a moment longer.
- Processing still runs on the phone's main processor, not the GPU.

## [3.5.1] - 2026-12-12

Fixes for shadow lines in Burst HDR and for dim selfies on the front camera.

### Fixed
- **No pale band along a shadow line in Burst HDR.** On a repeating pattern (tiles, bricks) the brighter extra frame could line up one tile off, and its sunlit side leaked into the shade. The blend now treats a near-white or near-black patch as a limit, so a misplaced frame sits out there.
- **No dark rim along a shadow line in Burst HDR.** The shadow lift now lifts shade next to a bright edge like the rest of the shade.
- **Cleaner selfies in dim light.** The face brightening only runs for a face that is dark against its own background, and adds at most 0.7 stops. Dim selfies now merge 3 or 4 frames even handheld, at the shutter speed the camera picks, instead of one noisy frame brightened afterwards.

All three run in the background (default on, no Settings rows).

### What to check
- Tiles or bricks with a sharp shadow line, in Burst HDR with no filter, next to your stock camera shot: no pale strip and no dark rim along the line.
- A selfie in a dim room, handheld: less grain and smudging on the face than 3.5.0, and the face is not pushed much brighter than the room.
- A selfie in a dim room with a bright window or lamp behind you: the face still comes out lifted.

### Known issues
- None of these fixes has been judged on a phone yet. Each has a hidden switch and starts on.
- The bracket frames can still line up one tile off on a repeating pattern. The fix keeps such a frame out where it is near-white or near-black, which is where the band showed.
- The 3.5.0 known issues still apply.

## [3.5.0] - 2026-12-12

A cleaner default look under every filter, brighter shadows and steadier highlights in Burst HDR, and a Settings page with far fewer switches.

### Changed
- **New default look.** Every photo now gets a gentle base look before any filter: shadows open up while blacks stay black, near-white detail is held, and colour is clean and a little restrained. Filters are graded on top of it. It is skipped in Night and for the front camera's low-light route.
- **Shadow detail in Burst HDR.** Dark areas of bracketed photos are lifted as whole areas, so faces in shade and dark corners open up without halos along bright edges. It lifts less in noisy, high-ISO light.
- **Steadier bracket merge.** The darker and brighter bracket frames are now shot with one fixed tone curve, so they line up with the main frame more exactly before they are merged. Photos where that curve is not available fall back to the old merge.
- **Fewer switches in Settings.** Eleven fixes no longer have a Settings row and simply stay on: natural skin colour, zoom enhance, simple brightness, the look strip, live swatches, the processing indicator, highlight guard, and the three front low-light comparison switches. Highlight safe finish stays off. Photo intelligence lists skin colour, zoom detail and bright and dark areas as always on.

### Known issues
- Swipe looks, smooth viewfinder and simple Pro still have Settings rows, so Settings shows 8 switches, not 6.
- The viewfinder does not show the new default look yet. Brightness matches, but the lifted shadows and colour only appear in the saved photo.
- Nearly every photo is now finished in the app, so the processing indicator shows more often and the camera's own JPEG is replaced. Time and heat per shot are not yet checked on a phone.
- None of these changes has been judged on a phone yet. Each has a hidden switch and starts on.

### What to check
- A backlit portrait in Burst HDR next to your stock camera shot: the face in shade opens up, the sky keeps its colour, no halo along the edge.
- The same scene with a few filters: each filter still reads as itself on top of the new look.
- A dim room at high ISO: shadows are not lifted into grain.
- A lamp or bright window in Burst HDR: no ghost or colour shift where the bracket frames meet.
- Take 10 quick photos in a row: each finishes in reasonable time and the phone does not get hot.
- Open Settings: the removed rows are gone, and the camera behaves as before you updated.

## [3.4.0] - 2026-12-11

Flash photos that come out lit, a hold-to-adjust brightness control that no longer fights the Looks swipe, safer saving, and more stock-like highlights.

### Fixed
- **Flash photos.** The viewfinder and the flash pre-flash now run at the same frame rate as the photo, so the shot keeps the exposure the pre-flash found. Before, a flash photo could come out almost black or very grainy. The flash photo is also no longer pulled toward the unlit viewfinder, and Auto flash only counts as flash when it will really fire.
- **Never lose a shot.** A failed save now says so instead of staying silent, free space is checked before a photo is overwritten, flipping the camera or changing mode in the middle of a shot waits, closing the camera ends a burst at once, and a lost frame in a bracket no longer loses the photo.
- **Highlights.** Bright lamps and clouds in Burst HDR keep a rolled-off face instead of a flat white disc. A big white area no longer gets a darker rim, and close-ups at 0.5x match the viewfinder brightness.
- **Ultra HDR.** A photo whose highlights were reshaped is saved as a plain JPEG, so no gallery shows a wrong boost.
- **Camera and metering.** Night keeps its boost for stills, tap-to-focus regions are cleared when they should be, the front camera tap follows the mirror setting, Night turns the torch off, Deep Night follows the chosen ratio, panorama works right to left, the photo's time is the time of the shutter press, and slow shutters read like 0.5".
- **Gallery, editor and viewer.** Back from the editor lands on the edited photo, thumbnails refresh after an edit, edited copies keep date, ISO and place, a photo still being finished switches to the finished picture, videos resume after the app goes to the background, and error messages use plain sentences.
- **Interface.** Flip and mode changes dim during a capture, the volume key does nothing behind Settings, the lens name matches the lens in use, and the Pro strip fits narrow screens.

### Changed
- **Hold for brightness.** Press and hold the picture, then slide up or down to change brightness from -3 to +3. A quick swipe up still opens Looks, a swipe down still opens the drawer. The hold locks focus; tap the picture to unlock.
- **Timer and flash reminder.** A small word at the top shows when a timer or flash is set.
- Photo file names end with milliseconds so two shots in one second never clash.

### Known issues
- Every fix has a hidden switch and starts on; none has a Settings row yet.
- The hold-for-brightness feel (timing and step size) and the flash fix are not yet judged on a phone.

### What to check
- Dark room, flash On, on both phones: the photo is lit and clean, not black or grainy.
- Press and hold the picture and slide: the picture gets brighter and darker, then a normal photo matches the screen. Quick swipes still open Looks and the drawer.
- A lamp or bright sky in Burst HDR next to your stock camera shot: lamp face keeps detail and the wall texture stays.
- Take a photo and flip the camera straight away: nothing is lost.
- Close-up at 0.5x and 2x zoom indoors: brightness matches the viewfinder.
- Edit a photo, press Back, and check its details keep ISO and place.

## [3.3.2] - 2026-12-10

A quieter look sweep, filters that read a little stronger, and double tap to zoom in the gallery.

### Changed
- **Aurora curtain sweep.** The bright vertical band is gone. When you swipe the picture the edge between the old and new look is soft and wavy, with faint teal, violet and rose ribbons and a few small stars behind it. It is deliberately quiet and fades the moment you let go.
- **Filters read a little stronger.** Every colour filter look (Colour, NcineLook, Cinema and the rest) now draws about 15% stronger at the same slider position, in the viewfinder and in the saved photo. Black and white looks and imported LUT looks are unchanged.

### Added
- **Double tap to zoom in the gallery.** Double tap a photo to zoom in on the spot you tapped; double tap again to go back. Pinch and pan work as before, and the photo stays put while zoomed.

### Known issues
- A filter pulled to its strongest setting can clip a little more than before. If a look feels too strong, lower its slider.
- The boost has no switch in Settings yet.

### What to check
- Swipe the picture across several looks: the sweep is faint, smooth and never a bright line. Try it with large text and a fast flick.
- Take the same scene with Portra, Matte and The Late Scene: the photo should not look darker than the viewfinder, and clouds should keep their detail.
- Take a Mono and a Sepia photo: pure grey or sepia, no colour cast, and the same as the viewfinder.
- Gallery: double tap a photo to zoom into the tapped spot, double tap again to zoom out, pan while zoomed, and swipe to the next photo when not zoomed.

## [3.3.1] - 2026-12-09

The look swipe now works on the viewfinder, and the update download is about half the size.

### Fixed
- **Swiping the picture changes the look.** In 3.3.0 the viewfinder's own zoom handling took the drag first, so only the arrows and section names worked. Now one finger sliding left or right changes the look with the light sweep, anywhere on the picture. Two fingers pinch to zoom as before. Tapping to focus, holding to lock focus and the vertical swipes are unchanged. If a second finger lands in the middle of a sweep, the look springs back to the one you had.

### Changed
- **Smaller update.** The app file no longer carries code for emulator-only chip types (x86 and x86_64), so the download shrinks from about 86 MB to roughly half. Phones (arm64 and the older 32-bit ARM) are not affected. The app will not install on x86 tablets, Chromebooks or x86 emulators.

### What to check
- Look screen: slide one finger left and right on the picture. The look changes, the warm band follows the finger, and it starts smoothly with no jump. Release early to see it spring back.
- Pinch with two fingers on the Look screen: it zooms. Slide with one finger, then add a second: the look springs back.
- Tap to focus, hold to lock focus, swipe up and down for the drawer, and swipe on the mode words: all still work.
- Settings or the update card: the new update downloads noticeably faster than 3.3.0 and installs normally.

### Known issues
- If you start a sideways slide and then add a second finger, the look springs back but that pinch does not zoom; lift both fingers and pinch again.
- Turning "Swipe looks on the picture" on or off fully applies the next time the camera restarts.
- "Simple Pro tools" only applies with the polished camera screen on.
- On a very hot phone the sweep shows only the band, not the old look.

## [3.3.0] - 2026-12-09

Looks you swipe, live on the picture, and a Pro mode with one row of tools.

### Changed
- **Looks swipe on the picture.** The row of look tiles is gone, and with it the lag. The viewfinder is the preview: swipe it left or right and the next look appears inside a soft band of warm light that follows your finger. Let go past a quarter of the way, or flick, and it stays; let go earlier and it springs back. Under the picture there are only the section names (Mine, Colour, NcineLook, Cinema, B&W): tap one to jump to its first look. The two arrows are still there as a tap path. The extra live-tile preview stream is no longer opened.
- **Pro mode is simpler.** One row of six tiles (ISO, Shutter, EV, White balance, Focus, Shadows) shows each value and opens its tool. The top bar, the readout row and the eight-button strip that repeated the same numbers are gone. On narrower phones the tiles sit in two rows of three. The mode words are back under the shutter.
- **Tap anywhere to close a Pro tool.** A tap on the picture closes the open ruler (Shadows too) and only closes it: no focus, no photo.
- Two new switches in Settings > Advanced bring the old screens back: "Swipe looks on the picture" and "Simple Pro tools". Photo processing, HDR, RAW and video are unchanged.

### What to check
- Look screen: only section names under the picture, no tile row, smooth picture.
- Swipe left and right: a warm band follows the finger and the old look fades behind it. Release past a quarter or flick: it stays. Release early: it springs back.
- Press the shutter in the middle of a swipe: the photo has the look you were heading to and nothing hangs.
- Front camera, rotation, and reduced motion on (the look should change at once, no band).
- Pro: six tiles with live values, each opens its tool; tap the picture to close it. The shutter, the tiles and dragging the ruler still work.
- Settings > Advanced: turn both new switches off and check the 3.2.0 screens return.
- Largest text size and TalkBack on the new screens; compare tile text on a narrow phone.

### Known issues
- Turning "Swipe looks on the picture" on or off fully applies the next time the camera restarts.
- "Simple Pro tools" only applies with the polished camera screen on.
- With reduced motion the look changes at once, with no light sweep.
- On a very hot phone the sweep shows only the band, not the old look.

## [3.2.0] - 2026-12-09

A live look strip, a brightness dot that follows your touch, new Pro tools, and the old screens are gone.

### Added
- **Live look strip:** tap Look and one row of tall frame tiles opens under the viewfinder. Every tile is the live camera with its look on it, drawn on the phone's graphics chip, so the row moves as smoothly as the viewfinder. The viewfinder stays full size; a small card over the picture shows the look's full name, its feel and the strength. Swipe the picture to step through looks. The Slide tab is now called NcineLook.
- **Brightness dot that follows your touch:** tap the picture and the dot sits beside the focus ring. Drag it anywhere, tap it to open the ruler, double tap to reset. It also works while filming (not in slow motion).
- **Pro readout bar:** lens, focus, white balance, shutter and ISO in one pitch-black bar at the top in Pro. Tap an item to open its tool.
- **Thinner Pro brightness ruler** and a **Shadows tool** in the Pro tool strip (same shadows value the tone sliders already used).

### Changed
- **The old Simple and Classic screens are removed.** The Rangefinder is the only screen. Old saved choices still load and open the Rangefinder.
- **Safer startup:** if the app fails to start twice in a row, the third start turns off the live tiles and the touch-following dot for that start and shows the Rangefinder.
- The camera now opens one extra tiny preview-only stream in Photo mode for the live tiles. If a phone refuses it, the app quietly goes on without it and the strip shows the older still swatches.
- Photo processing, HDR, RAW and video are unchanged, with or without a look.

### What to check
- Open the look strip on the back and the front camera: tiles move with the viewfinder, upright, and mirrored on the front camera.
- Take photos with RAW and Ultra HDR on and off while the strip is open: brightness matches the viewfinder and nothing falls back to a plain JPEG.
- Switch lenses (front/back, 0.5x/1x) several times with the strip open, then go to Video and back to Photo and Night. Press Home and come back. No freeze, black preview or camera error.
- Film 1080p30 and 4K60 and drag the brightness dot while recording: the clip's brightness changes and the frame rate does not stutter. In slow motion the dot is hidden.
- Tap to focus: the dot lands beside the tap and can be parked by dragging.
- In Pro: the top bar (lens, focus, WB, shutter, ISO), the thinner ruler, the Shadows tool and Reset.
- Update from an old install that was set to Simple or Classic: it opens on the Rangefinder.
- After five minutes in Photo with the strip closed, check the phone's warmth and battery. Check Settings and the Pro bar at a large font size.

### Known issues
- The extra preview stream is on for the whole Photo session, even with the strip closed. A phone that accepts it but handles it poorly (lower preview rate, more heat) is not caught by the automatic fallback.
- Live tiles do not draw grain, the ultra-wide edge correction or the close-up crop, and they are not used with the Looks v2 engine (the older still swatches show there).
- Double tap to reset the brightness dot makes a single tap wait about 0.3 seconds.
- A slow-motion clip has no brightness control.

## [3.1.9] - 2026-12-09

A clearer looks panel, roomier mode names, a clearer watermark and a smoother viewfinder.

### Changed
- **Looks panel, one row:** five tabs (Mine, Colour, Slide, Cinema, B&W) over one strip of bigger swatches. Every look name shows in full on two lines. The swatches now take on each look's contrast and tints, and the picture above stays almost fully visible while you choose.
- **Mode names** scroll in a roomy row (16 px): swipe or tap, and the chosen mode centres with a small yellow dot.
- **The new screen only:** the Camera screen (Simple and Classic) and Polished camera screen rows are gone from Settings, and a phone left on an old screen returns to the Rangefinder on first launch. The old code stays inside the app for now and is removed in 3.2.
- **Watermark text is clearer:** about 30% larger and brighter in the three frame styles, camera and exposure on the left, author and date on the right. The photo itself is unchanged.
- **Smooth viewfinder (new switch in Settings > Advanced, on):** the photo viewfinder can run up to 60 frames a second when the light allows, to cut the lag when panning. Dim-light exposure is unchanged. Switch it off if the viewfinder looks darker or noisier.
- **Screen stays on for a minute:** the camera screen stays awake until a minute after your last touch, then your phone's normal dimming takes over. It stays on while recording, in a time-lapse and while a shot is processed.
- Photo processing, HDR, RAW and video are unchanged, with or without a look.

### What to check
- Pan across a scene in daylight with Smooth viewfinder on, then off in Settings > Advanced: smoother with it on.
- In a dim room, compare the viewfinder brightness and noise with the switch on and off: they should look the same. Take one photo with each and compare.
- Open the look panel: five tabs, full names, swatches that differ from each other, and the picture still visible. Tap a few looks and check the viewfinder changes at once.
- Check the watermark in the three frame styles on a portrait, a landscape and a square photo: text larger, nothing cut off.
- Swipe through the mode names, including Time-lapse, at your normal and a large text size.
- Leave the camera untouched for 50 seconds (still on), then for over a minute (it dims). Start a video: the screen stays on.
- Open Settings: there is no Camera screen or Polished camera screen row.

### Known issues
- The Pro readout bar, the thinner brightness ruler and a Shadows tool from the design are still not built.
- There is no brightness control while recording video.
- Some phones may run the viewfinder differently at 60 frames a second. The Smooth viewfinder switch is the way out.
- The watermark frame band is taller than in 3.1.8 because the text is larger.

## [3.1.8] - 2026-12-08

Pitch-black screens, a quieter brightness control and a cleaner looks panel.

### Changed
- **Pitch black:** Settings, Photo settings, the Pro tab and the Pro tools are now true black with thin lines, and the boxed icons are gone. The chosen item shows a yellow icon and word with a thin underline.
- **Brightness is one small dot** at the top right. Touch it for a slim line, drag, and a reset arrow shows only when the value is not 0. The big sun chip and the "Live" histogram cue are gone.
- **Pro view:** a tool strip (Modes, Reset, Brightness, White balance, Focus, Shutter, ISO) and a one-line white balance panel with an Auto pill and a labelled track (2800 to 7500).
- **The seven mode words** fit whole on one line.
- **Looks panel:** a "Mine" row (The Big Screen, The Last Light, The Late Scene, your last three looks, starred looks, imported LUTs), then four tabs with five looks each. Strength is a small dot on the right edge. Looks you do not see in the tabs still work and still show if one is active.
- **Three new Slide looks:** The Red Dot, The Yellow Box and The Green Label.
- Photo processing is unchanged, with or without a look. HDR, RAW and video are untouched.

### What to check
- Take a photo with no look and compare it with 3.1.7: brightness and colour should look the same.
- Open the look panel: four tabs of five, Mine first, star a look, close and reopen the app, the star stays.
- Try the three new looks and check the photo is not darker than the viewfinder.
- Drag the Strength dot on the right edge: the value changes and the line closes by itself.
- Use the brightness dot, then the reset arrow. Tap the picture to focus: no sun chip appears.
- Open Settings, Photo settings and Pro: pitch black, no boxed icons. Open white balance in Pro and tap a Kelvin stop.
- Switch Settings > Advanced > Polished camera screen off: the old screens come back.

### Known issues
- There is no brightness control while recording video in the polished screen.
- In Pro, the only way out is the Modes tool, which goes back to Photo.
- The Pro readout bar and the thinner brightness ruler from the mock are not built yet, and there is no Shadows tool.
- The old Classic and ui3 look lists also show the three new looks.

## [3.1.7] - 2026-12-08

A calmer, clearer camera screen with motion on every tap.

### Changed
- **The lens row stays on screen** in every mode (Photo, Video, Pro, Night, Slow-mo). It is a slim pill with a solid yellow selected stop that slides to the stop you tap. The back camera shows its real stops up to 5x; the selfie camera shows up to three (ultra wide, 1x, cropped 2x). Tapping the picture to focus no longer reopens it.
- **The mode words** use a filled pill that slides to the mode you pick, and "Slow-mo" is written in full instead of being cut off. The Look and HDR line is larger and sits right above the shutter.
- **One Photo settings sheet** replaces the Controls drawer and the Shooting sheet, with General and Pro tabs. Every setting shows its name, its current value and big buttons with an icon and a word (Flash None, Auto, On; Timer; Ratio; Grid and more). Nothing was removed.
- **A new Settings page:** grouped cards with clear icons, larger text and switches that show a check mark when on. The two interface switches are now one "Camera screen" line (Rangefinder, Simple or Classic). Settings slides in over the camera.
- **Every tap has motion:** buttons press in, the lens and mode pills slide, panels rise and settle, rows reveal one after another. With Reduce motion on your phone, all of it jumps instead.
- **Brightness cue (new):** a small histogram at the top of the picture. Before a shot it says Live. After a shot it shows how far the finished photo landed from the viewfinder (for example -0.3 EV) for a few seconds.
- A new Settings > Advanced switch, Polished camera screen, turns the above on or off (on by default).

### What to check
- Tap each lens stop in Photo, Video, Pro and Night: the pill slides and the picture zooms. Flip to the selfie camera: at most three stops. Pinch to about 2.4x: the pill follows.
- Swipe or tap through the modes: the pill slides, and "Slow-mo" is fully readable.
- Open Photo settings from the grip bar at the top. Check Flash, Timer, Ratio, Grid, then the Pro tab (RAW, Ultra HDR, Level, Zebra). A tap outside, the close button or Back closes it.
- Open Settings with a panel open: the panel closes and Settings slides in. About and Stamp still open.
- Take a photo with a strong look on: the top cue says Live, then shows a figure for about four seconds, and the preview does not flicker. Try video and a burst, and watch the shutter for stutter.
- Turn Reduce motion on in the phone settings: lens, modes and panels change instantly.

### Known issues
- The Lens selection row in the Pro tab is greyed out (use the lens row under the picture).
- A 10x stop is hidden in the lens row; pinch to reach it.
- The cue shows no prediction before the shot, by design.
- Switching Camera screen to Simple or Classic is untested on the phone.

## [3.1.6] - 2026-12-07

A new About page.

### Changed
- **A new About page** (Rangefinder interface). A quiet list: your name and version at the top, then Updates (check, download and install, and a Check at launch switch), Get in touch (Telegram), Log catcher (share the log or the full log) and The app (How it's made, Vibe coding with Claude Code, Credits and licences). Rows are big and easy to hit. Only the screen changed: the camera, photos and video work exactly as before.
- The classic interface keeps its old About page.

### What to check
- Settings > About: the header, then Updates, Get in touch, Log catcher and The app, all easy to read and hit.
- Tap Check for updates and watch the line change; flip Check at launch, leave and reopen About: it is kept.
- Telegram, Share the log and Share the full log all open.
- Open How it's made, Vibe coding and Credits; back from Credits returns to About, not out of Settings.
- Largest font size: About rows wrap and stay readable.
- Settings > Advanced > Rangefinder interface off: the old About page still opens.

### Known issues
- The Credits page still has the old look.

## [3.1.5] - 2026-12-07

Pitch black, high contrast, and a quieter Settings.

### Changed
- **High-contrast pitch black everywhere.** Text is pure white, secondary text is much lighter (12:1 on black, up from 8:1), panels and glass are pure black, and card outlines are stronger. Settings cards no longer have a grey tint, only a clear outline. Only colours changed: the camera, photos and video work exactly as before.
- **A quieter Settings page** (Rangefinder interface). The top level now lists Camera, Stamp, Location and the interface switches, then Help and app, then Advanced (folded). A new **Camera** page holds Capture (merge frames, natural skin, close-up, keep my look, zoom enhance), Safety (dark-scene guard, sensor health) and Viewfinder (brightness control, look strip, live swatches, processing indicator, looks engine). Every setting is still there with the same value.
- The classic interface's Settings keep their layout; they get the brighter colours only.

### What to check
- Open Settings: three blocks, Advanced folded. Camera opens a page with three groups. Back from Dark-scene guard and Sensor health returns to Camera.
- Flip a few switches, close and reopen the app: they are kept, and Off still reads clearly (the word and the outlined switch).
- Daylight and night: text on the viewfinder, the look panel, the brightness control and the top and bottom bars all read clearly, and nothing is cut off.
- Largest font size: Settings rows wrap and stay readable.
- Take a photo, a night photo and a video: they look the same as before.
- Settings > Advanced > Rangefinder interface off: the classic Settings still open and are usable. Check the look-info popup and the video player popup have a visible edge.

### Known issues
- On the classic interface a few pop-ups (look info, video player) are pure black with no outline of their own, so over a dark scene their edge is soft.
- The collapsed or open state of Advanced is not remembered between visits.

## [3.1.4] - 2026-12-07

Six hand-picked stamp layouts and a slicker Stamp settings page.

### Changed
- **New stamp layouts, picked by you:** White frame, AMOLED bar, Data block, Film strip, Palette frame and Viewfinder HUD. They replace the 3.1.3 six and all draw the real app logo.
- **Everyone starts on the Viewfinder HUD.** A phone that had an older layout saved now shows the nearest new one (for example Film rebate becomes Film strip, Gallery mat becomes White frame). Pick another in Settings > Stamp.
- **A new Stamp page in the Rangefinder look.** Flat rows, a live preview, one thumbnail per layout and soft fades as the page opens. Shot details, date, place, signature and the logo toggle all update the preview straight away.

### What to check
- Settings > Stamp: turn the stamp on. The preview redraws after each tap and the six thumbnails show the layouts with the chosen one outlined.
- Take one photo in each layout. Nothing is cut off, text is readable, and the Logo switch changes the stamp.
- Take an Ultra HDR photo with each framed layout (White frame, AMOLED bar, Data block, Film strip, Palette frame) and open it in the stock gallery and ours: the bar or border stays flat and the picture keeps its look.
- Dark frame (White frame only), Date and time, How it was made, Rough place and a long signature: long text shrinks instead of running into the name.
- A Night photo (DEEP NIGHT tag), a selfie and a panorama with the stamp on: each saves once.
- If you had Gallery mat, Niko line or Film rebate saved, the page names the nearest new layout.
- Largest font size: rows stay readable, and TalkBack says whether each layout is selected.

### Known issues
- The Position and Style controls are gone from the Stamp page; no layout uses them now.
- At the largest font size the "Viewfinder HUD" label may be cut off.
- The Viewfinder HUD, Palette frame hairline and Film strip edge sit on the plain picture, so in some HDR galleries a very bright highlight under them may look slightly lifted.
- Layout drawing is checked by eye on the phone; the automated tests cover the layout list and mapping only.

## [3.1.3] - 2026-12-04

New stamp layouts and a slimmer brightness control.

### Changed
- **Six new stamp layouts replace the old ones:** Film rebate, Data back, Contact slug, Hairline caption, Niko line and Monogram seal. They use the real app logo. The stamp ink is picked from the picture under it so it stays readable.
- **Everyone starts on the Niko line.** Phones that had an older stamp layout saved, or none, now show the Niko line. Pick another in Settings > Stamp. The old Style, Position and Bar colour rows are gone from the stamp settings.
- **Slimmer brightness control.** A narrow slider with one reset button (the plus and minus buttons are gone). The value tag sits beside the knob, away from the focus ring, and has more room at large font sizes. Settings > Advanced "Simple brightness control" switches back to the old curved slider.

### What to check
- Turn the stamp on. An upgraded phone should show the Niko line. Cycle all six layouts.
- Film rebate: the picture is fully visible between the strips, and the gallery Ultra HDR highlights match the plain JPEG.
- Very dark and very bright scenes: the stamp ink is readable on both. Try a long signature.
- Tap to focus near the left edge and near the right edge: the slider opens beside the ring, the tag stays on screen, and the knob drags.
- Largest font size: the value tag is not cut off.
- Reset button returns to 0. TalkBack reads Brighter, Darker and Back to normal.
- Take a Night photo and a panorama with the stamp on: the shot is saved either way.
- Seal ring text follows the circle with sensible letter spacing. Check the arrow symbol in Film rebate and the orientation of the Contact slug crop tick.

### Known issues
- At the largest font size the layout names "Hairline caption" and "Monogram seal" in Stamp settings may be cut off.
- Pixel drawing of the new layouts is checked by eye only; the gain map under the Film rebate can shift by up to about 2 px of photo, inside the edge feather.

## [3.1.2] - 2026-12-02

A simpler brightness graph: light dots.

### Changed
- **Light dots replace the boxed histogram.** A row of 24 small dots sits along the bottom edge of the picture. A bigger dot means more of the picture is at that brightness. Too much shadow or highlight is named on the picture ("Shadows 8%", "Highlights 12%"). Tap the dots to change the graph: Luma, then RGB, then Off. The drawer Histogram option still does the same, and brings the dots back after Off.
- **The look name pill is gone from the picture.** Open the look from the Look word on the line under the picture, from the drawer, or by swiping up.
- **Pro shows the Luma dots** at the bottom edge too (hidden while the Pro rail is open).
- The lens row sits 40 dp higher so it never covers the dots.

### What to check
- Photo: 24 dots along the bottom edge. Point at a bright sky and see "Highlights n%"; cover the lens and see "Shadows n%".
- Tap the dots: Luma, RGB or Off shows for about a second and a half. The drawer Histogram option changes the same way and brings them back after Off.
- Pro: Luma dots by default; tap once for RGB, again for Off; the drawer option restores them.
- The lens row sits clear above the dots; tapping a stop never changes the graph; tap-to-focus works above the dots strip; shutter and flip are unaffected.
- The look name pill is gone and the look still opens from the three places above. At the largest text size the labels stay readable.

### Known issues
- The bottom 48 dp strip of the picture belongs to the dots: tap-to-focus does not work there, and a double-tap there cycles the graph twice instead of flipping the camera.
- After the dots go Off, the way back is the drawer Histogram option.
- At the largest text size the "Shadows" or "Highlights" word can crowd the centre mode word.

## [3.1.1] - 2026-12-02

Quick fixes to the new interface, from using it on the phone.

### Changed
- **Photo mode shows what Photo needs.** The line under the picture now shows your Look and HDR (one tap each: Look opens the looks panel, HDR switches On/Off). Shutter speed, ISO, aperture and EV are only in Pro now. In Night it shows the Look and the night length (3 s, 6 s, Deep). Pro and Video are unchanged. To change brightness in Photo, tap the picture and drag the brightness control as before.
- **Mode words sit together.** Night, Photo and Video are now a compact row around the centre instead of spread across the screen; the other modes scroll in as you swipe. Tap a word or swipe to change mode.
- **A slimmer lens row.** The 0.5 / 1x / 2 / 5 row is thinner and shrinks to a small "1x" chip after 3 seconds; tap the chip, pinch or change zoom to bring it back. The stops are still easy to hit. The brightness graph (histogram) moved to the top-left, so the lens row no longer covers it.
- Behind the scenes: CI is faster and cancels superseded runs, and there are new runbook and architecture docs (no change to the app).

### What to check
- Photo and Night: the line shows Look and HDR (or Night length), tapping them works, the lens row is slim, and the app opens without a crash.
- Wait 3 seconds: the lens row becomes a chip; tapping the chip, pinching or changing zoom brings it back; tapping a stop still zooms on both cameras.
- Mode words: Night, Photo and Video sit close together; swipe and tap change the mode; at the largest text size the words do not overlap.
- Turn on the histogram in the drawer: it sits top-left under the look name and the lens row does not cover it. In Pro it must not cover the white-balance readout.
- Pro and Video still show all their numbers and rails. TalkBack reads the Look and HDR controls.

### Known issues
- In Photo, zoom between the lens stops needs a pinch; the number rail is in Pro and Video only.
- With TalkBack, the lens row can fold into its chip while you explore; double-tap the chip to open it again.
- In Pro, the histogram may sit close to the top-left readouts.
- The look name shows twice in Photo (top-left pill and the line); say if you want one removed.

## [3.1.0] - 2026-12-02

The first stable 3.1: a new interface, a real gallery, calmer Pro tools, faster and truer photos.

### Added
- **The new interface ("Rangefinder"), on by default.** The picture, one line of live numbers (zoom, shutter, aperture, ISO, exposure) that are also the controls, the shutter, the thumbnail and the mode words. Tap a number for an instrument rail with a value bubble, detent clicks and - / + ends. Swipe the picture down for the control drawer (settings, ratio, RAW, flash, HDR, timer, grid, histogram, tone, shooting tools), swipe up for the looks panel. In Pro the rail stays open and the big card is gone. The lens row (0.5 / 1x / 2 / 5) shows in Photo, Deep Night, Pro and Video. Settings is a calmer spec sheet with Photo intelligence inside Advanced. One look everywhere: the design system, type and motion are shared by the camera, Settings, the gallery and the viewer. Turn it off in Settings > Advanced > Rangefinder interface to get the previous interface back. If it ever fails to start twice in a row it turns itself off and tells you once.
- **Gallery.** Open it from the grid icon in the photo viewer: every Niko's Cam photo in Pictures/Niko's Cam in a 3-column grid with date headers, a fast date scroll, select, share, and delete with a 6-second Undo. A photo that is still finishing shows its ring and cannot be edited, shared or deleted yet.
- **Photo access, asked only when you open the gallery** (never at startup). Without it Android only shows photos the app saved itself, which is why only one picture used to show. "Not now" is remembered; a calm screen offers the system picker. With "Selected photos only" on Android 14 or later a line explains and a button opens Settings.
- The photo viewer shows "n / m", swipes through every photo, swipes down to go back, and has an info card with exposure, ISO, aperture, size and date. Edit is a filled yellow pill.
- **Pro panels close on a tap.** In Pro, tapping the picture or empty space closes the open panel (it only closes, focus does not move); the shutter still takes the photo with a panel open.
- **Smart processing indicator**, live look swatches and a much shorter, clearer problem report with `final-view` (carried from the 3.1 betas).

### Changed
- **Faster photo finishing**, looks that keep the exposure you saw, calmer colour under a look, and a highlight guard so bright patches of light stay smooth (carried from betas 7 to 10).

### What to check
- First launch: the new screen opens, the picture shows, and the shutter, flip and thumbnail work. Force-close it and reopen: still the new interface.
- Tap the picture to focus, then drag the brightness sun up and down: the drawer and the looks panel must not open. Pinch to zoom, double-tap to flip, swipe sideways to change mode, swipe down for the drawer, swipe up for looks, tap outside a panel (it should only close).
- Take photos back to back, with the volume key, with a 3-second timer, in Deep Night, and in Pro with manual shutter and ISO: each saves and the thumbnail updates.
- Record a video; try time-lapse and panorama.
- Use the drawer for flash (Off, Auto, On, Torch), timer, grid, RAW, ratio, HDR, tone, histogram and shooting tools.
- Open Settings, scroll every row, flip Advanced > Rangefinder interface off and on, open About and Stamp.
- Open the gallery (permission question the first time), select, delete and Undo; a photo still finishing shows its ring.
- Large text and TalkBack: labels are read, the controls are at least 48dp, and the rail and drawer scroll on short screens.
- Photos, brightness and HDR look like beta.10.

### Known issues
- This is the first time the new interface is used on a phone; the screens are checked by tests, not by hand yet. If anything is wrong, send the problem report.
- If the new interface crashes after it has been showing for a couple of seconds, it does not turn itself off; clear the app data or tell me.
- With "Selected photos only", the gallery shows just the photos you allowed.
- The Settings detail pages (Stamp, Dark-scene guard, Sensor health, About, This phone) keep their older layout inside the new sheet, with larger text.
- Photos cannot show badges (Burst HDR, Deep Night...) in the gallery yet, and there is no Before/After.
- Very dark looks (The Late Scene) on dim scenes are lifted by at most 0.75 stop on purpose.
- The Pro tool panel now closes on a tap outside it, with no Settings switch.

## [3.1.0-beta.10] - 2026-12-02

Faster photo finishing, looks that no longer darken your photos, and calmer colour.

### Changed
- **Photo finishing is faster.** Frames are decoded in parallel and the heavy pixel steps now use all the cores. The picture is the same, it just arrives sooner. It falls back to one thread when the phone is hot or short on memory.
- **Looks keep the exposure you saw.** After a look is applied, the photo's brightness is held close to what it was before the look (a small budget for moody looks), and shadows can no longer be crushed to pure black as badly. Highlights, colour and the HDR boost are not touched.
- **Colour no longer stacks.** The viewfinder colour match used to add saturation on top of the look. Under a look it now only calms colour, never adds, so selfies and greens look less over-vivid.
- The problem report now shows `final-view`, how much brighter or darker the saved photo is than the viewfinder after the look, and the look guard's numbers.

### Added
- **Highlight safe finish** (Settings > Advanced, off by default). When on, the final brightness match never darkens bright areas and local contrast fades out in highlights, so a bright patch of light stays brighter in the middle than at its edge.
- The problem report records, per shot, what each processing step did (brightness, clipped share, whether a bright patch's centre is darker than its edge) and a log-only guess of the scene type (lamp, backlit, low light...). They change nothing in your photo.

### What to check
- Take a normal photo and a night photo; the shot-to-saved time and the stage times in the report should be clearly shorter than in beta.9.
- Take 6 to 8 shots back to back: the phone should not get hot or stutter and every shot should save.
- Use The Big Screen, The Last Light and The Late Scene on a normal scene and compare the saved photo with the viewfinder (see `final-view` in the report): it should be close, not much darker.
- Take a selfie with and without a look: colour should be calmer, skin not orange, nothing dull or grey.
- Shoot a lamp lighting a wall with Highlight guard on, then with Highlight safe finish off and on: the bright pool should be smooth.
- Shoot in a dark room: shadows clean, not lifted into grey or noisy.
- Take one Deep Night shot and check it saves; open an Ultra HDR photo in your gallery and check the highlights are not glaring.

### Known issues
- Very dark looks (The Late Scene) on dim scenes are lifted by at most 0.75 stop, so some stay moody on purpose.
- A very dark result that was already dark before the look (for example a lamp against a black background) is not lifted; this needs a decision.
- Under a look, colour is no longer boosted to match the viewfinder; selfies may look a little calmer.
- On a phone that is already hot, finishing may stay slower because it falls back to one thread.
- Highlight safe finish is off by default; whether it should be on is for you to judge.
- Photo finishing times and the new looks' numbers are from tests; not yet judged on a phone.
- Gallery grid, wider access to your Niko's Cam photos and the calmer interface are designed but not built yet.

## [3.1.0-beta.9] - 2026-12-02

Bright patches of light (a lamp on a wall, a window, a lit ceiling) now stay smooth and detailed instead of turning into a flat grey disc.

### Added
- **Highlight guard** (Settings > Advanced > Highlight guard, on by default). When a bracketed photo is blended, the normal exposure now stays in charge wherever it is usable. The darker frame takes over only where the normal one is close to clipping, and the brighter frame stops adding glare to bright patches. The blend uses smooth transitions, so the blocky edge around bright patches should be gone. Turn it off to get the previous look and compare.
- The problem report records whether the guard was on and how much the dark frame led.

### What to check
- Lamp on a wall (the shot that showed a flat grey disc): the bright pool should be smooth with plaster texture, no flat darker disc and no blocky edge. Compare with the stock camera.
- Bright sky with clouds: cloud detail is still there, the sky is not glaring or blown out compared with the viewfinder.
- Dim indoor room: as bright as the viewfinder, shadows lifted and clean, no new grain.
- A face, indoors and in daylight: skin tone and colour match the viewfinder, no blotches.
- Dark edges next to bright areas: no halos or fringes, and no flicker between two shots of the same scene.
- Time from shutter to saved feels about the same as beta.8. Settings > Advanced > Highlight guard off brings back the old look.

### Known issues
- Highlight guard is on by default and changes how every bracketed photo is blended; turn it off in Settings > Advanced to compare.
- Strongly coloured highlights (neon, a red sunset) where one colour clips while the picture is not yet near white may look slightly more clipped than before. This matches the stock camera.
- The guard has not been judged on a phone yet; the lamp-wall result is from tests and the new log.
- The problem report can say "guard on" for a shot where no blending ran.
- Photo processing still takes about 6 to 8 seconds per bracketed shot.

## [3.1.0-beta.8] - 2026-12-01

A processing indicator you can actually see, Deep Night covered, and a much easier problem report.

### Added
- **Problem report that survives a paste.** "Report a problem" and "Share the log" now give a short summary first: one settings line, then the last 6 shots with each frame's exposure and ISO, brightness and clipped highlights in the viewfinder versus the result, the tone and merge path, and timings. The long raw log is still there under "Share the full log".
- Deep Night shots now show the processing indicator and the pill ("Stacking night frames" and so on).

### Changed
- **Processing indicator timing.** The ring and the developing thumbnail now follow how long photos really take (under a second) instead of a slow fixed timer, so you see the blades fill. When a photo is ready they fill to full, flash green, and the thumbnail gives one small pulse. The indicator stays visible for at least 0.7 s, and never delays the shutter or your next shot. If you open a photo just after it finishes, the pill shows "Ready" once.

### What to check
- Take a normal photo, then a Deep Night photo, with Smart processing indicator on: the thumbnail develops, the blades fill, and "Ready" shows once, not twice.
- Take a Deep Night shot, then another right after: the busy notification goes away when both are done.
- Turn Smart processing indicator off and take a Deep Night shot: no pill and nothing changes from before.
- Settings > Report a problem (or Share the log): the share sheet offers a file and text, and the text opens with one settings line and a short block per recent shot. "Share the full log" still gives the long file.
- Photos look the same as beta.7 in brightness and the shutter feels no slower. In the report, compare "view hi" with "result hi" and the ms timings.
- Optional, to help us: shoot a bright lamp on a wall with HDR on and off, wait a few seconds, then share the log.

### Known issues
- Some report fields (clipped share, timings, skipped samples) fill in a moment after the photo is saved, so share the log a few seconds after the shot.
- A Deep Night shot that fails to save may flash "Ready" for a moment.
- Older app versions cannot read the new log lines.
- The indicator's fill speed is learned per session and starts from defaults after each restart.
- Burst HDR can turn a bright lamp pool on a wall into a flat grey disc with a mosaic edge. Still being investigated; the new report records what we need to fix it.
- Not yet judged on a phone: animation timing.

## [3.1.0-beta.7] - 2026-12-01

A calmer, livelier look panel, swatches that follow the camera, and a processing indicator that says what your shot is going through.

### Added
- **Live look swatches.** While the look panel is open the swatches follow the camera (a few times a second) so you see each look on what you are pointing at. They stop when the panel closes, when you press the shutter or record, when the phone is hot, and when animations are off (one still frame). Turn off in Settings > Advanced > Live look swatches.
- **Smart processing indicator** (new interface). While a photo is finishing, its thumbnail develops from soft grey into colour with a shine, and an eight-blade ring fills round it; when it lands the blades flash green and the thumbnail gives one small pulse. Open the photo while it is still finishing and a slim pill under the top bar, with the Niko's Cam mark, says what is happening (Finishing your photo, Stacking night frames, Merging exposures, Developing RAW, Applying a look, Sharpening your zoom), then "Ready". Turn off in Settings > Advanced > Smart processing indicator to get the thin yellow ring and no pill.
- The copyright line (Copyright 2026 Nikezverapps) in the LICENSE file and on the Credits page.

### Changed
- **Look panel header:** the look name is now larger and easier to read (sentence case, scrolls on one line), with a two-line vibe text under it, and the name and vibe cross-fade when you change look.
- **Look panel motion:** the panel slides and fades in and out, arrows fade, the selected swatch grows smoothly and its tick scales in, and Adjust and the swatches cross-fade. With animations off everything snaps. The shutter is never delayed.

### What to check
- Open the Look chip: the swatches follow the camera gently with no stutter in the viewfinder. Close it and they stop.
- Press the shutter with the panel open: the shot is taken at once and the panel closes.
- Start a video with the panel open, and once with a warm phone: the swatches freeze, the viewfinder stays smooth.
- Take a night shot and a bright-scene shot: the thumbnail develops with the eight-blade ring, then flashes green once. Open the photo while it is still finishing: the pill says what is happening, then "Ready".
- Take two quick shots in a row: nothing sticks and the ring ends up idle.
- Turn on "Remove animations" in system settings: the panel and pill snap, and the swatches stay still.
- Turn off Live look swatches, then Smart processing indicator: you get one still frame and the thin yellow ring with no pill. Switch to the classic interface and confirm it looks as before.
- At the largest text size the look name and the pill text do not clip.

### Known issues
- The processing words and the ring are time-based estimates, not real progress, so a stage word can appear a little early or late.
- With several quick shots only the newest one shows its status; the older photo's pill ends when the queue is empty.
- A photo that failed to process still shows "Ready", because the camera's own picture is kept.
- RAW + JPEG merges show only generic words.
- The tray and mode bar briefly overlap the look panel while it closes (about 0.2 s).
- Not yet judged on a phone: animation timing and the pill's position against the editor hint.

## [3.1.0-beta.6] - 2026-12-01

Credits and licences: everything borrowed is listed in the app, with its licence.

### Added
- **Credits and licences** page (Settings > About > Credits and licences). It lists what is ours, the libraries the app uses, both fonts, the GeoNames place data and the ML Kit models, each with its licence, and shows the full licence texts inside the app.
- `THIRD_PARTY_NOTICES.md` in this repository: the same attribution list in plain text. It is an attribution list, not legal advice.

### What to check
- Settings > About > Credits and licences opens, Back returns to About, and Back again closes settings. Try it in the classic and the new interface.
- Tap each licence title: the text shows and scrolls inside its box without fighting the page scroll.
- At the largest text size nothing is cut off and every row is still tappable.
- Read the "Made by us" lines: the icon and logo line and "developer photo source not confirmed yet" should match what you meant.

### Known issues
- The developer photo's source is marked "not confirmed" until the owner confirms it.
- Screen readers read the expand arrow on licence rows aloud and the row doesn't announce expanded or collapsed yet.
- Verified by tests only, not yet on a phone.

## [3.1.0-beta.5] - 2026-12-01

A cleaner look panel and a thinner brightness control, both with On/Off switches in Settings > Advanced.

### Added
- **Look panel** (new interface, tall phones). The picture stays clean: nothing sits on it until you tap the Look chip. The chip opens a curved panel under the picture with the look's name and a one-line vibe, Colour / Slide / Cinema / B&W tabs and round swatches. Arrows appear on the picture's edges only while the panel is open. Swipe the Look chip left or right to change look; a small name toast shows. Taking a photo closes the panel, and the shutter row moves down while it is open.
- **Adjust** inside the panel: Strength with big - and + buttons, Contrast, and the other look sliders by scrolling, plus a Back to original button.

### Changed
- **Brightness control is thinner.** A hairline track with tick marks and a yellow centre tick, a ring knob with a value tag, ring + and - buttons, and a round undo button (Back to normal) that dims when brightness is already normal.
- The beta.4 look strip and its always-on arrows are gone.

### What to check
- Tap the Look chip: the panel rises and the shutter row moves down. Take a photo: one photo, the panel closes, and the photo has the look you saw.
- With the panel open, try Back, a tap on the picture, Close and a mode swipe: each closes it and the shutter row returns.
- Swipe the Look chip left and right: it steps through looks and shows a toast without scrolling the chip row. A plain tap still opens the panel.
- Tap the arrows on the picture. Tap to focus and pinch to zoom still work elsewhere on the picture.
- Adjust: change Strength and Contrast, press Back to original, and confirm brightness is unchanged.
- Tap the picture for brightness: the + / - rings, the knob and the undo ring all agree, and undo is dimmed at 0. Try 1:1 and 16:9 so nothing is cut off.
- Start a video, or open Quick settings, with the panel open: it closes.
- Short screen or the largest text size: the old look dock appears instead.

### Known issues
- Swatches are one snapshot of the scene, not live.
- Imported LUT looks can't be picked while Look strip is on. Turn it off in Settings > Advanced to use them.
- Opening settings with the panel open can leave it open behind settings; Back closes the panel first.
- A look exposure set in the classic Tone dock isn't reset by Back to original.
- On a 1:1 or very short picture the brightness column can run close to the lens row.
- Beta; verified by tests only, not yet on a phone.

## [3.1.0-beta.4] - 2026-12-01

A simpler brightness control and a friendlier look picker, both with On/Off switches in Settings > Advanced.

### Added
- **Simple brightness control.** Tap the picture and a panel appears beside the focus ring with big Brighter and Darker buttons, a sun you can drag, words like "Brighter +1", and a Back to normal button. It stays until you press the shutter, change mode or leave it for 10 seconds.
- **Look strip** (new interface, tall phones). Look swatches sit on the picture; big arrows and a swipe on the strip change the look and show its name for a moment. "All looks" opens a panel with the look's name, a one-line vibe, Strength - and +, a Back to original button, and tabs for Colour, Slide, Cinema and B&W.

### What to check
- Tap the picture: the brightness panel opens beside the focus ring. Try it low on the screen and near the look strip.
- Take a photo with the panel open: it closes and the shot matches the preview.
- Swipe the strip and tap the arrows: the name shows for about 2 seconds, and it wraps from the last look to the first.
- "All looks" opens above the shutter, the shutter still works, and a tap on the picture closes it.
- Strength - and +, and Back to original, change the preview as expected.
- Start a video: the strip and arrows disappear and the look stays.
- Switch both options off in Settings > Advanced: the old slider and look tray come back.
- Set the text size to the largest: nothing is cut off.

### Known issues
- Imported LUT looks can't be picked while Look strip is on. Turn it off in Settings > Advanced to use them.
- Look swatches use one snapshot of the scene, not a live view.
- The plain look is shown as Original, and the old Studio Original is now Studio Original.
- Near the left or right edge of the screen the brightness panel can sit under the look arrows.
- Beta; verified by tests only, not yet on a phone.

## [3.1.0-beta.3] - 2026-12-01

Quick fixes for two problems found on 3.1.0-beta.2.

### Fixed
- The gallery thumbnail now shows your latest photo as soon as the app opens, not only after you take a new one.
- The viewfinder no longer goes dark (looking like a negative) when you come back from viewing a photo with a filter on.

### What to check
- Open the app: the thumbnail shows your latest photo.
- Pick a look with a vignette (Cyberpunk, Deep Shadow, The Old Reel), shoot, open the photo, then come back: the viewfinder looks normal with the filter still on.
- Repeat with the Looks engine (beta) on and off.

### Known issues
- Verified by tests only, not yet on a phone.

## [3.1.0-beta.2] - 2026-12-01

Our own look names, a look guide you can long-press, a new Dream Veil look and smaller look names that scroll when they are long.

### Added
- **Own look names.** 16 looks now carry our own names: The Old Reel, The Warm Memory, The Bold Palette, The Electric Bloom, The Honey Hour, The Night Shift, The Quiet Pastel, The Big Screen, The Late Scene, The Rainy Window, The Summer Epic, The Last Light, The Snapshot Days, Matte, Golden Hour and Bright. Saved looks still load under the new names.
- **Look guide.** Long-press a look tile to see its name, a one-line vibe and what it is best for.
- **Dream Veil.** A new look with a soft glowing diffusion around highlights. It shows only while the Looks engine (beta) switch is on. Photos and the live viewfinder glow; video gets only the soft tone.

### Changed
- Look names are smaller. A name too long for its space scrolls sideways in the picker, the top pill and the yellow look button. With animations off it stays still and ends in "...".

### What to check
- Long-press a few look tiles: name, vibe line and "Best for" appear.
- Long names scroll, short names stay still; with animations off they stay still with "...".
- Saved looks (the ones renamed above) still load under their new names.
- Engine on: Dream Veil on a portrait and a night scene with lamps. Soft glow around highlights, black stays black, viewfinder matches the saved photo.
- Engine off: Dream Veil is hidden and everything is as before.

### Known issues
- Dream Veil in video is tone only (no glow).
- The viewfinder glow approximates the photo glow.
- Look names are 10.5 sp, smaller than the app's usual 12 sp minimum, as requested.
- Beta; verified by tests only, not yet on a phone.

## [3.1.0-beta.1] - 2026-11-30

First build of the 3.1 line: a new look engine you can try, switched off by default. With the switch off nothing is different from beta.8.

### Added
- **Looks engine (beta)** in Settings > Advanced. Off keeps the classic looks. On uses the new look maths:
  - Contrast, highlights and shadows curves that keep black black and white white, with no clipping and no milky blacks.
  - Warmth and tint work on real colour temperature, so white stays white.
  - Imported colour lookup (LUT) looks are handled in the right colour space and rounded properly.
  - Twelve retuned core looks: Original, Portrait, Crisp, Vivid, Mono, Faded, Sunset, Soft, Cyberpunk, Deep Shadow, the warm film-style look and Teal & Orange (names unchanged for now; new names come next).
  - Newly picked looks start at strength 0.8.
  - The live viewfinder runs the same recipe as the saved photo (Android 13 and newer; older phones and imported LUT looks keep the older preview).

### Fixed
- Switching the engine back to classic returns a look that was at 0.8 to full strength.

### What to check
- Turn the engine on and pick Original, Crisp and Deep Shadow on a scene with bright cloud and a deep shadow: cloud texture stays, black stays black.
- Compare the viewfinder with the saved photo; they should match. Try Cyberpunk at night.
- Move Warmth, Tint, Contrast and Highlights: no colour cast on white, no clipped sky.
- Try an imported LUT look and a video with a filter, with the engine on and off.
- Turn the engine off and confirm photos look the same as before.

### Known issues
- The other 33 looks keep their old recipes; with the engine on they run through the new maths, so heavy looks like Noir look softer.
- Look names are unchanged for now.
- Beta; verified by tests only, not yet on a phone.

## [3.0.0-beta.8] - 2026-11-29

Layout and filter changes. The new interface gets a layout built for tall phones; the classic screen is unchanged apart from the reset-on-open setting.

### Changed
- Lens row on the bottom edge of the picture (new interface): tap a stop (0.5, 1x, 2x, 5x, 10x, whatever your phone has), long-press for the zoom dial, pinch still works. The lit stop shows the live zoom.
- The yellow dot now sits right under the selected mode label.
- New layout for tall phones: the gear stays above the picture, then the chips (about 73% down), the shutter (about 82%) with the thumbnail and flip button beside it, and the modes (about 90%). Phones shorter than about 1.9:1 keep the old arrangement.
- The viewfinder shows which filter is on: a small pill at the top of the picture (the look name, plus "· Tone" when a tone slider is moved) and the look button turns yellow.
- Filters now reset every time the app is opened. The setting is renamed "Keep my look between launches" and is switched off once for everyone; you can switch it back on.

### Fixed
- Ultra HDR photos taken with the flash get only a slight extra pop (about 7%) instead of glaring highlights.
- The stamp says Ultra HDR only when the saved file really has the HDR layer.
- The capture record now says whether the flash fired.

### What to check
- Tap each lens stop, long-press the row, pinch.
- The dot sits tight under the mode label; scrub the mode bar.
- One-handed reach to the shutter on the tall phone; chips above the shutter, modes below, gear above the picture.
- Close and reopen the app: a filter you set is gone. Pick a look: the pill and the yellow look button show its name. Move a tone slider: the pill adds "Tone".
- A flash shot of a glossy poster in the dark keeps its detail; a daylight Ultra HDR shot looks as in beta.6.

### Known issues
- The picture starts at the status bar plus 40 dp; the exact height depends on your phone, tell me if it is not about 90 dp. The gap between picture and chips is 17 to 22 dp, and the modes land at about 90%.
- On a 360 x 800 phone the shutter is about 84% and the modes about 94%.
- In the rare case the encoder finds no bright highlights and saves a plain JPEG, the stamp can still say Ultra HDR.
- Beta; verified by tests only, not yet on a phone.

## [3.0.0-beta.7] - 2026-11-28

Polish for the new interface (turn it on with the "New interface" switch at the top of Settings). The classic screen is unchanged. No photo, HDR or flash changes in this build.

### Changed
- One zoom pill on the bottom edge of the picture (tap = next zoom stop, long press = the zoom dial). It replaces the old zoom chip row, and the video status strip and the format line that were drawn twice are gone.
- A thin yellow ring around the gallery thumbnail while photos are still processing (it holds still if your phone has animations off).
- Double-tap the picture to flip between the front and back camera. It does nothing while recording or while a shot is being taken.
- Plain one-line messages with one action: "The camera isn't available" (Try again) and "Storage is full" (Open storage settings).

### What to check
- Tap the zoom pill through the stops, and long-press it.
- Take a photo: the ring shows on the thumbnail and goes away when the photo is ready.
- Double-tap to flip the camera; try it while recording (it should not flip).
- Tap to focus still works.

### Known issues
- A single tap now waits about 0.3 s (the double-tap window) before it focuses in the new interface. Tell me if that feels slow.
- The storage message appears when a save fails for lack of space, not as an early low-space warning.
- Beta; verified by tests only, not yet on a phone.

## [3.0.0-beta.6] - 2026-11-27

### Fixed
- Ultra HDR photos were far too bright in Google Photos (other galleries looked normal). The camera's full HDR boost was being reused on the finished photo. The boost is now capped at 1.5 stops and scaled by a new HDR strength setting.
- Framed photos no longer glow around the edge of the picture in HDR viewers: the HDR layer now fades out over the picture's outer edge.

### Added
- HDR strength row in the quick sheet's Pro tab: Soft, Natural (default, about one stop) and Full (the cap). Your choice is remembered.
- Ultra HDR on/off chip on the camera screen (sun icon, next to the Burst HDR chip). It shows on phones 400 dp wide or more, and not in video or Night; the quick sheet's Pro tab always has the switch.

### What to check
- A bright-wall selfie and a window shot in Google Photos next to the stock camera: highlights bright but not glaring, skin and mid-tones like the normal JPEG.
- Try Soft, Natural and Full on the same scene.
- A photo with a frame or border: no glow around the picture.
- RAW+JPEG: the JPEG looks like the others. Some galleries hide the DNG file, which is normal.

### Known issues
- Beta; the brightness is verified by tests only, not yet on a phone. If it is still too bright in Google Photos, send the photo and a Diagnostics report.

## [3.0.0-beta.5] - 2026-11-27

### Fixed
- Burst HDR no longer comes out dark with a blown-out sky. It used to shoot four frames about 1.1 stops under and brighten them with a curve. It now shoots a dark frame (keeps the clouds), two normal frames and a bright frame (lifts the shadows), fuses them, and holds the result to the viewfinder's brightness.
- The dark frame goes deeper with the Burst HDR strength (1.2 to 2 stops under), so cloud detail survives in bright skies.

### What to check
- A cloudy sky from a window or rooftop: clouds keep their shape and the buildings are not black. Compare with your usual camera from the same spot.
- A dim room: the Burst HDR shot is about as bright as the viewfinder. The saved photo's record should show a parity value near 0.

### Known issues
- Beta; verified by tests only, not yet on a phone. Settings > Advanced > Comparison tests > the exposure-match switch turns the old four-dark-frames merge back on.

## [3.0.0-beta.4] - 2026-11-26

### Fixed
- Zebra stripes and the histogram now use the same brightness weights as the photo pipeline, so what they show matches the saved photo.
- Focus peaking no longer lights up on sensor noise at high ISO.
- Noise reduction and sharpening ramp smoothly with the real ISO (boost included) instead of jumping at ISO 800.
- Panorama stamps now carry the date and, when location is on, the place.
- The Settings stamp preview shows the DEEP NIGHT box as an example.

### What to check
- Zebra on a bright green object matches how bright it is in the saved photo.
- Peaking stays calm in a dark room.
- A panorama stamp shows the date.

### Known issues
- Beta; these changes are verified by tests only, not yet on a phone.

## [3.0.0-beta.3] - 2026-11-25

### Fixed
- Daylight photos are no longer handed to the Deep Night engine. Photo mode now hands off only in genuinely dark light (very high ISO and a long exposure).
- The DEEP NIGHT box in the stamp appears only on photos shot in the Night section.
- Multi-frame photos keep the viewfinder's brightness (the result is held to within about a third of a stop of the preview), and the exposure-drift log now reads the right frame.
- The stamp logo is the real app icon again, not a redrawn copy.

### Added
- Video ratio: video has the same ratio choices as photo (in the quick sheet, General tab). When the camera has no native size for a ratio, the clip is recorded at the normal size and cropped afterwards; the full-frame original is kept if the crop fails.
- Mode-bar scrub: the highlight follows your finger across the modes, with a light tick per mode, and settles on release. It works on the classic and the new bar, and on swiping the picture.

### Known issues
- Beta. The video crop's rotation and the scrub feel are unverified on a phone: please try a portrait 1:1 clip, a landscape 4:3 clip, and scrubbing both bars.

## [3.0.0-beta.2] - 2026-11-25

Second beta of the 3.0 line: more consistent photos, a new Settings page, a safety net for shots, and the first stage of the new interface (opt-in).

### Fixed
- Front-camera photos taken without flash no longer come out grainy and washed while flash photos look clean. The still frame was allowed a 60 fps range, so the camera picked a very short exposure with huge gain (about ISO 7500 effective); it now follows the preview's own range.
- Deep Night photos from the camera's night engine now carry their details (lens, aperture, shutter, ISO, date, place) in the stamp.
- The own-merge Night mode limits the number of frames and the shutter time when your hand is shaking, instead of merging twelve blurry frames.

### Added
- DEEP NIGHT box in the stamp: a small bordered label in every layout, shown together with the other items.
- Rough place name in the stamp ("Shah Alam, Selangor"), worked out on the phone from a bundled city list. Nothing is looked up online and no permission is added. A switch shows coordinates instead. City data: GeoNames, CC BY 4.0.
- Never-lose-a-shot safety net: every shot is journalled when its first copy is saved. If the app is closed while a photo is still being finished, the next launch keeps that copy and tells you.
- New Settings page: one solid sheet with sections (Photo, Stamp, Privacy, Help and app, Advanced), a "Photo intelligence" card that shows what runs automatically, and an Advanced fold for rare options and the comparison tests.
- First-run welcome for fresh installs (existing installs skip it).
- New interface, first stage (opt-in): a cleaner top band, a tool tray, a mode carousel (swipe the bar or the picture) and a Look and tone dock. Turn it on with the "New interface" switch at the top of Settings. After two launches that fail to draw, the app falls back to the classic screen by itself.
- Each photo's record now logs how far the saved exposure drifted from the viewfinder.

### Changed
- Scene detection is always on and has no setting.

### Known issues
- This is a beta. Several changes could only be tested on the build server, not on a phone. Please report anything odd with Diagnostics > Report a problem.
- The new interface is only its first stage: the viewer, editor, player and landscape layout still use the classic design.
- Place names rely on a bundled list. If you see coordinates instead of a name, tell me.

## [3.0.0-beta.1] - 2026-11-25

First build of the 3.0 line. The camera, quick sheet and stamp upgrades are in; the full interface redesign and the new Settings page come in the next betas.

### Changed
- The quick sheet is now a solid panel. While it is open the shooting controls step aside and the viewfinder shrinks into the strip above it, so ratio and grid changes stay visible. Choices are equal-sized 48 dp circles, long labels become pills, and large text stacks the rows.
- "JPEG 4:3" now shows once, in the format pill. The lens name shows only while you drag the zoom dial.
- Smooth, purposeful motion: the sheet rises from the format pill, a yellow ring slides between choices, the pill pulses when its value changes, flash icons cross-fade, and error banners slide in. All of it is skipped when your phone's animation setting is off and during 60 fps video.
- Scene detection is always on and its setting is removed.
- Dim front-camera selfies: a dark face gets a little extra exposure, and at high ISO on a steady phone three or four frames are merged. A switch in Settings > Phone > Testing turns this off.

### Added
- Flash for the front camera in Deep Night: an Off/On screen-light chip that lights the screen before the capture.
- New stamp styles: AMOLED black bar, colour-adaptive bar, gallery mat border, frosted corner pill and a centered signature layout. Optional 35mm-equivalent focal length, pipeline tag, date and time, rounded-coordinate place tag (no lookup) and your own signature line. Framed Ultra HDR photos now keep their HDR look, and the badge is sharp at any resolution.
- Deep Night photos now save a capture record too, and Diagnostics counts record failures.

### Fixed
- Mirrored selfies kept as the camera's own file now open upright in the in-app viewer and editor.
- Timer selfies keep their face-weighted exposure.
- The preview is no longer rebuilt in the middle of a capture.
- Tap-to-meter uses the same zoomed-view frame as face metering.
- The update check uses the current Android package-info calls.

### Known issues
- This is a beta: the redesign and the new Settings page are still to come, and several changes could only be tested on the build server, not on a phone. Please report anything odd with Diagnostics > Report a problem.

## [2.19.3] - 2026-11-24

### Changed
- Front-camera selfies in dim light now take one frame metered on your face and keep exactly what the camera collected. The old path cut the exposure by 1.1 stops and then lifted the shadows, which produced noisy, crushed, painterly selfies. The effect on picture quality is not yet confirmed on the phone, so please compare a dim selfie against your usual camera and send a report.
- A new quick sheet opens from the format pill, with General and Pro tabs. Timer, ratio, format and grid are in General. Ultra HDR, quality, Burst HDR strength and the viewfinder aids are in Pro.
- Settings now has three tabs: Smart, Stamp and Phone. Controls that were shown twice (flash, ratio, RAW/JPEG, aids) now have one home each.
- The timer has a home on the camera screen: the format pill shows it, and the sheet sets it.
- The header reads Settings, the chip reads Burst HDR, and the info icon is labelled About.

### Added
- Every photo now saves a small record of how it was taken (exposure, frames, noise and edge modes, timings), shown in Diagnostics. It holds no personal data and keeps the newest 200 shots.
- Settings > Phone > Testing has two switches: the front low-light route and mirroring by the file's orientation tag. Turn the first off to get the previous front-camera behaviour back.

### Fixed
- Choosing Off in the flash settings no longer lights the torch for a moment on the way.

### Known issues
- Burst HDR can still render dim scenes darker than the viewfinder on the back camera. Turn it off for now.
- Tap-to-meter may land slightly off-centre when zoomed in. It is being checked.
- Mirrored selfies kept as the camera's own file rely on an orientation tag. If a gallery shows one flipped, turn off the mirror-by-tag switch in Testing.

## [2.18.1] - 2026-11-23

### Changed
- New names throughout the app. The night engine is now **Deep Night** (the Night chip reads "Deep"), the burst-merge HDR is now **Burst HDR**, and the looks category is now **Studio**, with Soft Natural, Deep Shadow, Cream and Studio Classic replacing the old names.
- Saved-photo notes now say "Night merge" and "Burst HDR". Photos taken earlier keep the text they were saved with.
- Your saved looks and settings carry over unchanged.

### Known issue
- In dim light, Burst HDR can render shadows darker than the viewfinder shows. Turn Burst HDR off for now. A proper fix is being designed.

## [2.18.0] - 2026-11-23

### Changed
- Sharper, cleaner photos: sharpening now works on brightness only and runs before film grain, so it no longer amplifies grain or colour noise or fringes coloured edges.
- Night, Burst HDR and Realistic keep their colours: street lamps, skin and sky no longer shift hue when the shadows are lifted.
- Exposure fusion blends in linear light, with fewer halos around bright edges.
- Saturation, vibrance and the shadow/highlight weighting now use a P3 brightness weighting, so looks shift slightly compared with 2.17.
- The viewfinder match no longer clips colour channels separately when it brightens.
- Photos are tagged with the colour space they really have.

### Fixed
- Long manual exposures (up to 30 s) no longer time out.
- Ultra HDR gain maps are dropped when a lens warp or close-up crop changed the picture's geometry, instead of lighting the wrong areas.

### Security
- Safer updates: the update check rejects malformed or oversized update information, and an update is refused with a clear message if the downloaded file is for another app or signed with a different key.

## [2.17.20] - 2026-11-23

### Fixed
- Fixed crashes and lost shots in RAW merge, camera start/stop and background processing.
- Photos now save correctly on Android 8-9.
- The camera recovers when another app takes it.

### Changed
- Exposure is now a true stop.
- Clearer permission and busy-shutter feedback.

## [2.17.19] - 2026-11-22

### Added
- New Settings layout: switch rows, grouped sections and details on tap.

### Changed
- True Colour works in Display P3 and keeps the Ultra HDR file when nothing needs fixing.

### Fixed
- Scene detection start-up.

## [2.17.18] - 2026-11-22

### Added
- Adaptive Deep Night.
- ML Kit scene detection.
- Arc sliders.

### Changed
- Pro mode redesigned.

## [2.17.17] - 2026-11-22

### Changed
- First build signed with the new release key.

## [2.17.16] - 2026-11-22

### Added
- Night chip.
- Look picker.
- Ratio picker.

### Changed
- Video now records at 16:9.

## [2.17.15]

### Added
- Close-up mode.
- Tone sliders.
- Thumb-zone toggles.
- More hints.

### Fixed
- Black viewfinder.
