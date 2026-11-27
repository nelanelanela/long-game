# Audit: app vs `docs/SPEC.md` and `design/`

Source of truth: the spec. ✅ done · 🟡 partly done · ❌ missing.
Updated after update prompt 26 (a simple daily stretch, no 40 h cap, a forecast at the chosen pace, today's sessions). Earlier: update prompt 20 (the app icon that grows). Earlier: update prompt 16 (scrub the forecast). Earlier: update prompt 14 (Liquid Glass). Earlier: update prompt 13 (your year card). Earlier: update prompt 12 (a note and a photo). Earlier: update prompt 11 (Today's stretch, no glints on the water). Earlier: update prompt 09 (your pace for the year, Home tabs, widgets, Apple Watch). Every row shows its final status, with what changed in the Note column.
Updated after the fixes: every row below shows its final status, with what changed in the Note column. Decisions for you, the things I could not do and how to check each flow are at the bottom.

## Accessibility (update prompt 17 and the accessibility pass before it)

Report: `docs/ACCESSIBILITY_REPORT.md`. Done:

- **Calendar shapes** (`DesignSystem/CalendarLevelMark.swift`): rest dot, thin bar, taller bar, rounded square, circle, in the spec's sizes and colours. Used in the History grid, its legend (and the photo-dot legend) and the year card's strip. Photo dot in the centre, navy selection ring kept, 1 pt darker outline on level 1 and the rest dot with Increase Contrast. Previews: levels, greyscale, Increase Contrast, AX5 legend.
- **The sun in words** (`Logic/SunWords.swift`): `sunPositionWords(fraction:)` and `SunSpeech` (This week, The long game, Today, Timer, calendar day). Each Home sun is one element: label = words, `accessibilityValue` = numbers; on This week it is adjustable (swipe reads "Monday, 1 hour 10 minutes", "Saturday, not yet").
- **Timer:** the sun reads "Session … rays lit … Total …"; a lit ray posts a queued, low-priority "Ray 6 lit" only while VoiceOver is on; pause, resume and save are announced.
- **Calendar days** read "Thursday 22 October. 2 hours, a good day. Has a photo."; they are real buttons with a larger touch area and the selected trait.
- **Non-colour cues:** forecast is dashed (already); the Growth tab now has a "Played / Forecast" legend in words; reached/covered states already say so in words; the stretch arc's travelled part is 3 pt over a 2 pt dotted track (already). Changed: calendar levels (colour only before), "No note" grey (2:1 → 4.4:1), note placeholder (3.3:1 → 5.1:1), forecast words on the chart chip (3.1:1 → 5:1), year-card label (4.0:1 → 4.8:1), Timer strip caption (65% → 80% white).
- **Other:** Dynamic Type up to AX5; Reduce Motion on every page and tab change (`lgAnimation`); Reduce Transparency and Increase Contrast make the translucent buttons and glass strip firmer; Button Shapes underline plain text buttons; photos and the sun ignore Smart Invert; chevrons scale with text; headings on every screen; photo viewer has a Zoom action.

Not done or not testable here:

- **Accessibility Inspector audit:** update 47 runs the same audit engine on every screen from the UI tests (below); the Inspector itself still needs hands on a Mac (steps in the report).
- Real VoiceOver speech, Voice Control and the queued ray announcement: need a real iPhone or hands-on Simulator use.
- Strings: the spoken sentences are one `String(localized:)` each, with the plural parts ("3 days", "1 hour") taken from the existing pluralised catalog entries rather than new catalog variations. The catalog is English only.
- Dark appearance: not started (a design job of its own).

## App icon (update prompts 20 and 25)

| Requirement | Status | Where | Note |
| --- | --- | --- | --- |
| Eleven icons (Start, then 1,000 … 10,000) in the spec's geometry | ✅ | `Tools/MakeIcon.swift`, `Assets.xcassets/AppIcon*.appiconset` | One `drawIcon(hours:look:)`; number drawn as outlines. The sun is drawn from the same numbers as SunView |
| Dark and Tinted for every set | ✅ | same | Dark reuses the artwork; Tinted is greyscale |
| Alternate sets listed in `project.yml` | ✅ | `project.yml` | `ASSETCATALOG_COMPILER_ALTERNATE_APPICON_NAMES` |
| `IconStage.for(totalHours:)` and `IconPlan` | ✅ | `Logic/IconStage.swift` | Tests in `IconStageTests.swift` |
| Every thousand changes the icon after the celebration's main button (update 50) | ✅ | `HomeView.celebrationDone` | 2,500 and 7,500 celebrate but never change it themselves; jumps go to the highest stage |
| Other thousands change the icon once the sheet or timer has closed | ✅ | `HomeView.sheetClosed`, `syncIconQuietly` | Uses each sheet's `onDismiss`; Watch / Live Activity saves wait for the next active Home |
| `IconStage` is a count of thousands; old stored value treated as unknown | ✅ | `Logic/IconStage.swift`, `Models.swift` | No migration |
| Quiet lowering on launch / foreground, never during a session | ✅ | `HomeView.syncIconQuietly` | Replace my craft resets at once (`OneCraftSheet`) |
| Settings switch "App icon grows with you" | ✅ | `SettingsView.iconCard` | Standard Toggle, so VoiceOver and Dynamic Type work |
| Previews of all eleven stages, Dark and Tinted | 🟡 | `DesignSystem/IconStageView.swift` | Built; not opened in the Xcode canvas from here |
| Real alternate-icon switching on a device | ❌ | | Not run on a real iPhone; see "how to check" in the hand-over |

## Data and maths

| Requirement | Status | Where | Note |
| --- | --- | --- | --- |
| Four entities Craft, YearEstimate, Session (timer/manual/catchUp), Settings | ✅ | `Models/Models.swift` | Settings is `AppSettings`. `syncEnabled` exists but the toggle only wrote UserDefaults |
| Totals always derived, never stored | ✅ | `Logic/Summary.swift`, `Logic/Basics.swift` | |
| Baseline, logged, total | ✅ | `Logic/Basics.swift` | |
| Progress capped at 100%, keeps counting | ✅ | `Totals.progress/percent` | |
| This week, Pace (12 weeks, blended with latest estimate) | ✅ | `WeekMath`, `Pace` | |
| One active craft; archived crafts read-only | ✅ | `AppRoot`, `OneCraftSheet`, `ArchivedCraftsView` | |
| "Logged hours" only from after onboarding | ✅ | `SessionFormView` | Fixed: the add-hours calendar now starts on the onboarding day, so nothing is counted twice |
| Settings: `weeklyTargetHours`, `targetSetAt`, `targetEndsAt`, `lastHomeTab`; `TargetPeriod` history (hours, start, end) | ✅ | `Models/Models.swift`, `TargetSaving` | Also `targetPromptShownAt`, so the new-year sheet opens once. A new target moves the old one into `TargetPeriod`; past weeks use the target of their last day (`TargetHistory`) |
| The 12 months run from the day the target is set | ✅ | `WeeklyTarget.endDate` | Counted from the start of that day, so it ends at midnight 12 months later |
| Forecast uses the target for those 12 months only when the recent pace is within 25% of it | ✅ | `WeeklyTarget.forecastWindow`, `ForecastEngine.monthlyRate` | Mid line only; the low/high band is unchanged. The Growth tab and its what-if use it too |
| The SwiftData database stays where it always was | ✅ | `CloudSync.configuration` | Fixed in Part 4: once the app had an App Group, SwiftData's default moved the database into the group's folder, which would have left saved data behind. It is pinned to the app's own folder and `StoreLocationTests` guards it |

## Onboarding

| Requirement | Status | Where | Note |
| --- | --- | --- | --- |
| Welcome: sunrise gradient, sun, one line, Get started only (no sign-in button) | ✅ | `WelcomeView` | Update 21 |
| Welcome back from iCloud: looks quietly for a game for at most 3 s on a first launch; Continue my game / Start a new game (the iCloud game is archived, not deleted) | 🟡 | `AppRoot`, `WelcomeBackView`, `WelcomeBack` (Logic) | Decision logic and timing are unit-tested. The real restore needs a second device or a reinstall with your iCloud, not tried here |
| Your craft: search, five groups, custom name 2–40 | ✅ | `CraftStepView`, `CraftSuggestions` | |
| When did you start: stepper, default year − 3, 1940…now | ✅ | `StartYearView` | |
| Current year skips step 3 | ✅ | `StartYearView`, `YearlyHoursView` | Decided: no skip. Step 3 shows one slider for this year; set it to 0 if starting from scratch. Spec updated |
| Hours per week: one slider per year 0–40, live estimate, Continue | ✅ | `YearlyHoursView` | Design file says max 30; spec says 40, code follows spec. The button now says Continue |
| Step dots show 6 steps (5 when A gentle nudge is left out) | ✅ | `LGStepBar`, `OnboardingHeader`, `OnboardingSteps` | Update 38 |
| Lighter copy: one title and at most one short line on Welcome, the intro pages and steps 1, 2, 3, 3b; chips under group labels; big − / + year stepper; "Your starting score" under the card | ✅ | `WelcomeView`, `IntroView`, `CraftStepView`, `StartYearView`, `YearlyHoursView` | Update 21. Unused strings removed from the catalog |
| Step 4 "Your weekly pace": one line, big − / + stepper 1–40 by 0.5, no hint line, no quick-pick chips, one quiet line "About 1 h 43 m a day · until Nov 2027", Continue. From This week it keeps "Your pace for the year" and Save | ✅ | `WeeklyTargetView`, `OnboardingFlow` | Update 21. The quick-pick chips remain only on the catch-up average stepper |
| Step 5 "Keep your game safe": iCloud card with the switch on by default, privacy line, Continue to step 6 (Start playing, which saves everything and opens Home on The long game once, when step 6 is left out). Without an iCloud account the switch is off and disabled with the sign-in line | ✅ | `ICloudStepView`, `OnboardingFlow`, `ICloudSwitchState` | Update 21. The signed-out look was seen in the Simulator (no iCloud account there) |
| Step 6 "A gentle nudge": winking sun with a bell bubble, two rows (milestones with the craft's name, long-session check), Allow notifications (only iOS's prompt; never turns on the daily reminder) or Not now (no prompt), both finish onboarding and set `notifications.asked`. Left out when permission is already decided | ✅ | `NotificationsStepView`, `OnboardingFlow`, `OnboardingSteps` | Updates 38, 40. Tested: step order, skipping, onboarding leaves the reminder off. Previews at the smallest and largest text. Not yet seen in the Simulator by me |
| Edit from Home: Save restarts the 12 months today | ✅ | `WeeklyTargetView`, `TargetSaving` | |
| Reminder 14 days before the end; "A new year of pace" sheet once, old value filled in | ✅ | `TargetCycle`, `TargetRow`, `HomeView` | After the end date the reminder stays in the target row until a new target is set. A game with no target yet gets the same sheet once, titled "Your pace for the year" |

## The sun giggles when tapped (update prompt 15)

| Requirement | Status | Where | Note |
| --- | --- | --- | --- |
| Seven recordings trimmed to the loudest laugh, evened to the same loudness, 10 ms fade-in and a 0.18 s fade-out, AAC `.m4a` made with `afconvert` | ✅ | `LongGame/Resources/Sounds/giggle-1.m4a` … `giggle-7.m4a` | Six are 1.2 s. `giggle-3` (your longest, 1.5 s) is kept for the five-tap laugh and is never picked for a normal giggle. Your originals stay in `Sounds/giggles/sun_laughs/`, outside the app target and never uploaded |
| `GiggleSoundPlayer`: preloads the clips, random pick that is never the same twice in a row, volume 0.7, one clip at a time, `.ambient` session, skips when `secondaryAudioShouldBeSilencedHint` | ✅ | `Sound/GiggleSoundPlayer.swift`, `GiggleClipPicker` | The sound starts 0.05 s after the tap |
| Settings → Sounds → Giggle sound, on by default; when off the audio session is never touched and no clip is loaded | ✅ | `SettingsView.soundsCard`, `AppSettings.giggleSound`, test `withTheSettingOffTheAudioSessionIsNeverTouched` | The session is set up the first time the sun is shown with the switch on, so the first tap starts instantly |
| Laughing face (eyes > <, open mouth, small pink tongue, deeper cheeks #F48FA8) and a surprised face | ✅ | `SunView` (`SunFace.laughing`, `.surprised`) | Previews: 'Sun faces' |
| The sequence: squash 107% × 92% and 6 pt down with the surprised face, laugh with the wiggle −8°, +7°, −5°, +3°, −1° and hops of 6 and 5 pt, rays to 108% and back, four sparkles, spring back (response 0.35, damping 0.6), 0.2 s wink | ✅ | `Logic/SunGiggle.swift` (`GiggleMotion.pose`) | A pure function of time, tested at each stop. Never more than 6 pt or 8° |
| Driven by time, not timers: the sun redraws only from the first to the last moment of a giggle | ✅ | `GiggleSchedule` (a `TimelineSchedule`), `GigglingSun` | **Different from the prompt:** I used a `TimelineView` with the pose worked out from timestamps instead of `phaseAnimator` or `keyframeAnimator`, because it can be tested exactly and follows the project rule that animations come from timestamps. There are no timers either way |
| The sun's place on the gauge or arc does not change; the sea and its mask stay in front | ✅ | `SunriseCanvas`: the giggle moves the sun inside the masked layer | Preview 'Giggle · every frame' |
| Haptics: soft at 0, light at 0.25 s and 0.45 s, only when system haptics are on | ✅ | `GigglingSun` (`sensoryFeedback`) | Cannot be felt in the Simulator |
| A tap during a giggle restarts the animation; a new sound starts only when the clip has finished | ✅ | `GiggleTaps` | Tested |
| Five taps in 2 s: the big laugh (longest clip, one full spin of the rays), then taps are ignored while it lasts and only wink for 3 s | ✅ | `GiggleTaps`, `GiggleMotion` (kind `.big`) | The fifth tap may cut a normal clip short, so there are never two sounds at once |
| Works on Home (all three tabs), the intro pages and the future-self sheet | ✅ | `SunriseHero` | The sun's tap target is the whole sun, at least 44 pt, and never below the waterline |
| Tip jar | ⚠️ | n/a | There is no tip jar screen in the app yet (only `TipStore`), so there was nothing to add the giggle to. It will work with `SunriseHero` when it exists |
| The Timer: a tap gets only a soft wink, no sound, no wiggle, no haptic, no audio session | ✅ | `TimerView` (`tapWink`) |  |
| Not in widgets, the Watch, the Live Activity or the year card image | ✅ | They use `SunView` or `SunriseCanvas` without a giggle | |
| Reduce Motion: the laughing face for 0.8 s with haptic and sound, nothing moves | ✅ | `GiggleMotion.pose(reduceMotion: true)` | Tested |
| VoiceOver: the custom action 'Tickle the sun' | ✅ | `SunriseHero`, `TimerView` | Not run with VoiceOver |
| Tests: tap logic, no overlapping sound, five taps in 2 s, 3 s rest, never the same clip, setting off means no session, schedule, controller | ✅ | `LongGameTests/SunGiggleTests.swift` |  |
| Previews of the sequence | ✅ | `SunriseHero.swift`: 'Giggle · every frame', 'Giggle · big laugh and Reduce Motion' |  |

Not seen or heard on a device: the Ring/Silent switch (only a real iPhone can test it), the haptics, and VoiceOver.

## Scrub the forecast (update prompt 16)

| Requirement | Status | Where | Note |
| --- | --- | --- | --- |
| `milestoneDates`: 1,000 / 2,500 / 5,000 / 7,500 / 10,000 h as the day first reached (estimate flag inside the onboarding estimate) or the forecast month; none beyond 30 years | ✅ | `Logic/GrowthScrub.swift` | Uses the forecast with the 'What if I practise more?' extra hours |
| `curvePoint(at:)`, `crossedMilestone(from:to:)` (either direction, Today included) | ✅ | `GrowthScrub` | Arriving on a milestone counts, leaving one does not |
| A tap never repeats while the finger rests on a milestone | ✅ | `GrowthScrub.Tracker` | Moving well away (2% of the line) re-arms it |
| Texts for past, future and milestone points; idle headline as on the card | ✅ | `ScrubText` | Dates and numbers formatted for the user's locale (the example in the spec uses British English) |
| Tests: reached by estimate, by logged hours, still ahead; exactly on Today; left and right; 'Not within 30 years'; the slider's extra hours | ✅ | `LongGameTests/GrowthScrubTests.swift` | 379 tests pass |
| Expand button (36 pt circle) and a tap on the chart open a full-screen cover; zoom transition; close with the X or a swipe down on the top of the screen | ✅ | `GrowthTab`, `GrowthScrubView` | The zoom is iOS 18 and later; on iOS 17 the cover slides up. The swipe down works on the header and headline, because the chart belongs to the scrubbing finger |
| Same chart code as the card, bigger, y labels 0 / 2.5k / 5k / 7.5k / 10k; milestone dots (navy filled when reached, orange outline ahead); the sun at 10,000 | ✅ | `GrowthChartView` | One view for both styles |
| Draw-in 0.8 s, 0.5 s, 0.3 s and a bouncing sun; Reduce Motion: a 0.2 s fade | ✅ | `GrowthScrubView.drawIn` |  |
| Scrub with `chartXSelection`, a navy line and a white dot with a navy ring snapped to the curve; floating label that flips side; point kept 1.5 s after the finger lifts | ✅ | `GrowthScrubView`, `GrowthChartView` | Seen working on the iOS 18.2 Simulator with a drag |
| Hint 'Drag along the line' goes away for good after the first scrub | ✅ | `AppSettings.scrubHintSeen` |  |
| Haptics: light impact at a milestone with a 0.4 s gold ring; selection tick at Today and both ends | ✅ | `sensoryFeedback` keyed on the milestone index | Cannot be felt in the Simulator |
| VoiceOver: Audio Graph, adjustable action through Start, milestones, Today, Finish line, 'Close chart' | ✅ | `GrowthChartDescriptor`, `ScrubText.stops` | The Audio Graph and the stepping were not run with VoiceOver |
| Previews: portrait, landscape, wide; scrubbed at a past milestone, Today and a future milestone; 'Not within 30 years' | ✅ | `GrowthScrubView.swift` |  |

Not seen: landscape and wide windows on a device, the zoom transition on iOS 26.

## Liquid Glass (update prompt 14)

| Requirement | Status | Where | Note |
| --- | --- | --- | --- |
| Only Apple's glass APIs, every one behind `if #available(iOS 26, *)`; iOS 17-25 unchanged | ✅ | `DesignSystem/Glass.swift`, `Components.swift` | glassEffect, GlassEffectContainer, glassEffectID. The shared styles pick the look, so feature views do not change per OS. `lgFlat` forces the old look on a newer system, for previews |
| Segmented control: glass capsule track, brighter interactive lens that morphs; Reduce Motion: no stretching; VoiceOver tab list | ✅ | `LGSegmentedControl` | Used for Home and History, and Your year. The tab-bar trait is on every OS |
| Primary button: 56 pt ink-tinted glass capsule, white text | ✅ | `LGButtonStyle.primary` | Uses glassEffect with an ink tint rather than `.glassProminent`, so every call site stays `.lg(.primary)` |
| Secondary button: 48 pt clear glass capsule, navy text (Add past hours, Discard) | ✅ | `LGButtonStyle.quiet` | New kind, a plain text button before iOS 26. 'Keep playing' stays a primary button as before |
| Toolbar icons: 44 pt glass circles | ✅ | `LGIconButton` | Home's History icon now uses it too |
| Timer: Pause and Resume clear glass; Finish bright glass with navy text; stretch strip removed in update 21 | ✅ | `LGButtonStyle` | `lgGlassStrip` deleted with the strip |
| Warm wash #FFF0D6 at the top of Home and History | ✅ | `LGColor.warmWash`, `lgWarmScreen` | iOS 26 only, so iOS 17-25 looks the same |
| Header floats while content scrolls under it | ✅ | `lgTopBar` | Uses the system's soft scroll edge (`safeAreaBar`) on iOS 26. Home's tabs scroll with the page, as before, so only the header floats |
| Previews of each style, glass and flat, light and over the night sky | ✅ | `DesignSystem/GlassPreviews.swift` |  |

**Not verified:** the iOS 26+ glass look has not been seen. The iOS 27 Simulator here would not run any app (even Settings hung), so it compiles for iOS 27 but I could not look at it. The old look was run on the iOS 18.2 Simulator (no iOS 17 runtime is installed) and all 351 tests pass there. Reduce Transparency, Increase Contrast, Dynamic Type XXXL and the 4.5:1 contrast check on glass still need a look on a working iOS 26+ Simulator or device.

## Your year card (update prompt 13)

| Requirement | Status | Where | Note |
| --- | --- | --- | --- |
| `YearSummary`: hours, days of practice, Rhythm, most played month, total at year end, percent, calendar levels, 'since' date, photos newest first | ✅ | `Logic/YearSummary.swift` | Pure, nothing stored. Rhythm is the middle of the practice days per week over complete weeks inside the year (and after the game began) |
| Which year: the current one, the one that just ended from 1 to 15 January; rows hidden under 4 weeks of data | ✅ | `YearSummary.defaultYear`, `hasEnoughData` | Four weeks = 28 days since the start of the year or the game, with something logged |
| Tests: hours and days, Rhythm, months and ties, 1-15 Jan, onboarding in the year, under 4 weeks, Sunday or Monday, 31 December midnight, rendering sizes | ✅ | `LongGameTests/YearSummaryTests.swift` | 351 tests pass |
| Entry rows: History -> Growth all year; The long game tab 1 Dec - 15 Jan | ✅ | `GrowthTab`, `HomeView` | Quiet rows, no notification or pop-up |
| Your year screen: back chevron, title menu to pick a year, Sunrise / Evening / Photos, scaled preview, Show hours, Share | ✅ | `Features/Year/YearScreen.swift` | Photos only with at least 6 photo sessions in the year. Long-press a photo tile to swap it |
| Cards at 360 pt, fixed text sizes: Sunrise and Evening 9:16, Photos square; the still happy sun, year strip, three stats, footer; nothing gold on the water | ✅ | `Features/Year/YearCardView.swift`, `SunriseCanvas` | Reuses the sun, sea and calendar colours; the sea gained a palette so Evening can have its own |
| Sharing: ImageRenderer at 3x (1080 x 1920 or 1080 x 1080), PNG through ShareLink, always the chosen look | ✅ | `YearCardRender` | No new permission. Tested sizes and that light and dark system settings give the same picture |
| VoiceOver: preview is one element with a spoken summary; screen supports Dynamic Type | ✅ | `YearCardText.spoken` |  |
| Numbers and month names follow the user's locale; previews of all three cards with hours shown and hidden | ✅ | `YearCardText`, `YearCardView` previews | The rest of the app's copy is English |
| Debug option: fill a sample year (and remove it) | ✅ | Settings, Debug only | About 60% of this year's days so far, six with a made-up photo |

Not seen on a device: the share sheet (Instagram Stories and so on).

## A note and a photo (update prompt 12)

| Requirement | Status | Where | Note |
| --- | --- | --- | --- |
| `Session.photo` (external storage) and a `hasPhoto` flag; existing sessions keep working | ✅ | `Models/Models.swift` | Adding optional attributes is a lightweight automatic migration, so no versioned schema was needed. `hasPhoto` lets lists and the calendar avoid loading images |
| Photo saved as JPEG, longest side 2048 px, quality 0.8, no metadata; never enlarged | ✅ | `Logic/PhotoProcessing.swift` | Tested with a picture carrying GPS and camera details |
| Thumbnails made on the fly, cached in memory, not stored | ✅ | `Features/Photos/PhotoThumb.swift` |  |
| Note limit 500 characters | ✅ | `SessionRules` | Was 280 |
| Finish sheet row: 64 pt dashed camera square and soft note field; nothing focused or opened by itself | ✅ | `NotePhotoRow`, `FinishSheet` | Take photo, Choose from library (PhotosPicker, no permission). Take photo is hidden where there is no camera (the Simulator). Camera permission is asked by the system on first use |
| `NSCameraUsageDescription` | ✅ | `project.yml` | 'Take a photo of what you made, if you like.' |
| Edit later: same two fields in the session editor | ✅ | `SessionFormView` | Also reached from the History day card |
| Calendar: white 4 pt dot on days with a photo; second legend line only once there is a photo | ✅ | `CalendarTab` |  |
| Day card: 56 pt thumbnail and note per session; 'No note' in light grey | ✅ | `CalendarTab.sessionRow` | A manual session's note is its title as before |
| Full-screen viewer: close, date and 'Evening · 1 h 15', pinch zoom, note, strip of thumbnails, swipe across all days newest last, ... menu (Change photo, Edit note, Remove photo with confirmation); cross-fade with Reduce Motion | ✅ | `PhotoViewer` | VoiceOver: swipe up or down on the photo to move between photos, thumbnails are buttons |
| CSV export has notes, escaped, and no photos; Delete all data removes photos; deleting a session deletes its photo | ✅ | `CSVExport`, `SettingsView.deleteAll` | Delete all now deletes sessions one by one so every photo file goes |
| CloudKit: photos sync only when sync is on | ✅ |  | Automatic with external storage; cannot be tried without your Apple Developer account |
| Tests | ✅ | `LongGameTests/NotePhotoTests.swift` | Size limit, JPEG, stripped details, note limit, CSV escaping, photo days, deleting a session |

Not seen on a device: the camera, and the viewer's gestures. Check them by hand (below).

## A simple stretch, no 40 h cap, the chosen-pace forecast, today's sessions (update prompt 26)

| Requirement | Status | Where | Note |
| --- | --- | --- | --- |
| Stretch = weekly pace ÷ 7, nearest 5 min, same every day (7 h → 1 h, 12 h → 1 h 45, 3 h → 25 m) | ✅ | `Stretch.stretch(weeklyHours:)` | Never 0: a tiny pace gives 5 m. **100 h gives 855 m, not 857:** 857 is not a multiple of 5, so I followed the "nearest 5 minutes" rule. Tell me if you want 857 |
| Practice-day guessing, free day, "week covered", carry-over removed (logic, screens, strings, VoiceOver, debug switches, tests) | ✅ | `TodayStretch.swift`, `TodayContent`, `SunWords`, `DebugOptions`, `SettingsView` | The two Debug rows for the stretch are gone |
| `StretchState` has `.inProgress` and `.covered` | 🟡 | `StretchState` | Plus `.noTarget`, which Home needs to fall back to This week when no pace is set yet |
| Covered state, moon and "40 m to the moon" kept | ✅ | `TodayNumber`, `TodayQuietLine` | |
| Hours-per-week limits are 168 (yearly rows 0–168, pace 1–168 in halves, Catch-up 0–168); `YearEstimate` clamps to 0–168; entry sheet says "0 to 168" | ✅ | `WeeklyTarget.maxHours`, `HoursStepSpec`, `CatchUp.maxWeeklyHours`, `YearEstimate.clamped` | One constant. The 24 h limit for a single day is unchanged |
| Forecast = two straight lines from today: chosen pace (+ What-if extra) and recent pace; Low/Mid/High, trend, band and the 25% rule removed | ✅ | `ForecastEngine.line`, `Forecast`, `ProgressSummary` | With no pace chosen, the chosen line uses the recent pace |
| Chosen-pace date everywhere: Growth headline, Home Finish line, Meet your future self, Your year, scrubbing, Watch | ✅ | `forecast.chosen` | |
| Growth chart: dashed orange chosen line with the sun and "Your pace"; dotted grey (#9AA1B5, dash 1–6, round caps) recent line with "Recent pace"; no band, no legend | ✅ | `GrowthChartView` | The chart runs to the later of the two finish dates (30 years at most) |
| Headline, "At your recent pace: around 2039", "after YYYY", "You're already playing at this pace", "You crossed the finish line on 12 May 2035"; What-if text "On top of your chosen pace of 12 h a week." | ✅ | `ForecastText`, `GrowthTab` | |
| Full screen: same two lines, draw-in past → dashed → dotted → sun, future points read "At your chosen pace", VoiceOver describes both lines | ✅ | `GrowthScrubView`, `DrawProgress`, `GrowthChartDescriptor` | The draw-in is now driven frame by frame (it used to be a sliding mask). Reduce Motion: a 0.2 s fade |
| Today's sessions: header, one row per session that started today (oldest first), "Now · 12 m" with a pulsing dot first, tap to edit in the History sheet, hidden when empty, VoiceOver text | ✅ | `TodaySessionsView.swift`, `Logic/TodaySessions.swift`, `HomeView` | The whole Today page scrolls (hero included) with Start session and Add past hours pinned, as on the other tabs. A running row is not tappable |
| Previews with 0, 2 and 6 sessions plus a running timer, and AX5 | ✅ | `TodaySessionsView.swift` | |
| Tests | ✅ | `TodayStretchTests`, `HoursSteppingTests`, `WeeklyTargetTests`, `CatchUpTests`, `LogicTests`, `GrowthTests`, `TodaySessionsTests` | 476 tests pass |

Not seen: the Growth chart, its full-screen draw-in and the Today list at AX5 in the Simulator (only the Today tab with one session). Check them by hand (below).

## Today's stretch (update prompt 11)

| Requirement | Status | Where | Note |
| --- | --- | --- | --- |
| No gold glints on or in the water, anywhere | ✅ | `SunriseHero`, `SunriseMotion` | Layer order glow, sun, sea fill, pale wave, navy line. The widgets and Watch draw their own sea and have no glints |
| Practice days: practised on the weekday in at least 2 of the last 4 full weeks; under 2 full weeks of history, or none qualify, every day counts | ✅ | `Stretch.practiceDays` | A full week is a finished week that began on or after the first logged day |
| Stretch states stretch, covered, freeDay, weekCovered, noTarget; stretch = (target - hours before today) / practice days left, nearest 5 min, at least 15 — **replaced in update 26 by weekly pace ÷ 7** | ✅ | `StretchState`, `Stretch.todayStretch` | Nothing stored. `StretchPlan` is the fixed part, so today's own sessions never move it. Target from the TargetPeriod history |
| Done today = every session that starts today plus the running timer | ✅ | `StretchSource.runningSeconds` | A timer started before midnight counts towards the day it started |
| Tests for rounding, minimum, short yesterday, today's sessions, rest days, week covered, no history, Sunday vs Monday, midnight, time zone | ✅ | `LongGameTests/TodayStretchTests.swift` | 308 tests pass |
| Home third tab Today / This week / The long game; opens on Today, after onboarding on The long game once | ✅ | `HomeView`, `HomeTab`, `AppSettings.lastHomeTab` | A value saved by an older version (This week) also opens on Today. With no target, Today shows This week instead |
| Arc, gold travelled line, moon; sun glides between arc and scale in 0.6 s (Reduce Motion: no glide) | ✅ | `GaugeHero`, `StretchArt` | Same sun and sea components and water rule |
| Big number, 'of today's ...', one quiet line, exact texts for every state; VoiceOver reads the picture as one element | ✅ | `TodayContent`, `StretchText` |  |
| Duo wide layout has the third tab | ✅ | `HomeView.widePage` | Checked in code and the build; not seen on a Duo-shaped simulator |
| No strip on the Timer (update 21). When covered mid-session the sun winks once and a quiet gold line 'Today's stretch covered' shows under 'Next ray in'; never interrupts | ✅ | `TimerView` | Driven by the timer's own TimelineView. No sheet, alert, sound or extra haptic. `StretchStrip.swift`, its strings and glass style are deleted. Checked by build and tests; I did not get to look at the Timer in the Simulator after the change |
| Finish sheet line 'Today's stretch covered.' | ✅ | `FinishSheet` | Only if this session covered it; follows the trimmed time |
| Live Activity, widgets, Watch unchanged | ✅ |  | They show This week or The long game as before |
| Debug options for hours this week before today and a rest day | ✅ | Settings, Debug only |  |
| New text in the String Catalog | ✅ | `Localizable.xcstrings` |  |

## Home

| Requirement | Status | Where | Note |
| --- | --- | --- | --- |
| No cards; segmented control This week \| The long game under the header | ✅ | `HomeView`, `LGSegmentedControl` | Changed after your note: Home opens on The long game right after onboarding (once), and on This week at every launch after that. The tab you tap is not remembered (`HomeView.chooseOpeningTab`) |
| Craft name with History and + stays on top as a bar | ✅ | `HomeView.columnPage` | The header is pinned and the page scrolls under it. On a wide window the left pane never scrolls, so it was already fixed |
| Sun as a gauge: vertical scale, navy pill at the sun's height, dashed gold line | ✅ | `GaugeHero`, `GaugeGeometry` | Scale labels use #68718C instead of the design's #8A93AB (2.9:1) to reach 4.5:1 |
| Sun's centre linear from the horizon to the top tick; above 100% it stays up with open eyes | ✅ | `GaugeGeometry.centreY`, `HomeGauge.reachedTop` | Matches the design's heights (6.5 of 12 h at 146 pt, 3,294 h at 175 pt) |
| This week scale 0 → target (ticks 0, half, target); long game 0 → 10,000 (every 2,500) | ✅ | `HomeGauge` | With no target yet, this week's scale uses the recent pace rounded |
| Tab switch: sun glides 0.6 s, labels cross-fade | ✅ | `GaugeHero` (animatable), `HomeView.selectTab` | Checked frame by frame. With Reduce Motion the sun jumps and only the labels fade |
| This week: "6.5 h", "of 12 h this week · 54%", 7 day bars, target row | ✅ | `CountingWeek`, `DayBarsRow`, `TargetRow` | The percentage is never 100% before the target is met |
| Day bar tap opens that day in History | ✅ | `DayBarsRow`, `HistoryView(day:)`, `CalendarTab` | Days still to come are not buttons |
| Target row: "5.5 h to go · 3 days left" / "Target reached · +1.5 h", "Your pace for the year…", opens the target screen | ✅ | `TargetRow`, `WeekTarget` | |
| The long game: total, "of 10,000 hours · N%", Pace / By Nov 2027 / Finish line, Meet your future self row | ✅ | `CountingTotal`, `HomeView` | "By …" is the target times the share of the year left; "–" with no target. The row has no sun icon, as in the design |
| Recent rows removed from Home | ✅ | `HomeView` | Sessions live in History and on the day bars |
| Opaque sea always covers the lower sun; animation and Reduce Motion kept | ✅ | `SunriseCanvas`, `SeaFill`, `AboveWater` | Pixel tests at 8 heights, 3 widths and every wave phase |
| Start session / Add past hours; "Back to session" or "Resume" | ✅ | `HomeView` | Your checklist says "Resume" while running; the spec says "Back to session" |
| Header: craft name, History, + and Settings | ✅ | `HomeView`, `HistoryView` | Changed after your note: the Settings gear is in the Home bar too (History still has its own gear) |
| No info icon, About, Line of the day | ✅ | | `design/About.dc.html` is still in the folder (not in the app) |

## History

| Requirement | Status | Where | Note |
| --- | --- | --- | --- |
| Calendar: 53 weeks, blue rest, four levels, tap a day, edit/delete | ✅ | `CalendarTab`, `Practice.swift` | |
| Rhythm, Steady for, Active days; no streaks; no icon by Rhythm | ✅ | `CalendarTab`, `Practice.swift` | `README.md` and `CLAUDE.md` said "streaks": reworded |
| Growth: past, dashed chosen-pace line with the sun, dotted recent-pace line, "Finish line · 10,000 h", no band, no legend, no weekly card (update 26) | ✅ | `GrowthTab`, `GrowthChartView` | |
| Forecast per "Forecast algorithm" (30 y limit, blended pace) | ✅ | `Logic/Forecast.swift` | |
| "after YYYY" for a line that misses 30 years | ✅ | `ForecastText.headline`, `year`, `recentLine` | "At your recent pace: after 2056" |
| "Not within 30 years" text | ✅ | `ForecastText.headline` | The likely-range sentence is gone (update 26) |
| What-if slider live, not saved | ✅ | `GrowthTab` | |

## Timer

| Requirement | Status | Where | Note |
| --- | --- | --- | --- |
| Timestamp-based, survives closing | ✅ | `TimerState`, `TimerStore` | |
| Live Activity + Dynamic Island with Pause/Resume and Finish | ✅ | `LongGameWidgets` | Fixed: lock-screen buttons now have VoiceOver labels (Pause/Resume, Finish). Not testable in the Simulator |
| Finish sheet: duration ±5 min, note, Save, Discard | ✅ | `FinishSheet` | |
| 4 h notification, 12 h auto-pause | ✅ | `Notifications`, `TimerState` | |
| Total in gold with one decimal, counting up | ✅ | `TimerView` | |
| "This session" + clock + caption "Next ray in m:ss" only | ✅ | `TimerView`, `SunHour.caption` | |
| Animation table rows | ✅ | `TimerView`, `SunView`, `TimerSky` | Breathing, halo, motes, turning, rays, wink, sky, golden hour, pause, resume, finish all present |
| Hour bounce + sparkle ring | ✅ | `TimerMoments`, `TimerView` | |
| No quote | ✅ | | |
| Reduce Motion | ✅ | `TimerView`, `HomeView` | Fixed: the "Saved" burst and jump, and the Home count-up, now respect Reduce Motion |
| Text contrast ≥ 4.5:1 on the timer sky | ✅ | `TimerSky`, `TimerView` | Fixed: the sky now ends in plum (#7B4378, as dark as the design's #6E3D74) and secondary text is 80% white: 4.9:1 or better everywhere |
| VoiceOver "N of 12 rays lit, M minutes…" with correct plural | ✅ | `TimerView`, `TimerLogic` | Fixed: "1 minute into this hour" |

## Other flows

| Requirement | Status | Where | Note |
| --- | --- | --- | --- |
| Add past hours: day, hours 0–12, minutes by 5, note 280, "Add N hours", no future, ≤ 24 h a day | ✅ | `SessionFormView` | Date picker lower bound fixed (see above) |
| One craft sheet and confirmation and archiving | ✅ | `OneCraftSheet` | Spec Screen 0 says Welcome shows "after Replace my craft"; Screen 8 says it opens step 1. Decided: Welcome shows again; code and spec updated |
| Welcome back: 7-day rule, once per 7 days, week sliders, average slider, even split, "Added after a break" | ✅ | `CatchUp.swift`, `CatchUpSheet` | |
| Welcome back copy | ✅ | `CatchUpSheet` | Fixed: copy says "practise" in all three places; the sun has open eyes |

## Accounts, sync, notifications, settings

| Requirement | Status | Where | Note |
| --- | --- | --- | --- |
| Works with no account | ✅ | | |
| Sign in with Apple | ✅ removed | | Update 21: code, `AuthenticationServices`, entitlement, Settings rows and strings are gone. There was no test for it |
| Save to iCloud: SwiftData + CloudKit private database only when the setting is on, otherwise a local-only store; switching reopens the same database file without losing data; last edit wins per session; running timer is device-local | 🟡 | `CloudSync.swift` (`StoreHost`), `LongGameApp` | Store choice and switching are unit-tested with in-memory stores. Real syncing between devices needs a real iPhone signed in to iCloud, not tried here |
| Settings → iCloud group: switch, status line (Up to date / Syncing… / Last synced 10:42 / sign-in hint), Delete iCloud copy with confirmation that leaves this device's data | 🟡 | `SettingsView`, `ICloudMonitor`, `SyncStatus` | Logic tested; "Delete iCloud copy" turns sync off first, then removes the CloudKit zone. The zone delete itself needs a real iCloud to try |
| Export CSV, Delete all data | ✅ | `SettingsView` | |
| YearEstimates editable; archived crafts listed | ✅ | `EstimatesEditorView`, `ArchivedCraftsView` | |
| Settings reachable | ✅ | `HomeView`, `HistoryView` | The gear in the Home bar, and the gear in History |
| Notifications off by default, asked on onboarding step 6 only; starting a session never asks; the old "Want a gentle nudge?" alert is gone. Settings asks only if never asked, and points to iPhone Settings when off | ✅ | `OnboardingFlow`, `SettingsView`, `Notifications` | Update 38. `NotificationAskTests.startingASessionNeverAsks` |
| Daily reminder: off for everyone until turned on in Settings (19:00 every day to start, then the person's time and days) | ✅ | `NotificationPlanner`, `SettingsView`, `DailyReminder` | Update 40. `NotificationAskTests` covers the default-off state and turning it on |
| Rhythm nudge (no streak notification) | ✅ | `ReminderPlanner` | |
| Long session | ✅ | `Notifications` | |
| Milestone notification | ✅ | `Milestones.nextCrossing`, `Notifications`, `HomeView` | Added: while a session runs, a notification is planned for the moment its hours carry the total over the next milestone; pausing or finishing cancels it |
| Milestones 100…10,000, each once | ✅ | `Milestones`, `HomeView` | |

## Look and copy

| Requirement | Status | Where | Note |
| --- | --- | --- | --- |
| Flat cards, no shadows | ✅ | `LGCardModifier` | |
| Tokens and sizes from Visual system | ✅ | `Colors`, `Typography` | |
| SF Pro only; no serif/Newsreader | ✅ | | |
| Every string in the String Catalog | ✅ | `Localizable.xcstrings`, `project.yml` | Fixed: 83 missing strings added, 3 stale ones removed; `SWIFT_EMIT_LOC_STRINGS` turned on so Xcode keeps it in step |
| Pluralised number+word labels | ✅ | `Labels.swift` | The rays VoiceOver line is now pluralised too |
| Dynamic Type up to XXXL | ✅ | | Checked at the largest accessibility size on Home, History and Settings. Text wraps and numbers scale down; the stats tiles got a little extra side padding |
| VoiceOver labels on icon buttons and charts | ✅ | | Lock-screen buttons labelled |
| Reduce Motion everywhere | ✅ | | See Timer |
| Minimum 44 pt touch target | 🟡 | `CalendarTab` | The 14 pt calendar squares are smaller by design; the day still opens from a tap |

## Widgets

| Requirement | Status | Where | Note |
| --- | --- | --- | --- |
| Small: sun over the sea at the right height, "6.5 h / of 12 h this week"; App Intent choice This week / The long game | ✅ | `SunWidget`, `SmallSunWidgetView`, `ChooseViewIntent` | Checked on a Simulator Home Screen (it showed "3 h", then "4 h" after saving an hour). The Edit Widget choice itself was not tapped |
| Medium: this-week scene, two bars (gold, navy), "Today 1 h 30 m" | ✅ | `OverviewWidget`, `MediumSunWidgetView` | Drawn and compared with the design; the long-game bar opens the long game tab |
| Lock Screen circular, rectangular, inline | ✅ | `CircularSunWidgetView`, `RectangularSunWidgetView`, `InlineSunWidgetView` | Drawn in tests; not seen on a real Lock Screen. They follow the Lock Screen tint |
| Opaque sea covers the sun at every height | ✅ | `WidgetPictureTests` | Both sizes, three widths |
| Shared App Group data | ✅ | `WidgetSnapshot`, `WidgetBridge` | The app mirrors only what is stored (no totals); the widgets compute with the same Logic |
| Deep link into Home on the matching tab | ✅ | `WidgetLink`, `HomeView.onOpenURL`, `project.yml` | `longgame://home/week` and `longgame://home/longGame`; checked in the Simulator |
| Reload when a session is saved, at midnight, at the start of each week | ✅ | `WidgetBridge.publish`, `WidgetModel.timelineDates` | |

## Apple Watch

| Requirement | Status | Where | Note |
| --- | --- | --- | --- |
| Two swipeable pages (This week with Start, The long game): sun, scale, big number | ✅ | `WatchHomePage`, `WatchScene`, `WatchRoot` | Drawn and compared with the design; not run on a watch (no watchOS Simulator is installed) |
| Timer: focus sun with lit rays, clock, total and next ray, Pause/Resume, Finish | ✅ | `WatchTimerView`, `WatchRoot` | "3,294.7 h · next ray 2:42" matches the design |
| Haptic when a ray lights | 🟡 | `WatchRoot` (`WKInterfaceDevice`) | Plays while the app is on screen. The watch stops the app when the wrist drops, so no tap in the background |
| Finished screen | ✅ | `WatchFinishedView` | Under a minute nothing is saved |
| Complications: circular, rectangular, corner, inline | ✅ | `LongGameWatchWidgets` | Built; not seen on a watch face |
| One session at a time across phone and watch | ✅ | `TimerUpdate`, `TimerStore.applyRemote`, `WatchStore`, `WatchBridge` | The newest change wins; the watch's Start becomes the phone's "Back to session" and its Live Activity |
| Saved sessions | ✅ | `FinishedSession`, `WatchBridge.save`, `PendingSessions` | See Decisions: sent over WatchConnectivity, saved once on the phone (same id) |
| Phone out of reach: watch keeps the session and sends it later | ✅ | `WatchConnection.send`, `PendingSessions` | Queued by the system; it still counts on the watch until the phone has it |
| "Set up Long Game on your iPhone first." | ✅ | `WatchSetupView` | |

## Edge cases

| Requirement | Status | Where |
| --- | --- | --- |
| Time-zone/clock change during a timer | ✅ | `TimerState` (absolute timestamps) |
| Session crossing midnight counts on its start day | ✅ | `Practice.dailySeconds` |
| Editing estimates later, no repeat celebrations | ✅ | `EstimatesEditorView` |
| Deleting a day's only session turns it back to rest | ✅ | `PracticeDaysTests` |
| Passing 10,000 h | ✅ | `Totals`, `SunriseScene` |
| Far-back start year: "Set all to" | ✅ | `YearlyHoursView` |

## Tests

| Requirement | Status | Where |
| --- | --- | --- |
| Baseline, pace, forecast | ✅ | `LogicTests` |
| Rhythm, Steady for | ✅ | `RhythmTests` |
| Catch-up gap, week blocks, even split, once-a-week rule | ✅ | `CatchUpTests` |
| 24 h day limit | ✅ | `SummaryTests.dayLimit` |
| Pluralisation | ✅ | `LabelTests` |
| Milestone notification timing, "after YYYY" text, comma grouping | ✅ | `AuditTests` |
| 12-month window, TargetPeriod history, end-of-year reminder and sheet, forecast rule, week row text | ✅ | `WeeklyTargetTests` |
| Gauge mapping, ticks, day bars, year outlook; sea covers the sun at every height | ✅ | `HomeGaugeTests`, `SunriseTests` |
| Widget numbers, timeline dates, deep links, shared snapshot, widget pictures | ✅ | `WidgetTests` |
| Phone-watch messages, newest timer wins, pending sessions, saving once, watch screens and sea | ✅ | `WatchTests` |
| The database stays in the app's folder | ✅ | `StoreLocationTests` |

## Decisions for you

1. ~~"I already have an account" on Welcome.~~ Decided in update 21: no account at all. iCloud saving replaces it, and Welcome back offers the game it finds. See the iCloud rows above.
2. ~~Starting this year skips step 3?~~ Decided: no skip. Step 3 shows one slider for this year, and the spec now says so.
3. ~~Welcome after "Switch to a new game"?~~ Decided: show Welcome again. App and spec (Screen 8) updated.
4. ~~Settings entry.~~ Decided: the gear is in the Home bar (next to History and +). History keeps its own gear; say if you'd rather remove it.

5. **Pace and the 25% rule.** I compared the target with the Home **Pace** stat (the recent pace, blended with your estimate early on). Tell me if you meant the forecast pace.
6. **"In a year" on the target screen** shows what a target *would* do (finish date with 12 months on that rate), even when your pace is too far from it for Home's forecast to use it. A bold target can therefore show an earlier finish there than on Home.
7. **Watch data: WatchConnectivity, not a CloudKit database on the watch.** The spec says the watch uses "the shared CloudKit store". That would need its own iCloud setup on the watch and sync switched on, so instead the phone stays the one store: it sends the watch its stored data, and a session finished on the watch travels to the phone (queued, saved once). iCloud sync of the phone's database is untouched. Say if you want the CloudKit route later.
8. **Apple Developer account, once you build to real devices.** The App Group `group.com.wehavesun.LongGame.shared` is in the app, the widgets and both watch targets. The watch app is `com.wehavesun.LongGame.watchkitapp` and its complications `…watchkitapp.Widgets`. I did not touch your account: with automatic signing Xcode should offer to register these when you build to a device.
9. **Two sessions in one folder.** A second Claude session (iPhone Duo) edited this folder at the same time, so some changes are mixed (see the commit messages). Using separate worktrees avoids it.

## Where the spec and a design file disagree (the spec won)

| Where | Design says | Spec says | App does |
| --- | --- | --- | --- |
| Hours per week, each year | Slider 0–30 | 0–40 | 0–40 |
| Welcome back | "Did you keep playing since then?" | "Did you practise since then?" | Spec |
| Add past hours | Typed numbers for hours and minutes | Hours 0–12, minutes in 5s | Pickers, per spec |
| Calendar Rhythm | Median of the last 8 weeks, current week counted for Steady for | 8 complete weeks plus the current week | Spec. An unfinished current week never ends a run |
| Timer sky | Ends at #6E3D74 | Navy to violet to rose | Ends in plum for contrast (4.5:1) |
| Home button while a timer runs | n/a | "Back to session" (your checklist says "Resume") | Spec |

Also: the spec's Forecast section says the Growth card "still shows the real value" of the yearly trend, but Screen 6 removes the weekly-rate card, so nothing on screen shows it any more.

## Mac app (update 28)

**Done**
- **Part 1, shared code:** target "LongGame Mac" (macOS 14+, bundle ID `com.wehavesun.LongGame`, the same as the iPhone's, which is what universal purchase needs). It compiles `Models/`, `Logic/`, `DesignSystem/`, `Features/` and the shared app files. iPhone-only code is behind `#if os(iOS)`: Live Activities (`LiveActivityManager` is a no-op stub on Mac), the Watch link (`WidgetBridge`), alternate icons (`AppIconManager` has a Mac twin in `LongGameMac/`), camera, haptics. UIKit images became `PlatformImage` (`DesignSystem/PlatformImage.swift`); iPhone-only modifiers have Mac stand-ins in `PlatformShims.swift`. The Mac test scheme runs the same `LongGameTests` (iCloud, Tip jar, Watch and store-location tests are skipped there).
- **Part 2, the window:** 1180 x 740 (minimum 900 x 600), hidden title bar, the iPad sidebar layout at Mac size (a plain sidebar, not `NavigationSplitView`: the iPad layout already did the job and the two stay identical), File/View/Session menus with the shortcuts.
- **Part 3, the menu bar:** `MenuBarExtra` in window style (`LongGameMac/MenuBarSun.swift`). The words come from `Logic/MenuBarText.swift`; the running clock is `Text(timerInterval:)`, never a counter. Settings -> Show in Dock (on by default, stored on this Mac only); off uses the accessory activation policy.
- **Part 4, one session everywhere:** `ActiveSession` is a new SwiftData model in the same store. When Save to iCloud is on, every timer change is written to it and every record that arrives from another device is turned into what this timer does (`Logic/ActiveSessionLogic.swift`, `App/ActiveSessionSyncer.swift`). The earlier start wins; the later device switches to it and shows "Started on <device>". Pause, resume and finish on either device reach the other. The Watch still talks to the iPhone through WatchConnectivity, and a change that comes from iCloud is passed on to it.
- **Images:** drop a picture (or a picture file from the Finder) on a session row or the Finish sheet's photo square (`DesignSystem/ImageDrop.swift`).
- **Dock icon:** with "App icon grows with you" on, the Dock icon is drawn for the current stage at launch and whenever the stage changes (`NSApp.applicationIconImage`).
- **Widgets:** target "LongGameMacWidgets" (the sun, and this week with the long game; no Lock Screen shapes). It builds, but it is not embedded in the Mac app yet (see below).
- **Tests:** `ActiveSessionTests` (earlier start wins, pause/resume/finish from the other device, stale records), `MenuBarTests` (menu bar text running, paused and idle, Dock default).

**Not checked, and why**
- I could not open the Mac app's window or menu bar on a screen here, so none of it has been seen running. Please run it (below) and look at the window, the menu bar sun and its popover. If the sun and the text do not show side by side in the menu bar, tell me.
- iCloud sync between a Mac and an iPhone cannot run until the steps below are done. The conflict rules are unit-tested; the sync itself has never run on two real devices.
- A session started on the Mac reaches an iPhone that is in the background only as fast as iCloud delivers it (usually seconds, sometimes longer); the Live Activity can only start while the iPhone app is open.
- A session started on a Mac that is asleep or offline has no record in iCloud until it is back online; if two sessions start in that time the earlier start still wins afterwards.
- Notifications: the same code as the iPhone (`Notifications.swift`) runs on Mac and is unit-tested, but I have not seen one arrive. macOS asks for permission on the last setup step (A gentle nudge), as on iPhone; starting a session never asks.
- Liquid Glass on macOS 26 is used through the shared button styles behind `if #available(iOS 26, macOS 26, *)`; not seen.
- Menu commands (Start session, Add past hours, the View shortcuts) open the window first if it was closed; not seen on screen.
- Accessibility: the same labels as the iPhone; the menu bar item and popover have their own labels. Keyboard: the menus carry every shortcut. I have not run VoiceOver or the Accessibility Inspector on the Mac.

## What to do in your Apple Developer account and App Store Connect for the Mac version

None of this has been done. Until you do it, the Mac app runs locally from Xcode with no iCloud, and the Mac widgets are not embedded.

1. **developer.apple.com -> Certificates, Identifiers & Profiles -> Identifiers**
   - Open the app ID `com.wehavesun.LongGame`. Under the **Mac** (macOS) platform, make sure it is enabled for both iOS and macOS (a universal app ID). If Xcode offers to register the Mac app for you when you choose your team in Signing, that does the same thing.
   - Tick **iCloud** and open Configure: choose the existing container `iCloud.com.wehavesun.LongGame` (the same one the iPhone uses). Do not make a new container.
   - Tick **App Groups** and choose `group.com.wehavesun.LongGame.shared`. On a Mac the group name for a sandboxed app is usually prefixed with your Team ID (for example `ABCDE12345.com.wehavesun.LongGame.shared`); Xcode shows the right name when you add the capability. Tell me what it says and I will change `WidgetSnapshot.groupID` for the Mac.
   - Add a second identifier for the Mac widgets, `com.wehavesun.LongGame.sunwidgets`, with the same App Group.
2. **In Xcode** (project -> target "LongGame Mac" -> Signing & Capabilities)
   - Choose your team (We Have Sun). Add **iCloud** (tick CloudKit and the same container), **App Groups** and **App Sandbox** (tick Outgoing Connections; File Access: User Selected File Read Only for the picture drop and the CSV import). Do the same for "LongGameMacWidgets" (App Sandbox and App Groups).
   - Stop here and tell me. I then turn on the `CLOUD_SYNC` flag for the Mac target, add the entitlements to `project.yml`, embed the widget extension in the Mac app, and check that it still builds. I will not touch signing before you say.
3. **CloudKit Dashboard** (icloud.developer.apple.com -> container `iCloud.com.wehavesun.LongGame`)
   - Run the Mac app (or the iPhone app) once from Xcode with iCloud on so the new `ActiveSession` record type appears in the **Development** environment.
   - Then **Deploy Schema Changes to Production**. Without this the running-session sync works in testing but not for App Store and TestFlight builds. This is the same step as for the other record types.
4. **App Store Connect**
   - Open the Long Game app record and choose to add the macOS platform (**+ next to the platform list -> macOS**). Using the same bundle ID gives you universal purchase: one purchase and one price for iPhone, iPad and Mac. The first macOS version number can match the iPhone's.
   - Fill in the Mac version page: screenshots (the Mac sizes are 1280 x 800 up to 2880 x 1800; at least one), description, keywords, and the Mac category (Productivity). The privacy answers are the same as the iPhone's.
   - The tip jar in-app purchases are shared by universal purchase; nothing to recreate.
   - Upload the Mac build from Xcode (Product -> Archive with "My Mac" as destination -> Distribute App -> App Store Connect). Mac apps are notarised automatically on upload.
5. **Signing for people outside the App Store** is not needed unless you want to hand out the Mac app yourself; say so and I will cover Developer ID and notarisation.

## How to run the Mac app from Xcode

Open `LongGame.xcodeproj`, choose the **LongGame Mac** scheme and the destination **My Mac**, press Run. Add `-demoData` under Product -> Scheme -> Edit Scheme -> Run -> Arguments for a sample Piano craft. The sun in the menu bar appears at the top right; click it for the popover. Settings (Cmd+,) has Show in Dock. Run the tests with Product -> Test on the same scheme.

## Not done or not testable here

- Live Activity and Dynamic Island: built, but the Simulator cannot show them; check on a device.
- iCloud sync between devices, Welcome back from a real iCloud game and the CloudKit zone delete: need a real iPhone signed in to iCloud (the Simulator has no iCloud account unless you sign one in). Also, before a TestFlight or App Store build, the CloudKit schema must be deployed to Production in the CloudKit Dashboard.
- The Apple Watch app and complications: no watchOS Simulator is installed here (downloading one is several GB), so they are compiled for the watch simulator SDK and checked through shared code, tests and drawn pictures, but never run. Pairing, WatchConnectivity delivery, haptics and the watch face need a real watch or the watchOS Simulator.
- Lock Screen and medium widgets on a real device, and the Edit Widget choice.
- Real notification delivery (daily, rhythm nudge, long session, milestone): scheduled in code and unit-tested, but not seen arriving.
- The 14 pt calendar squares are smaller than 44 pt by design. Each day is still a single tap target with a VoiceOver label.
- `design/About.dc.html` is still in the folder (the app has no About screen). Delete it if you do not want it.

## iPad (update 29)

**Done**
- The app is now universal (`TARGETED_DEVICE_FAMILY = 1,2`); `UIRequiresFullScreen` is removed, so Split View, Slide Over and Stage Manager work. An iPad turns freely on every screen (the iPhone is still held upright except on the timer).
- Layout is chosen from the window's real size (`Logic/WindowShape.swift`), never from the device: sidebar (regular width, wider than tall, at least 1000 pt), tall (regular width, at least 600 pt, taller than wide), the existing two-pane for in-between landscape windows, and the iPhone layouts under about 600 pt. Tests: `WindowShapeTests.swift`.
- Sidebar layout (`Features/Home/SidebarLayout.swift`, `HomeView.sidebarPage`): 260 pt sidebar, 28 pt title bar with the two capsule buttons, sun gauge and 64 pt total on the left, 340 pt card column on the right. Calendar, Growth, Your year and Settings open in the same pane. The code has no iPad-only calls except hover effects, so the Mac app can reuse it.
- Tall layout (`HomeView.tallPage`): floating tabs, 34 pt craft name, 220 pt sun, 72 pt total, two cards side by side, Meet your future self, two 56 pt buttons; content at most 760 pt wide.
- Timer: big iPad windows get the 340 pt sun, the gold 56 pt total and a 104 pt clock with 180 pt Pause/Finish; tall windows lay out like the iPhone timer and scale up 1.35 times.
- Home, the timer and sheets stay where they are while the window changes size: Home is one view that swaps layouts, and the timer and tab live in scene storage.
- Keyboard: ⌘N, Space (timer, not while the Finish sheet is up), ⌘L, ⌘1–⌘5, ⌘, through `App/LongGameCommands.swift` and the timer's own Space button, so holding ⌘ lists them.
- Pointer hover on the sidebar rows, capsules, cards and session rows. Dropping an image on a session row or the Finish sheet's photo square uses the same `PhotoProcessing.prepare` as the picker.

**Not checked, and why**
- Real landscape, Split View and Stage Manager: the iPad Simulator here runs in a windowed mode that won't rotate from code, so I checked the sidebar and tall layouts by laying the app out at 1194 × 834 and at the portrait size (`-debug.windowSize 1194x834`, debug builds only). Please try the real thing with the steps below.
- Pointer scrubbing on Growth uses the chart's own `chartXSelection`, which follows a pointer as well as a finger; not tried with a real pointer. Scribble: the note is a plain `TextField` with nothing blocking it; not tried with a real Pencil.
- Widgets: `SunWidgets.swift` offers small, medium and the Lock Screen sizes; iPad Home Screen also offers large and extra large, which I did not add. Live Activity: unchanged; it shows where iPadOS supports it.
- Tests: all 484 pass on iPhone 16. On the iPad Simulator the four `TipPurchaseTests` (App Store test sandbox) fail some runs and pass others, with different failures each time; nothing else fails.
- Changing the window size from the sidebar layout to another keeps the Play view (Today, This week, The long game) but not Calendar, Growth, Your year or Settings: those fall back to the Home tab.
- Settings is not a button in the tall layout (the spec lists only History and +); reach it from History's gear or ⌘,.
- App Store screenshots for iPad (13-inch, 12.9-inch) will be needed; nothing else in your Apple account.

## How to try the iPad layouts in the Simulator

Run the LongGame scheme on an iPad Pro 11-inch with `-demoData`.
- **Portrait (tall):** the default. Floating tabs on top, big sun, two cards, two buttons at the bottom.
- **Landscape (sidebar):** Simulator menu → Device → Rotate Left (⌘←). The sidebar appears.
- **Split View:** in the Simulator, open Long Game, drag up from the bottom edge for the Dock, press and hold another app's icon and drop it at the right or left edge. Drag the divider: half and a third are the iPhone layout, two thirds is the two-pane layout.
- **Slide Over:** the same, but drop the second app in the middle of the screen.
- **Stage Manager:** Control Centre (swipe down from the top right) → the Stage Manager button. Then drag the window's corner handle to resize: wider than about 1000 pt gives the sidebar, narrow gives the iPhone layout.
- **Keyboard:** press ⌘ to see the shortcuts (the Simulator's hardware keyboard must be on: I/O → Keyboard → Connect Hardware Keyboard). Space pauses the timer.
- **Pointer, drag and drop:** hover with the Mac mouse over rows; drag a picture from Photos (in Split View) onto a session row on Today, or onto the photo square in the Finish sheet.
- **Debug aid:** a debug build also accepts `-debug.windowSize 1194x834` to lay the app out at any size, shrunk to fit.

## Launch screen and opening sunrise (update 30)

- **Launch screen:** `LongGame/App/LaunchScreen.storyboard` (kept out of `Resources/` because the Mac target shares that folder). Vector PDFs and two named colours are in the asset catalogue; `Tools/MakeLaunchAssets.swift` redraws the PDFs. The sea strip is 1440 pt wide, centred, with a solid fill below it, so it spans every iPhone and iPad in both orientations.
- **Opening sunrise:** `Features/Launch/OpeningSunriseView.swift` plays over `AppRoot` on a cold start. The decision is the pure `openingStyle(...)` and the timings are `OpeningTimeline`, both in `Logic/OpeningSunrise.swift` with tests in `OpeningSunriseTests.swift`. Its first frame is the night frame, drawn before anything is decided; nothing waits for SwiftData or iCloud.
- **Sleeping face:** `SunView` has one extra face, `.asleep`, with exactly the launch screen's lines (the existing `.sleepy` has drooping lids, which would not match the still image).
- **Glide:** Home's `GaugeHero` reports where its sun sits on Today's arc (`OpeningCenter.sunTarget`) and the opening sun glides there by position, driven by the same timeline, instead of `matchedGeometryEffect` (which would need a shared namespace through Home).
- **Skipped when opened from:** a link, widget or Live Activity (`onOpenURL`) and a notification tap (the app delegate now answers notification taps with no other change in behaviour).
- **Dark mode:** the app is still forced light, so dark mode plays the sunrise up to dusk and cross-fades into the (light) Home. Home in dark does not exist yet.
- **Known gaps:** the opening is hidden from VoiceOver and a screen-changed notification is posted when it ends, so focus restarts at Home's top, but this has not been tried with VoiceOver on a device. Not hand-checked: landscape, the Mac window, and a notification cold start. The sun is not clipped at Home's waterline for the last frame of the glide.

## How to check the main flows in the Simulator

Run with `-demoData` for sample data.

- **Today's stretch (update 26):** Home opens on Today. The stretch is your weekly pace ÷ 7, the same every day (12 h a week gives "of today's 1 h 45"). Change the pace on This week → the target row and come back. Add past hours (or run a short session) for today: the sun climbs; once the stretch is covered the arc turns gold and it says "You reached the moon."
- **Today's sessions:** on Today, under "45 m to the moon", add a few sessions for today with Add past hours (with and without a note, one with a photo). Each shows as a row with its time range and duration. Tap a row to edit it. Start a timer and go back to Home: a "Now · 12 m" row with a pulsing dot comes first. With no sessions today the section is hidden. Largest text: Settings app → Accessibility → Display & Text Size → Larger Text.
- **No 40 h cap:** in onboarding step 3, the Hours steppers go up to 168; tap the number and type 200: it becomes 168. Your pace for the year also stops at 168 (in half hours).
- **Finish line at the chosen pace:** History → Growth. Dashed orange line "Your pace" ends at the small sun; dotted grey "Recent pace" is below it. The headline says "At your chosen pace, you'll finish around …" and the line under it gives the recent pace. Move the What-if slider: only the orange line and the date move. Tap the chart for full screen: the lines draw in one after another.
- **The sun giggles:** tap the sun on Home (any tab), on an intro page or in 'Meet your future self'. Tap it five times quickly for the big laugh with the spinning rays; for the next 3 seconds taps only get a wink. On the Timer a tap only winks. Settings -> Giggle sound turns the laugh off. The Simulator plays the sound through your Mac (keep the volume up); the Ring/Silent switch and the haptics need a real iPhone.
- **Scrub the forecast:** Run with `-demoData`, open History (calendar icon), Growth, tap the chart or the small expand button. Drag a finger along the line; the hint disappears for good after the first drag. The Simulator has no haptics, so the taps need a real iPhone.
- **Compare the two looks (Liquid Glass):** run the LongGame scheme on an iOS 26 or later Simulator for the glass look, and on an iOS 18 Simulator (or any version before 26) for the flat look. In Xcode, open `GlassPreviews.swift` and its canvas: each preview shows glass on the left and the old flat look on the right.
- **Your year card:** Settings -> Debug only -> 'Fill a sample year'; back on Home go to History (calendar icon) -> Growth, scroll to the bottom row 'Your 2026'. Try the three looks and the Show hours switch, long-press a tile on Photos, then Share (Save Image, Messages). 'Remove the sample year' undoes it.
- **Note and photo:** Start a session, Finish: the dashed square and the note field sit above Save; pick a photo from the library, Save. History: the day shows a white dot, the day card a 56 pt thumbnail; tap it for the viewer. Tap the row for the editor.
- **Home:** three tabs. This week: the sun at this week's height on the scale, day bars (tap one), the target row. The long game: total, three stats, Meet your future self.
- **Your pace for the year:** the target row on This week (or step 4 of onboarding). Settings → Debug only → "Year of pace ends in 10 days" / "ended yesterday" shows the reminder and the new-year sheet.
- **Widgets:** long-press the Home Screen → Edit → Add Widget → Long Game. Save a session and the widget redraws.
- **Apple Watch:** open `LongGame.xcodeproj`, run the LongGame scheme on an iPhone paired with a watch (or the watchOS Simulator), then the LongGameWatch scheme target on the watch.
- **Settings:** the gear at the top right of Home (or History → gear). Home's top bar has no + button any more (update 31): the phone header has History and Settings; the tall iPad page has History and Settings too.
- **Switch to a new game (update 31):** Home → gear → Settings → the practice card, under Archived crafts. It opens the One craft sheet (Keep playing / Switch to a new game with the confirmation). On iPad and Mac it is the same row in the sidebar's Settings. VoiceOver reads "Switch to a new game, button". Built and all tests pass on the iPhone and Mac schemes; not tried by hand in the Simulator yet.
- **Hour steppers (− and +):** Onboarding: Get started → pick a craft → pick a start year → step 3 has one stepper row per year (tap − or +, hold for 0.4 s to repeat, tap the number to type it; changing a year shows "Use N h for the years after YYYY"). Continue gives Your pace for the year, a big stepper in half hours with quick picks. Later: Home → This week → the target row. In Settings, Your estimates uses the same rows. The Simulator has no haptics. Previews of both components (default, AX5, flat look, night sky) are at the bottom of `HoursStepper.swift`. VoiceOver: swipe up/down on a stepper to change it. Growth's "What if I practise more?" is still a slider on purpose.
- **New onboarding (update 21):** delete the app from the Simulator (long-press → Remove App), run it again: Welcome → three intro pages → 1 game → 2 year → 3 hours → 4 weekly pace → 5 Keep your game safe → Start playing.
- **iCloud switch:** step 5 and Settings → iCloud. On a real iPhone signed in to iCloud the switch is on and you can turn it off and on; the status line shows Syncing… then Up to date. With no iCloud account (the Simulator by default) the switch is off and disabled.
- **Welcome back from iCloud:** with iCloud saving on and some hours saved, delete the app and install it again on the same Apple Account: after Welcome appears, "Welcome back · We found your game in iCloud" replaces it within 3 seconds.
- **Welcome back (after a break):** Settings → Debug only → set the days with the stepper (7–27 gives one − / + row per week, 28+ gives one big stepper for the average) → "Show Welcome back on Home". It takes you back to Home with the sheet open.
- **Hour bounce:** Settings → Debug only → "Jump total to just under a whole hour" → Start session. About 20 seconds later the sun bounces and a ring of sparkles shimmers.
- **Milestone notification:** same jump, but choose a total just under a milestone first (for example edit estimates in Settings → Your estimates so the total is near 100, 500, 1,000…), allow notifications, start a session and lock the phone.
- **Reduce Motion:** Settings app → Accessibility → Motion → Reduce Motion, then save a session.
- **Largest text:** Settings app → Accessibility → Display & Text Size → Larger Text.
- **Opening sunrise (update 30):** full version: Settings off, light mode, delete nothing; stop the app in Xcode and run it again (or Settings → Debug only → Play opening sunrise). Short version: turn Reduce Motion on (Settings app → Accessibility → Motion) and relaunch. A running session plays the full sunrise. Dark version: Simulator → Features → Toggle Appearance, then run again: it plays the same full sunrise (update 32 removed the dusk stop). Tap anywhere to skip it. Launch-screen cache: delete the app, or run `xcrun simctl erase all` with the Simulator closed.

## We Have Sun redesign (update 32)

All 13 parts are built on branch `redesign`. Built and tested on the iPhone, Watch, Widgets and Mac schemes; the only failing tests are the 4 StoreKit ones in `TipPurchaseTests`, which fail the same way before the redesign (they need the App Store test sandbox).

- **Launch animation:** Settings → Debug only → "Play opening sunrise", or stop the app in Xcode and run it again with Reduce Motion off. The sun glides into its place on Home. Reduce Motion plays the short version; tap to skip. Launch-screen cache: delete the app, or `xcrun simctl erase all` with the Simulator closed.
- **Timer sunrise:** Home → Start session. The sky follows TODAY's stretch: the first session starts in the dark, a later one picks up where the day left off, and once the stretch is covered the sun stays up. Pause sinks the sun and quiets the sky. To see the stages quickly use Settings → Debug only (the day-head setting) or run with env `LG_TIMER_PROGRESS=0.5`.
- **Session picture:** add any session (Add past hours). In Today's sessions, History and the edit form it has a picture drawn from the session (daypart, length, how far up the sun was). Tap the square in the edit form to open it large; Replace with a photo or Remove picture. Removing leaves a clock tile in Today's sessions and nothing in History.
- **Your photos screen:** Settings → iCloud & storage → Your photos. Needs real photos on sessions; delete-by-year is the red button on each year card and opens the action sheet. Default pictures → Clear empties only the drawn-picture cache.
- **Year cards:** a year nobody opened shows a random selection; after that the most viewed (a photo counts as viewed after 1 s on screen, once an hour). Long-press a tile to pin one.
- **Apple Watch:** run the LongGameWatch scheme. The session screen is the same sunrise (night → dawn → day by today's progress) with the clock, today's total line, a progress bar, Pause and Finish. Always On (wrist down in the Simulator: Features → Toggle Always On): sleepy sun, dimmed sky, buttons hidden, minutes only, once a minute. Reduce Motion: the sun moves in whole minutes. A longer haptic when the sun is fully up (real watch only). Not looked at on a watch Simulator by hand yet: the layout was only built and unit-tested.
- **Widgets and Live Activity:** new sky and land, sea in front of the sun, no animation. The Live Activity has the night land along its bottom edge. Not checked by hand on the Home Screen.
- **App icon:** same 11 stages in the new night-sky style, plus Dark and Tinted. Regenerate with `swift Tools/MakeIcon.swift LongGame/Resources/Assets.xcassets`. The icon set has to go up with the next build in App Store Connect (needs your Apple account; nothing was uploaded).
- **Not verified by hand yet:** Dynamic Type at the smallest and largest sizes on every changed screen, iPad and wide layouts, real photos on the year card, the Watch screens on a Simulator.

## Saved moment on the new sunrise (update 33)

- **See it:** run the LongGame scheme with `-demoData`, Begin a session, let it run for more than a minute (shorter ones can't be saved), Finish, Save. The sky, sea and text colours are what the Timer would show with the session counted, the sun jumps once with the burst, and "Saved", "+N m · today …" and the accent line fade in under the sea. Before the stretch is covered it says "N m left of today's stretch"; to see "Today's stretch covered." save a session that takes today past its stretch (Add past hours first so that today is nearly covered, then run a short timer or run a long one). Reduce Motion (Settings app → Accessibility → Motion) gives a plain fade.
- **Previews:** `TimerView.swift` has Saved previews at p 0.2, 0.62 and 1 and with Reduce Motion.
- **Removed:** `TimerSky.swift`. The old violet colours (0x3A2F6B, 0x5E3A72, 0x7B4378, 0x5A3B72, 0x2C3466, 0x6E3D74) are still in `Colors.swift` (`welcomeSky` 0x2C3466 and the dusk trio of `opening*` colours, 0x2A2F6B / 0x6E3D74) and in the `GlassPreviews.swift` preview background (0x3A2F6B). Nothing outside the Timer was changed; they may be dead code after the redesign, so say if you want them removed.
- **Not verified by hand:** the Saved moment was built, unit-tested (progress and the covered line) and read through, but not watched in the Simulator, which was too slow to wait out a 1-minute session reliably.

## Full-screen Growth chart was slow (found while doing update 33)

Years of daily sessions gave thousands of chart points (2,900 for 8 years), drawn as thousands of separate marks and redrawn on every frame of the draw-in, so opening it looked frozen. The chart now gets at most 180 points (`GrowthSeries.thinned`, first and last kept); the forecast and milestone logic still use the full history. Not timed on a device.


## Screen-by-screen check against `design/redesign/` (10 November 2026)

Every phone screen was opened in the Simulator (iPhone 17, iOS 27, so with the Liquid Glass controls) and compared with its board. Changed to match:

- **Shared:** cards have the soft shadow; the setup step bar is gold (22 × 4); "by We Have Sun" sits under the main button on the intro pages and steps 1–5; steps 2–4, Add past hours, catch-up and the full-screen chart have the peach wash; round − / + buttons are white with a soft shadow before iOS 26.
- **Welcome:** the tagline breaks after "App Store.".
- **Intro pages:** dots (18 / 6 pt) directly under the words; Skip in semibold.
- **1 · Your game:** Back button (to the intro), no sun in the corner, "What’s your game?", tighter pills (6 pt gaps), 12 pt group labels in the muted colour.
- **2 · Start year:** no card, the 68 pt year on the wash.
- **3 · Each year:** the card is as tall as its rows, the score sits right under it.
- **3b · Weekly pace:** the small scene (sun, dotted road, moon) and "Each day, a stretch from the sea to the moon."
- **3c · Keep your game safe / Welcome back (iCloud):** the new sky, dunes and sea instead of the old wavy sea; outlined blue cloud.
- **Home:** the button always says Begin; the long game stats are label over figure with hairlines and an ember finish line; "Meet your future self · Who you’re playing for" with its sun; the year row comes first; This week's day bars are gold in dashed outlines.
- **Meet your future self:** the track as on the board (today's dot at the start, labels right under it).
- **Finish sheet:** rebuilt: scene with the celebrating sun, − 42 m +, "this session", photo and note, Save, Discard.
- **Add past hours / Edit session:** rebuilt: Cancel, 76 pt time with the day under it, steppers for hours and minutes.
- **History:** small centred title; the calendar card without its "Last 12 months" line, M / W / F letters; stats as a hairline row above the day card; the day card shows "Evening · 1 h 15" with the note.
- **Growth:** the headline above the card (34 pt), gold area under the past line, thinner lines in the board's colours, no numbers on the hours axis, What-if without a card, Your year as a plain row.
- **Growth, full screen:** peach wash, key under the chart, 34 pt headline, ember milestone line.
- **Settings:** small centred title; "Free, with no ads. Tips keep it that way."
- **One craft, Welcome back after a break, Catch up (both), Tip jar, Thank you:** the scene on top and the boards' copy and sizes.
- Dates read "Thursday 5 November" (no comma).

Left as they are, on purpose:

- **No + in Home's header** (the boards still show it; update 31 removed it).
- **See-through dunes by day** (the boards' dunes are solid, but then they hide the low sun on the empty day).
- **Settings rows** (Week starts on, Rhythm nudge, estimates, export…) follow the spec, not the board's shorter list.
- **Add past hours keeps the photo square**, which the board leaves out.
- **Scale labels** on This week and The long game show every tick (the boards label only the ends and the middle).
- **Straight apostrophes** in older copy ("today's") were not all changed to curly ones.
- **The moon on Welcome** sits under the status bar's icons on phones with a Dynamic Island, as it does on the board.

Second pass, opened by hand in the simulator (10 November 2026): Welcome, the three intro pages, steps 1–5, Meet your future self, the three catch-up sheets, One craft, the full-screen Growth chart and the Sunrise, Evening and Photos year cards. All match their boards. Fixed on the way:

- **Full-screen Growth chart did not open.** The tap was registered but the chart never appeared; the Growth tab now reads its open flag, which brings it back.
- **Catch up, average step:** the quick-pick chips are centred.
- **Year cards:** the total reads "3,333 h" with a comma on every device (some regions wrote "3 333"); "Show hours" sits straight on the page.

- **Weekly pace:** the small sun rests on the left dune's ridge, in full view, and the dotted road starts from it. The board places it lower, where the dune would hide it; Natalia chose to show it.

Still not opened by hand: Welcome back (iCloud; needs an iCloud copy), Thank you (needs a tip through Xcode's StoreKit test), the photo viewer, Your photos, iPad, Mac, Watch, widgets and the Live Activity.

Tests: all pass except the 4 StoreKit ones in `TipPurchaseTests`, as before.

## Update 34: a transparent glass top bar on the phone's Home (10 November 2026)

| What | State | Where | Notes |
|---|---|---|---|
| One continuous sky from the top of the screen to the sea on every tab | ✅ | `GaugeHero` (`extendsSky`), `HomeView.columnPage` | Day sky and glow on Today and This week, dawn on the empty day and The long game. `SunriseHero` draws no sky of its own there. Seen on the iPhone 17 Simulator (iOS 27.2): no line, band or colour change on any tab |
| No warm wash behind the phone's bar | ✅ | `HomeView.columnPage` | Plain background under the page; iPad, Duo open and Mac keep the wash |
| Transparent bar, no scroll edge effect | ✅ | `lgTopBar(transparent:)` | iOS 26: `safeAreaBar` with `scrollEdgeEffectHidden(true, for: .top)`. Before: `safeAreaInset` on `Color.clear`. Other screens keep their bar |
| Glass controls | ✅ | `HomeView.headerButtons`, `LGSegmentedControl` (`lgOverSky`) | The two circles share a `GlassEffectContainer`; the track is tinted with `segmentTrack` at 35% on the day sky. Flat look: `segmentTrack` 85% over `.ultraThinMaterial` |
| Title fades after the hero has scrolled away | ✅ | `HomeView` (`titleOpacity`) | Over 24 pt; never with Reduce Transparency. Seen at the largest text size, where the page is long enough |

Different from the prompt, on purpose:

- **The craft name and tabs are white on the empty day**, not navy. The empty day's dark dawn sky now runs behind the bar, and navy on it could not be read.

Worth a look by Natalia:

- **Scrolling before the hero is gone.** The hero slides under the transparent bar as asked, so for a moment the scale, its pill and the sun sit behind the craft name and the clock. The title only fades once the whole hero has passed.
- **The clock and battery stay dark** on the dawn sky (the empty day and The long game), as they already did on The long game.

Not seen: the iOS 17–25 look (only the iOS 27.2 runtime is installed here), Reduce Transparency, the smallest text size, iPad, Duo open and Mac (their code paths are untouched).

Tests: all 609 pass on the iPhone 17 Simulator.

## Launch screen on the Launch board (10 November 2026)

Natalia's phone showed a bare yellow half-disc. The board's sleeping sun has more, and the launch screen and the app's first frame now both draw it:

- all 12 rays, faint (22%), lighting up as the sun rises;
- the soft gold halo behind the sun;
- the blue-grey "z" at its top right;
- the board's sleepy face (under the water, as on the board);
- the sun's centre exactly on the shoreline (it was 6 pt lower).

The still sun is now a 2x/3x bitmap like the sky, from `Tools/MakeLaunchAssets.swift`. Checked on the iPhone 18 Pro Simulator: the launch picture and the app's first frame match, and the sunrise goes on to Home.

Also fixed: Update 34's title fade kept its measurements in Home's own state, so every measurement made all of Home work itself out again. They now live in a small `BarFade` object that only the title reads.

Not fixed here: on the iPhone 17 Simulator the app sometimes stays on the night frame at full CPU. Another session is fixing that in `AppRoot` (Home's sun position making Home rebuild). Tests: all pass except the 4 StoreKit ones in `TipPurchaseTests`, as before.

## Updates 35 and 36: direct words on Today, a natural sample year, the year card's shapes (11 November 2026)

| Requirement | Status | Where | Note |
| --- | --- | --- | --- |
| Line under Today's number: "40 m to go" / "Done for today" / "25 m extra today" | ✅ | `StretchText.quietLine`, `TodayQuietLine` | Less than a full minute over is still "Done for today"; extra is whole minutes |
| Same words on the iPad Today card and the Mac menu bar | ✅ | `StretchText.cardLine`, `MenuBarText.todayLine` / `idleCaption` | Mac covered: "· done" or "· 25 m extra" |
| VoiceOver drops the moon | ✅ | `SunSpeech.today`, `StretchText.description` | Weekly target explainer ("from the sea to the moon") unchanged, as asked |
| Old moon strings out of the String Catalog, new ones in | ✅ | `Localizable.xcstrings` | |
| Seeded sample year (SplitMix64, weekly energy, breaks, weekends, 1 in 7 photos) | ✅ | `SampleYear`, `SeededRandom` in `Logic/Practice.swift`; Settings → Fill a sample year; `YearSummary.sample()` | Lives in an existing file because XcodeGen isn't installed here, so no new files could be added to the project |
| Year card strip uses the calendar's shapes; rest is a small dot (#C5D0EC / #3D4D93) | ✅ | `YearStrip` in `Features/Year/YearCardView.swift` | Shape size stays pitch × 0.86. Checked the 1080 px Sunrise and Evening PNGs: dots, circles and squares are clear. New preview "Strip · Sunrise and Evening" |
| Tests | ✅ | `TodayStretchTests`, `MenuBarTests`, `SunWordsTests`, `YearSummaryTests` (`SampleYearTests`) | All 628 pass on the iPhone 18 Pro Simulator (no iPhone 16 Simulator is installed). Mac app builds |

Not checked: the new wording on a real iPhone or Mac, and real VoiceOver speech.

## Update 37: natural stars (11 November 2026)

| Requirement | Status | Where | Note |
| --- | --- | --- | --- |
| Star rule as a pure function (seed, area, count, Milky Way band, thinning, four classes) | ✅ | `Logic/StarField.swift` (`StarField.stars`, `StarClass`, `Mulberry32`) | Checked against the board's own JavaScript (run with macOS's JavaScript engine): 319 stars over four sky sizes, identical to 6 decimals |
| SkyView draws it on every screen, then the moon; × 1 night, × 0.45 dawn, 0 day | ✅ | `drawStars` in `DesignSystem/Scene.swift` | One path per class. Stars are cached per size, so skies redrawn every frame (Timer, opening sunrise) don't work them out again |
| Launch bitmap uses the same stars | ✅ | `launchStars` in `Tools/MakeLaunchAssets.swift` (a copy, so the script runs on its own), `LaunchNightSky@2x/@3x.png` regenerated | Drawn for a 390 × 844 screen with the horizon at 60%, the size of the opening sunrise's SkyView on that phone. The copy was checked against the board too. The land PDF only changed its date, so it was left as it was |
| App icon and session pictures keep their own stars | ✅ | unchanged | |
| Tests | ✅ | `LongGameTests/StarFieldTests.swift` | Same size → same stars; pinned seed and first star; different sizes differ; nothing below `top`; class shares within 2% of 62/26/9/3 over ~20,000 stars; fewer stars in the bottom fifth than the top fifth |
| Previews | ✅ | "Stars · night and dawn at phone, widget and Watch sizes" in `Scene.swift` | Phone 390 × 844, small and medium widget, Watch 184 × 224 |

All 638 tests pass on the iPhone 17 Simulator (no iPhone 16 Simulator is installed). The Watch app builds with the iPhone app. The two new files were added to `project.pbxproj` by hand, as XcodeGen isn't installed.

Mac tests (follow-up the same day): `YearCardRenderTests.theCardIgnoresTheSystemAppearance` failed its "rendering is repeatable" check, with or without the new stars. Two renders of the same card differed in about 2,000 sky pixels by at most 1 step in 255: the Mac dithers gradients (a little random noise against banding), so no two renders are byte-identical. The card is fine; the test now compares pixels with a tolerance of 2 in 255. All 606 Mac tests and 638 iPhone tests pass.

Launch picture size (follow-up the same day): the launch sky is now drawn for a 402 × 874 phone (iPhone 17, iPhone 18 Pro) instead of the board's 390 × 844, so on those phones its stars are the opening sunrise's own. Checked by rendering the app's `SkyView(tone: .night, horizon: 0.6)` at 402 × 874 and comparing it with `LaunchNightSky@3x.png` (1206 × 1573 px): every star pixel matches, the average difference is 1 in 255 (gradient dithering), and only 427 of 1.9 million pixels differ by more than 12, all at star edges (the two renderers smooth edges a little differently). The same check found the launch picture's last colour stop above the horizon at 1.8% of the screen instead of the board's 3%; fixed in the tool. Other phone sizes stretch the picture to fit, as before, and their stars differ a little from the first animated frame's.

Seeing the new launch picture in the Simulator: iOS keeps a snapshot of the launch screen per app, and an older build on a Simulator keeps the old picture. Running the app again from Xcode (or deleting the app from the Simulator) brings the new one. On 11 November the new build was installed on the booted iPhone 17 and iPhone 18 Pro and their launch snapshots (`Library/SplashBoard` in the app's data folder) were cleared; the app's own data was kept.


## Update 41: no "Your usual" on Catch up (11 November 2026)

| Requirement | Status | Where | Note |
| --- | --- | --- | --- |
| The average step's quick picks are 0, 5 and 10 | ✅ | `CatchUpSheet.averagePicks` in `Features/CatchUp/CatchUpSheet.swift` | "Your usual · N" removed; comment updated |
| The stepper still starts on the current pace | ✅ | unchanged, `CatchUp.defaultHours(pace:)` | |
| "Your usual · %lld" removed from the String Catalog | ✅ | `Resources/Localizable.xcstrings` | Nothing else used it |
| Tests and previews | ✅ | | None counted the quick picks, so none needed changing |
| `docs/SPEC.md` section 9 | ✅ | | Quick picks 0, 5, 10 |

## Update 39: a slower opening sunrise (11 November 2026)

| Requirement | Status | Where | Note |
| --- | --- | --- | --- |
| `sunrise = 1.1`, `glideStart = 1.4`, `total = 2.2` | ✅ | `OpeningTimeline` in `Logic/OpeningSunrise.swift` | Night still held for `OpeningCenter.lead` (0.4 s), unchanged |
| Wake, eyes and fade follow from `boardTime(_:)` | ✅ | same | Wake 0.55–0.917 s, eyes open 1.1–1.175 s, close 1.325–1.4 s, Home from 1.629 s: the table's values to two decimals |
| Same curves; short version still 0.3 s; tap skips; safety timer follows `total` | ✅ | unchanged code | Nothing in `OpeningSunriseView` or `AppRoot` had a time of its own |
| Comments and spec section 21 | ✅ | `OpeningSunrise.swift`, `docs/SPEC.md` | "The whole opening takes about 2 seconds, and a tap skips it." Design note updated in `design/redesign/canvas.json` |
| Tests | ✅ | `LongGameTests/OpeningSunriseTests.swift` | Night frame at 0; awake by 0.92 s; eyes open at 1.2 s, closed at 1.4 s; 2.2 s nothing left. At 1.8 s the glide is halfway in time; the sun's curve has then covered about 73% of the way (it lands soft), and the test says so |

All 646 tests pass on the iPhone 17 Simulator (no iPhone 16 Simulator is installed). One earlier run on the iPhone 18 Pro was stopped by the Simulator before any test started ("Test crashed with signal kill while preparing to run tests"); the run before that passed there too.

Checked on the iPhone 17 Simulator with a cold start from a fresh install: the launch picture and the app's first night frame look the same, the sun rises and wakes, and the opening ends on Home. Not checked on a real iPhone.

## Update 43: quicker logging — Undo, forgot to stop, controls, Watch add (14 November 2026)

| Requirement | Status | Where | Note |
| --- | --- | --- | --- |
| Undo in Home's "added" toast after the timer, Add past hours and Catch up | ✅ | `toastView`, `showToast`, `undoLastSave` in `Features/Home/HomeView.swift`; `Logic/UndoSave.swift` | Home remembers the session ids it has seen; a save's new ones are what Undo deletes (one session, or all of Catch up's), photo and note with them. "Removed." for 2 s |
| 6 seconds; with VoiceOver until focus moves away; "40 minutes added. Undo, button." | ✅ | same | Focus moves to the toast; leaving it hides the toast. After the timer the 6 s start once the save burst has gone |
| No Undo after a milestone | ✅ | `checkMilestones` now says whether a celebration is coming | |
| Usual session (median of the last 20 timer sessions, at least 5) | ✅ | `Logic/UsualSession.swift` | Manual and catch-up sessions ignored |
| "A long one" card in the Finish sheet (≥ 2 × usual and > 90 min), Keep / Use | ✅ | `LongSessionCard` in `Features/Timer/FinishSheet.swift` | Keep selected by default; the stepper still works after Use. The Keep label uses the sheet's own length format ("Keep 3 h 12 m") so it matches the big number above it |
| `BeginSessionIntent` (Live Activity intent), `PauseResumeSessionIntent` | ✅ | `Shared/SessionIntents.swift` (was `StartPlaying.swift`) | All changes go through `TimerStore.shared`; the Live Activity's pause button now uses `PauseResumeSessionIntent` (the old `ToggleTimerIntent` is gone). The widget extension's copy is compiled with `WIDGET_EXTENSION` and writes the timestamps directly, in case iOS ever runs it there |
| Control (iOS 18+): idle Begin, playing craft + clock in gold, tap pauses / resumes | ✅ | `LongGameWidgets/SessionControl.swift`, `Shared/SessionControlIntent.swift` | Replaces the earlier "Start playing" button control. The timer's timestamps moved to the App Group's defaults (moved across once on first launch) so the control can read them |
| Shortcuts: "Begin a session", "Pause session" and the three phrases | ✅ | `App/AppShortcuts.swift` | "Start playing \(craft)" kept as a third shortcut |
| No craft → open the app | ⚠️ | `openAppInstead()` | iOS 26 and later continue in the app. iOS 17 to 25 can't do that from a background intent, so Siri says "Open Long Game to choose your craft, then try again." |
| No permission prompt | ✅ | `TimerStore.begin` | |
| Tests for begin / already running / pause / resume | ✅ | `TimerCommandTests` in `LongGameTests/QuickerLoggingTests.swift` | Also through `TimerStore` itself |
| Watch Add time: Crown in 5-min steps (5 m–8 h), picks, Add names the amount, haptics | ✅ | `LongGameWatch/WatchAddTimeView.swift`, `Logic/WatchAddTime.swift` | |
| Saved as manual for today, same queue, own id; Undo for 6 s | ✅ | `WatchStore.addTime` / `undoAdd`, `FinishedSession.isManual`, `WatchBridge.remove` | Undo cancels the transfer if it hasn't left yet and asks the phone to delete the session if it has |
| 12-hour daily limit | ⚠️ | `WatchAddTime.maxDaySeconds` | Done as asked (12 h on the Watch). Note the phone's own limit is 24 h a day (`SessionRules.maxDaySeconds`); a single Add past hours entry is capped at 12 h. Say if the Watch should use 24 h too |
| String Catalogs, spec | ✅ | all four catalogs; `docs/SPEC.md` Home, Timer, "Controls and shortcuts", Apple Watch | |

The project is now regenerated with XcodeGen 2.46.0 (installed from its GitHub release in `~/.local/xcodegen`, run as `~/.local/bin/xcodegen generate`).

Not checked: the Control and the Action Button on a real iPhone, Siri's spoken phrases, the Watch screens on a Watch Simulator (no watchOS Simulator runtime is installed; the Watch app builds).

## Update 44: feeling progress — look-back, anniversaries, last week's bars, a kinder return, haptics (14 November 2026)

| Requirement | Status | Where | Note |
| --- | --- | --- | --- |
| Weekly look-back: when, once per week, never in the first week, waits for sheets and a running session | ✅ | `WeekLookBack.shouldShow`, `checkLookBack` in `Features/Home/HomeView.swift`, `AppSettings.lastLookBackWeek` | "Never on the very first week" is read as: not in the week of onboarding, so past hours added during setup don't open it on the first day |
| The sheet, top to bottom | ✅ | `Features/Home/WeekLookBackSheet.swift` | Checked by rendering it at 390 pt against the board. "Change my pace" opens Your weekly pace as its own sheet |
| Numbers from pure functions, with tests | ✅ | `Logic/WeekLookBack.swift`, `WeekLookBackTests` | Boundaries (Monday and Sunday starts), longest day and ties, days played, part of the day and ties, comparison only when up, the moment, once per week, the spoken bars |
| "Mostly": the session pictures' hours | ✅ | `WeekLookBack.Part` | The pictures have five parts (night, morning, midday, afternoon, evening); the figure has four words, so midday is split at noon. Say if midday should count wholly as afternoon |
| Anniversaries: kinds, one a day, priority, no sheet/sound/haptic/notification | ✅ | `Logic/Anniversaries.swift`, pill in `HomeView.number` | "Since you started" counts from the first session *logged in the app* (`createdAt`), so hours added for past years don't move it. Session counts use the order sessions were logged |
| Celebrate face on the first open that day | ✅ | `anniversaryFace` in `HomeView` | Four seconds |
| Tests for each kind, priority, leap years | ✅ | `AnniversaryTests` | |
| Last week's faint bars, key, hidden in the first week and after an empty week, VoiceOver | ✅ | `DayBarsRow`, `WeekBars.lastWeek` | Phone and the iPad/Duo cards |
| A kinder return | ✅ | `CatchUpSheet` | The gap rule and the adding steps are unchanged; the last-session sentence is now at the top of the adding step |
| Haptics: the list of what played before | ✅ | | iPhone: stepper selection + rigid at the limit; giggle; milestone celebration success (never actually fired: its trigger never changed); timer save success; stretch covered success; ray light impact; full hour success; total passing a whole hour light impact; tip thanks success (also never fired); Growth scrub selection + light impact on a milestone. Watch: ray click, full hour success, stretch covered notification, Add time clicks and success |
| One `Haptics` helper, the table, strongest wins, Watch mapping | ✅ | `DesignSystem/Haptics.swift`, `Logic/HapticPlan.swift` | Moments arriving within 0.04 s are merged. The tip thank-you and the total passing a whole hour weren't in the table: they use softTap. The stepper's limit bump is now nothing (like an error) |
| Watch plays on the wrist when the iPhone is locked | ⚠️ | | The Watch plays its own patterns while its timer or Add time is on screen. It can't be woken to play a haptic for something that happens on the phone without a notification, which the prompt rules out |
| Tests for the patterns and strongest-wins | ✅ | `HapticPlanTests` | |
| Debug | ✅ | Settings → Debug | "Show the weekly look-back", "Fake an anniversary on Home", and the existing "Show Welcome back on Home" |

All 691 tests pass on the iPhone 18 Pro Simulator.

## Update 46: Write to us, in Settings (14 November 2026)

| Requirement | Status | Where | Note |
| --- | --- | --- | --- |
| Help group with the Write to us row, last before the footer | ✅ | `helpCard` in `Features/Settings/SettingsView.swift`, `Features/Settings/WriteToUsRow.swift` | Update 42 (the shorter Settings) hasn't been done yet, so Help sits after the current cards; it moves with them when 42 is done |
| `Support.email` constant | ✅ | `Logic/WriteToUs.swift` | |
| Mail sheet → `mailto:` → copy, behind a protocol | ✅ | `WriteToUs.route`, `MailEnvironment`, `SystemMail` | `mailto:` is tried by opening it (iOS answers false when no app takes it), so no extra Info.plist entry is needed |
| Footer line with the real version, build, system and device | ✅ | `WriteToUs.footerLine`, `SystemMail.footer` | The device is the model code ("iPhone17,3"), not the marketing name ("iPhone 16"): the code is exact and needs no table to keep up to date. Say if you'd rather have names |
| Mac: `mailto:`, else copy | ✅ | `SystemMail.open` | Same toast |
| VoiceOver label and the announcement | ✅ | | |
| Tests | ✅ | `LongGameTests/WriteToUsTests.swift` | Footer line, body, the link, and each step of the order with a fake |

Checked in the iPhone 18 Pro Simulator (no Mail account): the tap copies yes@wehavesun.com to the clipboard and shows "Email address copied". All 697 tests pass. The Mail sheet itself was not seen (it needs a device with Mail set up).

## Update 45: dark mode, the night look (14 November 2026, branch `dark-mode`)

| Requirement | Status | Where | Note |
| --- | --- | --- | --- |
| Every token has a dark value (the board's table) | ✅ | `DesignSystem/Colors.swift` (`Color(light:dark:)`) | Light values are exactly the old ones. Tokens the board doesn't give were chosen to match (listed in the spec's Visual system) |
| Cards: no shadow, 0.5 pt white 8% hairline | ✅ | `LGCardModifier` | |
| Sun, calendar levels, session pictures unchanged | ✅ | `LGColor.navy`, `LGColor.paper` in `SunView` and `Scene` | Checked by test (`DarkModeTests.theColourTable`) and in the Simulator |
| Colours in feature views that weren't tokens | ✅ | | Found: white words on navy fills (toasts, chosen pills and day chips, the sidebar's navy capsule, the photo badge), white card fills (milestone card, Growth's info card and scrub button, History's chosen tab, onboarding bubbles), the dashed #CFC6B6 outlines, and navy text on white chips (intro page, gauge pill). Each now uses a token; the ones on fixed light or picture backgrounds use the fixed navy. Left as they are: the Timer's own palette (already moves from white to navy), the photo viewer (already dark), the year cards and session pictures (their own look), the gold and amber of bars and medals |
| Home: night sky and land on every tab, glow 35–100% with progress | ✅ | `GaugeHero` (`nightLook`, `glowStrength`), `SkyView.glowStrength` | Checked in the Simulator (Today, empty day). iPad/Mac windows that draw the sky inside the scene get the night sky at full glow |
| Timer stops at dawn, white words throughout; Paused and Saved follow | ✅ | `TimerSunrise.sceneProgress`, `TimerView` | Tests: p = 1 → 0.55, words white at every p |
| Onboarding, sheets, future self, tip jar: dawn sky, night land | ✅ | `SceneHero`, `PaceScene` | Finish sheet checked in the Simulator |
| Opening sunrise ends on the dark Home | ✅ | `OpeningSunriseView` | Stays night; checked in the Simulator |
| Appearance › Look (Automatic, Light, Dark), stored, applied at the root | ✅ | `AppearanceRoot`, `Settings.appearanceRaw`, `appearanceCard` | Top of Settings. Test for the setting |
| Year cards and the milestone card keep their own look | ✅ | `YearCardView` forces light | The milestone card (update 42) isn't built yet |
| Widgets follow the system | ✅ | `WidgetScene`, `whiteCard` | Not seen on a Home Screen yet |
| Contrast 4.5:1 | ⚠️ | | The board's pairs pass (cream on #0B1029 and #172044, #A9B1C9 on #172044 is about 7:1, navy on gold about 11:1). Not measured screen by screen |
| Previews of every screen in both looks; a walk through the whole app | ⚠️ | | Seen in dark in the Simulator: the opening, Home (empty day), History (Calendar, Growth), the Timer, the Finish sheet. Not yet seen: onboarding, Home in progress and covered, Your year, Settings, Catch up, the tip jar. No new previews were added |
| Light look unchanged | ✅ | | All 701 tests pass (including the iOS render tests); Home in light compared in the Simulator before and after |

Open questions for you: the toast colour in dark (#2B3566), the chosen-pill colour in dark (gold, like the primary button), and whether the night Home's arc and moon on Today should change at all.

### Update 45: the walk-through in dark (14 November 2026)

Seen in dark in the Simulator: the opening, Welcome, the intro pages, every setup step, Meet your future self, Home (empty day, in progress, covered, The long game), the "added" toast with Undo and "Removed.", History (Calendar, Growth), Your year, the Timer and the Finish sheet, Add past hours, Edit session, Catch up (Welcome back and the adding step), Settings and the tip jar. Fixed on the way:

- The dawn sky's area below the horizon was a fixed cream, which showed as a cream band under the sea on Welcome in dark. It is the page colour again (still cream in light).
- A hard edge where the sheets' and Your weekly pace's dawn sky starts under a header (the tip jar): the top of the sky now fades into the page in dark.
- The disabled main button turned olive in dark (faded gold over navy): it is a quiet night blue with muted words instead.
- The Your year "Show hours" and iCloud switches still used the text colour when on (cream in dark): they use the gold chosen colour.
- The cloud and bell bubbles on the setup steps stay white in both looks, like the moon: they're part of the picture.
- Not dark mode, but found here: the "added" toast and its Undo never showed after Add past hours (the new total arrives just after the sheet has closed). Fixed on both `redesign` and `dark-mode`.

Seen but not changed (older, not about dark mode): on a first launch the opening sunrise waits on its night frame until it is tapped, in both looks; "Delete session" isn't red, because the text button style overrides its colour.

## Update 47: accessibility check (14 November 2026, branch `accessibility-check`)

Report: `docs/ACCESSIBILITY_REPORT.md` (rewritten). Branch made from `dark-mode`, so both looks were checked.

- ✅ **UI test target** `LongGameUITests` (in `project.yml`, part of the LongGame scheme's tests) with debug-only launch switches in `LongGame/App/UITestLaunch.swift`: `-uitest.screen`, `-uitest.freshInstall`, `-uitest.disableAnimations`, `-uitest.today`, `-uitest.appearance`, and Reduce Motion / Reduce Transparency / Differentiate Without Colour through SwiftUI's own environment values. A test launch also clears any timer left from the previous test (on disk and in the synced record).
- ✅ **Audit on 36 screens** (`AccessibilityAuditTests`), in four passes (light, AX5, dark, Increase Contrast; the pass comes from `LG_PASS`), a screenshot of every screen kept in the results. Ignored only the measured false alarms in `KnownFalseAlarms.swift`, each with its reason.
- ✅ **Behaviour tests** (`AccessibilityBehaviourTests`): Reduce Motion (short opening, still Home, the giggle), Reduce Transparency, Differentiate Without Colour, the note box, 44 pt targets on eight screens, VoiceOver order on Home, Timer, Finish sheet, Calendar and Settings (`ExpectedOrder`).
- ✅ **Fixed (18, one commit each):** the sun's "z" read as text; tab contrast on the dark sky; tabs' Large Content Viewer; intro dots, note box, step bar, Add past hours − / + and tip-jar prices as targets; cut-off words at the largest sizes on the Finish sheet, weekly look-back, Growth full screen, milestone celebration, Add past hours and Timer; the milestone celebration modal for VoiceOver; Home's and the Finish sheet's buttons read last.
- 🟡 **For Natalia to decide:** calendar day cells (18 pt), the anniversary pill (4.4:1), words inside the gauge and Meet your future self not growing, Home's tabs (36 pt) and This week's bars (42 pt), and the calendar's unnamed "potentially inaccessible text".
- ❌ **Not done here:** real VoiceOver, Voice Control, Switch Control, haptics, Watch and Live Activity (a 20-minute iPhone checklist is in the report); Accessibility Inspector by hand; iPad and Mac layouts.


### The opening "waiting on its night frame" on a first launch (14 November 2026)

Not an app bug: measured with logging on a fresh install. Right after the Simulator boots, iOS keeps a newly launched
app in a background launch state (UIKit deactivation reason 11) for up to about 30 seconds, until the first touch
or until it finishes its own start-up. During that time the app's views haven't appeared yet, so what shows is iOS's
launch screen, which is deliberately the same night picture. The moment iOS lets go, the opening decides and plays
the full 2.2 s sunrise. Any tap ends the wait, which is why a tap seemed to "start" it. On every fresh install
without a fresh boot (three in a row) the sunrise started 1.5 s after launch and finished on time. On a real iPhone
the app is opened by a tap on its icon, so it is already in front. Nothing changed in the code.

## Update 48: Then and now, and The sun remembers (14 November 2026, branch `redesign`)

Built on `redesign` after merging `dark-mode` and `accessibility-check` into it.

- ✅ **Then and now:** `Logic/ThenAndNow.swift` (pair, chosen pair, total at a session, gap words), `Features/History/ThenAndNowView.swift` (screen, share card through `YearCardRender.png(_:name:)`, photo picker). Row on Growth above Your year; See then and now on the milestone celebration (through Home's one History route, not a second navigation destination). The chosen pair is stored as two optional ids on `AppSettings` (a small helper extension outside the model class).
- ✅ **The sun remembers:** `Logic/Memories.swift`, `Features/Home/MemoryCard.swift`, Home card in every Home layout (phone, wide, sidebar), the wink, the Settings switch, `lastMemoryDay`.
- ✅ **Tests:** `LongGameTests/StoryTests.swift`, 24 tests: fewer than two photos, under 90 days, deleted photos, a chosen pair valid and not, gap words, totals, spoken card; each memory, order of preference, 29 February, time zones around midnight, the 7-day rule, anniversaries and milestones, nothing that stings, the first month and the switch. All 725 unit tests pass.
- ✅ **Debug (Settings › Debug only):** "Force a memory on Home" (each memory, or None) and "Add sample photos two years apart" (two sessions with photos, 2 years 8 months apart; "Remove the sample year" deletes them).
- ✅ **Milestone button place:** See then and now sits above Share this moment (update 42, built 15 November 2026).
- 🟡 **Not yet checked:** the UI audit passes and VoiceOver on the two new screens; the Then and now screen at the accessibility sizes.

**See it in the Simulator:** run with `-demoData`. Then and now: Settings › Debug only › Add sample photos two years apart, then History › Growth › Then and now (or Fill a sample year, which also has photos months apart). The sun remembers: Settings › Debug only › Force a memory on Home, pick one; back on Home it is under Today's number. Choose None to go back to the real rule.

## Update 49: a letter to your future self, a keepsake poster (14 November 2026, branch `redesign`)

All three parts are built. Part 2 after the WeatherKit capability was switched on (15 November 2026).

- ✅ **Letters:** `Logic/Letters.swift`, `Letter` model (in the store and the iCloud schema), `Features/Letters/LetterViews.swift` (write, sealed, delivered, Your letters / All your letters), the celebration button, the rows on The long game, delivery on Home, the setup button, the letters' export file, the `letterSealed` (soft tap) and `letterDelivered` (rising three) haptics.
- ✅ **Keepsake poster:** `Logic/Keepsake.swift`, `Features/Keepsake/KeepsakeViews.swift` (poster, PDF, sheet), the Growth row and the celebration button.
- ✅ **Tests:** `LettersTests` (next milestone, due letters including two at once, never for a passed milestone, hours-ago rounding, words, the invitation with and without a pace) and `KeepsakeTests` (first and last day, rest days, days played, day reached, a week and ten years both fit, hours before left out, file name, paper sizes and defaults, a one-page PDF of the right size for each paper).
- ✅ **Debug (Settings › Debug only):** "Reach a milestone with a letter waiting" and "Open the poster with a three-year sample".
- 🟡 **Decisions taken:** the letter offered on A gentle nudge leaves notifications undecided (as Not now); the export carries sealed letters without their text. ✅ Every 1,000 hours now has a celebration (update 50), so each poster has its moment.
- 🟡 **Not checked yet:** the UI audit on the new screens and VoiceOver on a device.
- ✅ **Weather in the scene (part 2):** `Logic/SceneWeather.swift` (layers, order, the 3-hour rule, seeded clouds that keep clear of the sun), `App/WeatherStore.swift` (WeatherKit, one approximate location, the last layer only), `Features/Home/WeatherLayerView.swift`, the Home scene and its spoken label, `Features/Settings/WeatherSwitchRow.swift` with Apple's attribution, `Features/Onboarding/WeatherStepView.swift` (step 7). Entitlement `com.apple.developer.weatherkit` in `LongGame/LongGame.entitlements`; the location purpose string and reduced accuracy in `project.yml`. `SceneWeatherTests`: each condition, the order, nothing when off, the 3-hour rule, clouds never over the sun along the arc, positions the same every time.
- ✅ **Debug:** Settings › Debug only › "Force weather in the scene" (each layer, nothing, or the real weather).
- ✅ **Mac app builds again:** since update 47 it was missing `UITestLaunch.swift`; that file and `WeatherStore.swift` are now in its sources (on the Mac there's no WeatherKit entitlement, so the scene stays as it is).
- ✅ **Wind sway** (update 50): the shoreline and the water's lines sway 2.4 times faster in wind.
- 🟡 **Not done:** the real weather has only been tried with forced layers in the Simulator, not with a live WeatherKit call on a device.
- 🟡 **For Natalia, outside the app:**
  - **Privacy policy:** add that, only if "Weather in the scene" is turned on, the app uses the device's approximate location to ask Apple Weather (WeatherKit) for the current weather a few times a day; the location isn't stored or shared by the app; Apple's own privacy policy applies to WeatherKit. And that letters stay in the app's data (and iCloud only when sync is on).
  - **App Store privacy answers:** add **Location › Coarse Location**, used for **App Functionality**, **not linked** to the user, **not used for tracking**. Nothing else changes. (Letters are user content that stays on the device and in the person's own iCloud, not collected by you.)


## Update 42: Data & storage, the milestone card, the first week, words and sizes (15 November 2026, branch `redesign`)

Built as part 1 of update 50 (it had never been built).

- ✅ **Settings and Data & storage:** `Features/Settings/DataStorageView.swift` (iCloud, storage, export and import, Delete all data; shared `DataReset`, `DataStorageText`, `SettingsGroupLabel`, `SettingsFootnote`, `SettingsCard`). Settings is Appearance (with Weather in the scene), Support, Notifications (with The sun remembers), While you play (Focus or Show in Dock, Giggle sound), Your data, Your game (with Week starts on and the practice rows), Help, footer. Your photos' back button returns to Data & storage. Delete all data now removes letters too.
- 🟡 **Settings on one screen:** not quite at the default size. The page has grown since the board (Appearance, the weather switch with Apple's attribution, Rhythm nudge, The sun remembers, Focus's Shortcuts, Week starts on, estimates, archived crafts, Switch to a new game), so it scrolls about one screen further. Nothing was dropped to make it fit; say if you'd like some of these moved.
- 🟡 **Widgets row:** the board has "Widgets · See the sun without opening the app" under While you play. The app has no widgets page to open, so the row isn't there. It could open a short how-to (long-press the Home Screen › +); say if you want it.
- ✅ **Share this moment:** `Features/Home/MilestoneCardView.swift` (`MilestoneCardView`, `ShareMomentButton`), `MilestoneCardText` in `Logic/Milestones.swift`. 1080 × 1920 checked by a test; compared with the board by eye: matches. The celebration's offers now scroll, and the scene gives up room for each one (before, with four offers, "A thousand hours." was squeezed out).
- ✅ **First week:** `Logic/EarlyDays.swift` (first day, first full week, two weeks for the actual pace, days before the game). Calendar: pale dots before the game, the note, Rhythm "–", Steady for in days. Growth: no actual-pace line or key row, the waiting line (also full screen and VoiceOver), the axis follows the chosen pace. The year card line. Debug launch argument `-uitest.newGame` (with `-demoData`): a game set up three days ago.
- ✅ **Words and sizes:** "Your pace, split into a stretch for each day."; calendar months 12 pt, weekday letters 10 pt, legend 12 pt and wrapping from XX Large; the year card strip's months 11 pt.
- ✅ **Home boards:** the transparent glass top bar matches the redrawn Today, This week, the empty day and The long game.
- ✅ **Tests:** `LongGameTests/DesignPolishTests.swift` (card words and size, Data & storage words, first-week rules). UI: the Settings audit goes through Data & storage and Your photos and checks Back returns to Data & storage; Settings' reading order updated. Audit false alarms added for the same reasons as before: the grey footnote under Delete all data (5.2:1 measured), and the One craft sheet's words reported clipped while it floats as an inset card (whole in the screenshot).
- ✅ **iPad:** Settings, Data & storage, History (both tabs, first week too) and the celebration seen in portrait on the iPad Pro 11-inch Simulator. Fixed: the celebration's buttons stretched across the whole width; they now sit in a centred column.

**See it in the Simulator** (Xcode › Product › Scheme › Edit Scheme › Run › Arguments):
- **Data & storage:** run with `-demoData`, then Home › gear › Your data › Data & storage.
- **A milestone with Share:** `-demoData -uitest.screen milestone`, then Share this moment.
- **History on a brand-new game:** `-demoData -uitest.newGame -uitest.screen history.calendar` (or `history.growth`).

## Update 50, part 1: celebrations at every 1,000 hours, wind (15 November 2026)

- ✅ **Every 1,000 hours:** 2,000, 3,000, 4,000, 6,000, 7,000, 8,000 and 9,000 join the milestones, with their own lines ("Two thousand hours."). Letters, the poster button and Share this moment come with them. Someone updating already past some of them isn't shown them late (`adoptingThousands`, once). Tests: `EveryThousandTests`; two older tests updated for the new list.
- ✅ **Wind:** see update 49.
- ✅ **Updates 43–46:** all on `redesign` already (`dark-mode` and `accessibility-check` are merged in). Nothing missing.
- ✅ **Mac app:** builds, launches with `-demoData` and keeps running. It couldn't be looked at from here (no screen recording permission), so seeing it is on the device checklist.

## Update 50, part 3: the full check (15 November 2026)

- ✅ **Unit tests:** 767 pass (plus `MigrationTests`, 3).
- ✅ **Privacy manifests** (there were none): `LongGame/Resources/PrivacyInfo.xcprivacy` (app, also the Mac app), `LongGameWidgets/` and `LongGameWatch/`. No tracking. Collected: Coarse Location, not linked, App Functionality (Weather in the scene). Required-reason APIs: UserDefaults (CA92.1, and 1C8F.1 for the app group), system uptime (35F9.1, the stepper's hold-to-repeat).
- ✅ **Debug compiled out of Release:** a Release build's binary has no trace of `-uitest`, `-demoData`, "Debug only", the forced weather or memory, the sample year or Reset onboarding (the Debug build has them, so the check is real).
- ✅ **Strings:** 740 in the catalog, English only (no translation to fall behind), British spelling ("practice" only as a noun).
- ✅ **Migration from `main`:** `LongGameTests/Fixtures/MainStore/default.store`, made by running `main` with `-demoData` (in a throwaway copy whose sample data also added three photos with notes and changed settings). `MigrationTests` opens it with today's schema: the craft, 94 sessions, 3 photos with their notes, 8 estimates and the settings all there; new fields at their defaults; a letter can be added. Also tried for real: this version installed over `main`'s app in the Simulator opened on Home with everything, and no late celebration.
- ✅ **Everything refused:** `RefusedEverythingTests`: iCloud off, Not now on notifications, location refused at setup step 7. Setup finishes, a session is timed and saved ("added"), History opens, and Settings › Weather in the scene stays off with "Without your location the app can't see the weather."
- ✅ **Size:** 49 MB installed (27 MB of it the asset catalogue, mostly the 11 app icon stages), about 32 MB zipped. The App Store download will be smaller after thinning.
- 🟡 **Launch time:** Release build, iPhone Air Simulator, nothing else running (`LaunchTimeTests`, five launches): **3.4 s to the first frame** and **4.2 s to responsive** (that one also waits for the ~2 s opening sunrise, by design; a tap skips it). Steady between runs. The app's own work after its process starts takes about 1.3 s (from its logs); the rest is the Simulator starting the process. Moving the giggle sound's loading later made no difference, so it was put back. The real figure needs an iPhone: on the device checklist.
- ✅ **Dark walk:** Data & storage, Settings, the celebration with its five buttons, setup step 7, Then and now and Your letters seen in the dark look: all as designed.
- ✅ **Sample data:** `-demoData` now clears letters too (test runs were piling them up).
- **Audit passes** (default, largest text, dark, Increase Contrast; new screens added in update 49's UI tests):
  - ✅ Fixed at the largest text size: Then and now's title was cut off ("Then and n…"); the celebration's scene shrank for its buttons until "1,000 hours" covered the sun (at the accessibility sizes the scene keeps its height and the words above it stop at xxxLarge); the sealed page's heading now reads "Your letter is sealed".
  - ✅ Fixed, a real VoiceOver problem: the images to share (Then and now's card and the milestone card) exposed their words to VoiceOver while being made. They're hidden now; the share sheet carries their description.
  - ✅ Test set-up: iOS's "You have changed the icon" alert (the sample total passing an icon stage) stopped the audit on the delivered letter; the audit now presses OK first.
  - ✅ New false alarms, written down with reasons in `KnownFalseAlarms.swift`: the grey captions on cream, peach and letter paper (setup step 7, the letter's invitation and prompt, the sealed page, Then and now's line, Your pace's line, a letter's date line; 5.1–5.3:1); the celebration's craft line on the navy top of the sky and Share this moment (11:1 and 13:1); words that stop growing at xxxLarge on purpose; Then and now's cards scrolled under its pinned buttons; a Settings switch row reported 27 pt instead of 28.
  - 🟡 Still red, your decisions from update 47: the 4.4:1 "Your 50th session." pill (now also on the memory card, "A year ago today…", the same colours), the 18 pt calendar cells, words inside pictures not growing (gauge labels, Meet your future self), Home's 36 pt tabs and 42 pt week bars, the calendar's unnamed "potentially inaccessible text".
  - 🟡 Still red, unnamed by the audit (no element given, so nothing to point at): Setup 1 "contrast" and an empty "text clipped" (likely the suggestion chips' glass), the full-screen Growth chart in dark, One craft in dark, and three on Then and now at the largest size (most likely its tilted cards again). The screenshots show nothing wrong.

## Update 50: the design decisions (15 November 2026)

- ✅ **"Your 50th session." pill and the memory card:** the words are a touch darker orange, #A9501A in light (new token `LGColor.anniversaryText`), 4.9:1 on the peach instead of 4.4:1. Dark is unchanged.
- ✅ **Words inside pictures:** the gauge's scale on Home (`0` … `10k`, `6 h`, `12 h`) now grows with the text size up to about 1.5× (accessibility1) and stops there, so the scale still fits beside the sun. Meet your future self's track words already grew and wrap onto two lines.
- ✅ **Left as designed, on your word:** the calendar's 18 pt days, Home's and History's 36 pt tabs, and This week's 42 pt day bars. Written down in `KnownFalseAlarms.swift` under "Decided for 1.0", so the audit no longer fails on them.
- **Audit after the change** (Home's four screens, the memory card, the calendar, Meet your future self; default and largest text): the pill and memory card pass; Home · This week, the memory card and Meet your future self pass at the largest size.
- 🟡 **Still open, not a design question:** the calendar's unnamed "potentially inaccessible text".
- ✅ **Fixed, a real one:** the gauge's scale words on The long game were white at 85% on the dusk sky, about 2–4:1 where it turns peach. On the dusk and night skies they're now full white on a small soft navy tag (`LGColor.gaugeLabelTag`, navy at 60%): 6.7–8.4:1 measured. Words the "3,257 h" pill covers, and the "0" behind the hills, are no longer drawn at all (they were see-through, and the audit still measured them). Before and after: `design/gauge-tags-1.0.png`.
- ✅ **Home's six audits** (Today ×3, This week, The long game, the memory card) pass in all four passes. "7.5k" (7.4:1) and the dark "12 h" (14.5:1) are written down as false alarms with those measurements.
- 🟡 **This week's day letters (M T W …)** in the default pass: on the iPhone 18 Pro they sit under the Begin button's fade until scrolled. Written down with the other words under the pinned buttons; the largest-size pass is clean.

## Update 51: the chosen tab in the dark look (15 November 2026)

- ✅ **The chosen tab** (`LGSegmentedControl`: Home, History, Your year's looks, the poster's Paper and Look): in the dark look and on any dark sky it is now a solid warm light pill (`LGColor.segmentChosen`, #F4EEE4) with navy semibold words and a soft shadow, on glass (iOS 26+) and flat. The other names are white at 78%, medium. It slides between tabs (`matchedGeometryEffect`); with Reduce Motion it just appears. Increase Contrast adds a 1 pt navy outline at 30%. The light look is unchanged.
- ✅ **History's Calendar | Growth** was its own copy of the flat tabs; it now uses `LGSegmentedControl`, kept flat so the light look is the same.
- ✅ **Measured on Simulator screenshots** (iPhone 17e, iOS 27.2): navy on the pill 13.1:1. White 78% names: dark look glass 6.4–6.6:1, flat 5.1–5.3:1, History 6.9:1. Pill against track: 6.1:1 or more everywhere.
- ✅ **Fixed on the way:** in the light look's dusk sky (The long game, an empty Today) the track was so pale that the white names were 3.8:1 on glass and 2.3:1 flat (and about 2.7:1 before, at full white). That track is now darker there (glass: navy tint 65%; flat: navy at 50%): 5.1:1 and 4.6:1. The dark look's track is as before.
- ✅ **VoiceOver:** `AccessibilityBehaviourTests.testChosenTabInTheDarkLook`: still a tab list with This week selected, glass and flat.
- ✅ **Dark audit pass:** no tab finding left (they're the glass false alarm, now measured as above). The other findings are on things this update didn't touch.
- New debug switches for checking: `-uitest.flat` (the pre-iOS 26 look; no iOS 17/18 Simulator is installed) and `-uitest.increaseContrast`.

## Update 53: a shorter, clearer onboarding (21 November 2026)

- ✅ **Five steps:** What's your game? → When did you start? → Before today → From today on → Keep your game safe, five dots on every step, Start playing at the end. A gentle nudge and The weather outside are gone from setup; nothing in setup asks for a permission.
- ✅ **Your own craft:** a pencil field ("Type any craft, or pick one below") with a navy ring and ✕ while it has text; from 2 characters a selected "+ Calligraphy" chip under **Your own**, an exact match selects the suggestion instead, and "Not on the list? It's your game, call it anything." when nothing matches. **Play Calligraphy**, and Return does the same. VoiceOver: "Your own: Calligraphy, selected" (checked by the audit run).
- ✅ **Started this year:** Before today asks for a total ("20 hours so far", 0–5,000 in fives, I'm just starting · 0 h). New optional `YearEstimate.totalHours`: the year's baseline when set; hours a week stored beside it for pace and Your estimates; editing the year there clears it. Existing stores open unchanged (`MigrationTests` checks the fixture's eight estimates have none). The widget and Watch snapshots carry it too, and old snapshots still decode.
- 🟡 **One rounding difference from the prompt:** the hours a week stored beside a total are worked out to the nearest half hour, then kept as a whole hour, because `YearEstimate.hoursPerWeek` is a whole number in the store (changing its type would need a real migration, also in iCloud). The baseline itself uses the exact total, so the starting score is not affected; only the pace blend for a brand-new game can differ by up to half an hour a week, and only until real sessions take over.
- ✅ **From today on:** the link card (four cases), the day line and the finish line at the chosen pace, live with the stepper; the daily-stretch picture is gone. From This week it is still "Your pace for the year" with Save, and keeps the link card and the finish line.
- ✅ **Setup scene and time strip** on steps 2–4: the sun springs to the starting score's height (no spring with Reduce Motion), the chips fill in, step 4 adds the gold finish-line chip. Each reads to VoiceOver as one picture with one sentence.
- ✅ **Lost in your work?** over the first running session, once (`notificationAskShown`), never once permission is decided; on Home instead for a first session started from the Live Activity, Watch, a Control or a Shortcut. Allow plans the 4-hour check for the running session. The 4-hour check was already cancelled on pause, finish and discard and planned again on resume with the time left (`TimerStore.refreshSurfaces` on every change); unchanged.
- ✅ **Bring the weather in?** once (`weatherInviteShown`), after a saved session at least 7 days after setup, when Home is clear; it waits while anything else is up. Show the weather goes through the same code as the Settings switch, and a refusal now also shows the refusal line in Settings.
- ✅ **Unit tests:** 809 pass, with `ShorterOnboardingTests` (the baseline with and without a total, the link card's four cases, the finish line normal / after 30 years / past 10,000, the craft list, both rules).
- ✅ **Audit** (light pass, iPhone 17 Simulator): every new screen passes: setup 2–5, both versions of step 3, From today on from zero, Lost in your work?, Bring the weather in?. New false alarms written down: the grey lines on cream and peach (#5E6782, 5.1–5.2:1) and the craft field's own text box.
- 🟡 **Still red, not from this update:** Welcome's "The longest game on the App Store." (text clipped) and three suggestion chips under the craft list's bottom fade. On the iPhone 17 they start at 697 pt, just above the 700 pt where the existing "words under the pinned buttons" rule begins; the update 50 notes already list the unnamed Setup 1 findings.
- ✅ **Largest text size (AX5) and dark passes** of the same tests. Fixed on the way at AX5: the time strip pushed From today on wider than the screen (it now stacks into three lines when one doesn't fit), the gold finish chip ran off the edge (a chip wider than the line now wraps inside it, in the shared `FlowLayout`), and step 2 now scrolls. What AX5 still reports is words scrolled under the pinned Continue (step 1's chips, step 3's "5 h"), as on the other screens. Dark: Bring the weather in? gets one unnamed "potentially inaccessible text" (no element given; the screenshot shows nothing wrong, most likely the sleepy sun's painted "z").
- Not run this time: the Increase Contrast pass, and `RefusedEverythingTests` (it needs the Simulator's privacy settings reset first and a minute-long session). Both were updated for the new flow.
- ✅ **Strings:** the new copy is in the String Catalog (56 added) and the words of the removed steps are out of it; British spelling, "practice" only as a noun. The debug card's buttons stay out of it, as before.

## Update 53 against the boards, and updates 54–56 (21 November 2026)

The boards arrived after update 53 was built from the prompt alone, so it was checked against them and reworked:
- ✅ **Setup scene:** the board's geometry (horizon at 64 pt with the land box from 19 pt, the finish line in #E0A93A from 24 pt in on each side with its label just above the right end), filled chips white with a soft shadow, unset chips with a thin solid #D9D2C6 outline (the prompt said dashed; the board wins), the finish chip's gradient left to right with an orange shadow, 6 pt under the top bar.
- ✅ **Time strip:** 14 pt under the scene, inside the page margins, a 10 pt Today dot, the step dots' gold for the lit bar, a 2 pt dashed line for step 3's future.
- ✅ **Steps 2–4:** the board's spacing; 15 pt lines under the titles; the started-this-year pill 40 pt with a thin edge; the link card with a gold dot and no chevron (still goes back to Before today when tapped).
- ✅ **The two ask sheets** are bottom sheets only as tall as what they hold, with 28 pt titles, as on the boards (full height and scrolling at the accessibility sizes). The weather invite has the board's rainy scene and the cloud-and-rain and pin icons.
- ✅ **Update 54:** What's your game? never filters: every choice stays, the own chip and "Not on the list?" sit on top, a tapped choice wins and the field keeps the typed name, so the own chip can be selected back. The top of the list stays in view when the own chip appears.
- ✅ **Update 55:** "Can we check in?" with the gentler words; the line with the dot is grey as on the board.
- ✅ **Update 56:** "Only the scenery changes". The row doesn't appear anywhere else (Settings only has the switch and its caption).
- ✅ **Tests:** 809 unit tests pass (the craft tests now count all 36 choices, the exact match, the "Not on the list?" rule and a tapped choice winning). New UI checks: an exact match, and the reading order of both sheets.
- ✅ **Audit (light, largest text, dark):** the new screens pass. Newly written down: the sheets' unnamed findings (iOS 26 draws a sheet at a fixed height slightly scaled, like the One craft sheet) and the craft list's unnamed contrast under its bottom fade, which now holds chips on every screen since nothing is filtered.
- 🟡 **Still red, untouched by this work:** Welcome's tagline ("text clipped").

## UI test check (26 November 2026)

Full run on the iPhone 17 Simulator: 809 unit tests pass; every flow test passes after two fixes.

- ✅ **Fixed, a real freeze:** after an icon change (Delete everything, Switch to a new game, or a test leaving a grown icon), iOS shows "You have changed the icon" and holds its icon queue until OK. The app read `alternateIconName` again meanwhile (the start icon is checked on becoming active and 0.8 s later), which waits on that queue on the main thread, so the app froze behind the alert. `AppIconManager` now reads and sets nothing while a change is in flight, and Home's quiet icon check waits too.
- ✅ **Fixed, test set-up:** the sample Piano game grows with the calendar and passed 2,500 h this week, so the celebration covered every screen a test opened. `-demoData` now counts every milestone already passed as seen (as the heavy game does); the milestone screen starts its own.
- ✅ **New false alarms, written down:** Today's last session time partly under Begin's fade on the iPhone 17 (697–714 pt); Welcome's tagline reported clipped while whole in the screenshot.
- 🟡 **Still red, not yet measured:** unnamed "potentially inaccessible text" on the calendar. The Saved audit once failed to start ("Invalid target app", -902) and passed when run alone.

### Catch up measured (27 November 2026)

- ✅ **Fixed, real:** at the accessibility text sizes the three Catch up steps did not scroll. Words were cut with "…" ("Welcome ba…", "hours a w…", "Period 19 Oct –…", "12 days · about 1 h…"), the sun and the top line slid under the grabber, and the Add button fell off the bottom. The sheet now opens full height and scrolls at those sizes (as `FittedSheet` does), the summary rows and Adding put the value under the title, and the steppers' unit and sub-line wrap. The large pass for Catch up now has no findings.
- ✅ **Measured false alarm, contrast:** the grey lines (#5E6782) on the peach wash read 5.1–5.2:1 in the audit's own screenshots (5.0:1 for the token pair at the wash's strongest), above 4.5:1.
- ✅ **Measured false alarm, unnamed "inaccessible text":** on Can we check in?, Bring the weather in? and Welcome back it is Home's title and tabs showing round the floating card, which VoiceOver rightly skips while the sheet is open.
- ✅ **Measured false alarm, clipped:** Welcome back at the default size is the same inset card drawn at about 0.87 as the ask sheets; every word whole in the screenshot.
