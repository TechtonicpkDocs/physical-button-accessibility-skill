---
name: physical-button-accessibility
description: Build and verify Android apps controlled by physical volume/power buttons for blind, elderly, one-hand and broken-touch users. Use when a function must work without touch, from any screen, with the screen off, after reboot and after the system sleeps the app.
---

# Physical Button Accessibility (Android)

Field-tested rules for touch-free button control. The user may be blind, may
have one working hand, or may have a damaged touch panel. For that user a
missed press is not a minor bug; it can mean no call, no light, no help.

## 1. Lock the button map and the proven set first

- Write the full button map before building: each button, each tap count,
  the action, and whether it is already proven on a real phone.
- Write the map by phone state too. Ringing, in-call, idle and music playing
  are separate rows; the same tap count can mean one action in a call and
  another outside it, and a single press while ringing can silence the ring
  instead of answering.
- The button map is frozen once the user learns it. A moved action must stop
  firing on its old chord, and a new chord must not steal a count another
  action owns. Restate the whole map whenever one chord moves.
- Freeze every function already proven on the user's phone. Do not refactor
  the shared key-counting, audio or service path underneath a proven
  function while adding a new one. Any function sharing a changed path is
  unproven again until retested.

## 2. Name the platform route before promising a function

- For each function, state how the press reaches the app, which permission
  or role the action needs, and which Android version or manufacturer limit
  can block it. A limit found after delivery reads as a broken promise.
- Essential functions (answer/end call, torch, mobile data, hotspot) must
  have a route that works without root and without a privileged shell
  helper. A shell route may be a fallback, never the only route: after a
  reboot that helper is usually not running, and a blind user cannot
  restart it from the screen.
- Say plainly, before building, when a function needs Accessibility, a
  default-app role, a secure-settings write grant, or any grant the user
  must give by hand once during setup.

## 3. Proof is the observed end state

- A sent intent, a toast, a log line and a spoken announcement are not
  proof. Proof is the observed end state: light actually on, data actually
  connected, a ringing call actually answered, a track actually audible.
- Prove ON and OFF separately. A hotspot that turns off cleanly proves
  nothing about turning on.
- Parse state exactly, never by substring. The word "disabled" contains
  "enabled"; a substring check can read an off hotspot as already on and
  keep switching it off forever. Match the whole token or the numeric
  state value, and test the parser against both spellings side by side.
- Never tap a toggle again while its state is still changing. Poll to a
  stated deadline and re-read the end state first; a second tap on a slow
  rising hotspot turns it back off and reads as a failed ON. Announce
  "working" while it rises and "on" only once the state verifies.

## 4. Test in the states the user actually lives in

- Run each chord with the app in front, another app in front, on the home
  screen, on the lock screen, and with the screen off. A chord that only
  works inside the app has failed its main condition.
- Run each chord again after a reboot, after the app is swiped away, and
  after hours of sleep or battery saver. Boot start, battery exemption and
  overnight survival are separate claims; each needs its own observed
  result. The classic failure: buttons work all evening, the system sleeps
  the service overnight, and in the morning nothing responds until someone
  reopens the app.
- Check the tap-counting window against neighbouring counts. A three-tap
  action must not fire the one-tap or two-tap action on its way, and the
  wait before firing must be short enough that the user does not press
  again.
- Play at least three tracks in sequence when testing audio, and check
  that beeps and spoken announcements duck or pause the music and then
  hand the sound back.

## 5. Keep the service alive without draining the battery

- Make Accessibility connect handling idempotent: a repeated connect must
  not reset press counting, re-register listeners, or restart loops, and
  the log must count connects so a disconnect/reconnect loop shows up in
  numbers instead of as missed presses and battery drain.
- Do not rewrite the accessibility service info at runtime to change key
  filtering. On some manufacturer builds that write makes the system
  unbind and rebind the service every few seconds, which produces false
  "service not running" warnings, missed presses and heavy battery use.
  Declare the flags in XML and leave them alone.
- A watchdog that checks "service enabled in settings" is not enough; it
  must also check that the service instance is actually alive. If it is
  dead and a secure-settings grant exists, rebind it. If repair is not
  possible, warn by voice; never fail silently. Give the warning a grace
  period (for example 90 seconds without a connect) so a brief rebind
  does not trigger a false alarm.

## 6. Diagnose from logs, not guessed builds

- Stop guessing after a toggle fails a phone test and the cause is not
  proven. The next build is logging only, behaviour unchanged. Every
  guessed round costs the user a download and proves nothing when it
  fails the same way.
- Log the raw evidence for each attempt: the chord, the starting state as
  raw values from every signal read, the route attempted, each command
  with exit code and output, every state poll with a timestamp, the final
  observed state, and the spoken line.
- Verify every shell or library route against the version actually
  shipped. A silently caught failure must become a logged, announced
  failure with a named fallback, never a reported success.

## 7. Rollback and delivery without false claims

- Stage the rollback before sending any round that touches the shared
  press-counting, service, audio or announcement path. The rollback is the
  exact proven code with only the version raised above the new build, same
  package and signing, so it installs over the broken build.
- Never send the older APK itself as a rollback; Android refuses a lower
  version over a higher one. Never tell the user to uninstall the broken
  build: uninstalling loses settings and the button service, and dead
  touch may leave the user unable to turn them back on.
- Label every function in the delivery note: proven on the user's phone,
  built and untested, known not working, or blocked by a platform limit.
  Never call a build final while a core chord is still unproven.
- Record the build identity at every delivery: version read from inside
  the artifact, file size and hash, and the functions the phone proved.

## Limits to state honestly

- Button control cannot replace a cane, a person, or safe road judgement.
- Simultaneous front+rear camera, always-on voice wake, and similar
  features depend on the individual phone's hardware; test on the user's
  actual phone and never promise them from a specification sheet.
- If the whole phone is off or the app is force-stopped, no watchdog can
  run; the app must be opened once. Say this before the user depends on it.
