[WOPR-v146-PLAYER-README.txt](https://github.com/user-attachments/files/36459416/WOPR-v146-PLAYER-README.txt)
==============================================================================
                         W.O.P.R. — JOSHUA
                     DESKTOP v146 | PLAYER README
                        ICKULUS Software, LLC
==============================================================================

W.O.P.R. is an original Cold War-themed strategy simulation. Command your
forces in a real-time or turn-based match, deploy units, manage detection and
defense systems, and monitor the consequences of the conflict.

This guide is for PLAYERS, not developers. You do not need to compile the game,
install Node.js or Rust, run npm start, or set up a localhost server.

CONTENTS
  1. Installing and starting the game
  2. Quick start: solo or multiplayer
  3. Hosting and joining an internet game
  4. Turn-based play
  5. Map navigation and basic controls
  6. Deploying and operating units
  7. Sensors and fog of war
  8. Floating panels and multiple monitors
  9. Statistics, ammunition and game endings
 10. Keyboard shortcuts
 11. Troubleshooting and exiting the game
 12. Multiplayer player chat


1. INSTALLING AND STARTING THE GAME
==============================================================================

WINDOWS INSTALLER

  1. Locate the v146 Windows setup executable, normally named
     WOPR_1.46.0_x64-setup.exe. The exact filename may vary.
  2. Double-click the setup executable.
  3. Follow the installation prompts.
  4. Launch W.O.P.R. from the Windows Start menu or desktop shortcut, if one
     was created.
  5. Confirm that the main menu displays JOSHUA v146 Desktop.

If you have received an already-built WOPR.exe rather than an installer, open
that executable. Keep any accompanying application files together.

The Windows desktop game uses Microsoft Edge WebView2 Runtime. It is normally
already present on Windows 11. If Windows reports that WebView2 is missing,
install the official Microsoft WebView2 Runtime or contact the distributor.

For developers distributing the installer: the build normally copies its
products to release\. The original NSIS setup file can also be found under
src-tauri\target\release\bundle\nsis\ in the build project. Players need
the installer, not the source project or its build tools.

An unsigned build may show a Windows reputation warning. Verify that the file
came from your trusted distributor before running it; do not disable security
software. Use an installer that was successfully built and tested on Windows.


2. QUICK START: SOLO OR MULTIPLAYER
==============================================================================

At the main menu, enter a CALLSIGN (your displayed player name), then select
GAME MODE:

  2 PLAYER CLASSIC — USA / NATO vs USSR / WARSAW PACT
      Two opposing sides.

  4 PLAYER QUADRANT WAR — four independent regional commands
      NORTHCOM  (NW / Northwest)  — Blue
      EASTCOM   (NE / Northeast)  — Red
      SOUTHCOM  (SW / Southwest)  — Yellow
      OCEANCOM  (SE / Southeast)  — Purple

QUICK SOLO GAME (REAL TIME)

  1. Select your game mode.
  2. Click SINGLE PLAYER.
  3. Choose PLAY AS your preferred side or command.
  4. The computer controls the opponent in Classic or the three other
     commands in Quadrant War.

SOLO WITH YOUR OWN MATCH SETTINGS (NO INTERNET REQUIRED)

Use the SAME hosting lobby as online play, including for a turn-based solo game
or when you want to configure the computer slots yourself:

  1. Select the game mode and click INTERNET / LAN MULTIPLAYER.
  2. Choose REAL TIME or TURN BASED under HOST BATTLE FORMAT.
  3. For turn-based play, set the preparation minutes and actions per turn.
  4. Open RELAY SETTINGS / CONNECTION TEST.
  5. Select OFFLINE — COMPUTER OPPONENTS ONLY.
  6. Click HOST ROOM. The room code will read LOCAL ONLY.
  7. Click JOIN SLOT on your preferred side.
  8. Click COMPUTER on every other empty slot.
  9. Click READY, then START GAME.

Classic has two slots: one human and one computer for solo play. Quadrant War
has four slots: one human and three computers for solo play. It does not
require four human players.

AUTOMATIC connection mode can also fall back to the local room if the computer
is offline or the public relays are unavailable. Choose OFFLINE explicitly to
skip the internet connection checks. Remote players cannot join LOCAL ONLY.


3. HOSTING AND JOINING AN INTERNET GAME
==============================================================================

IMPORTANT: All players need the same network build, v146. Internet multiplayer
requires working internet access on the participating computers. No IP address,
manual Node server, or router port forwarding is normally necessary.

HOST INSTRUCTIONS

  1. Enter your callsign and choose Classic or Quadrant War.
  2. Click INTERNET / LAN MULTIPLAYER.
  3. Select REAL TIME or TURN BASED and configure the match.
  4. Leave the connection method set to AUTOMATIC — INTERNET OR OFFLINE.
  5. Click HOST ROOM and wait for a room code.
  6. Copy or send the displayed room code to your friends.
     If it says LOCAL ONLY, the room cannot accept internet clients.
  7. Click JOIN SLOT on the side you want to command.
  8. Wait for the other human players to join.
  9. If any slots will be controlled by the computer, click COMPUTER on those
     empty slots. REMOVE COMPUTER releases an AI slot for a human player.
 10. Every human must claim a distinct slot and click READY.
 11. Click START GAME once all required slots are filled and ready.

A four-command game can run with two humans plus two computers, three humans
plus one computer, or any other valid mix of humans and computers. Every slot
must be filled. Computers are ready automatically.

JOINING PLAYER INSTRUCTIONS

  1. Open W.O.P.R. v146 on your own computer.
  2. Enter your callsign and click INTERNET / LAN MULTIPLAYER.
  3. Ensure the connection method is not OFFLINE.
  4. Enter the host's code in ROOM CODE and click JOIN (not HOST ROOM).
  5. Wait for TEAM / QUADRANT PICKER to appear. If necessary, scroll the lobby.
  6. Click JOIN SLOT on an available side and then click READY.
  7. Wait for the match to start.

The host's application runs the computer opponents. Keep it open and running
throughout the match. The lobby is not a persistent dedicated server. If the
host exits or loses the connection, the match may be interrupted.

LEAVE ROOM returns you to the main menu. If a join attempt fails, use LEAVE
ROOM when available, or return to the menu/restart the application and retry.

OPTIONAL PRIVATE RELAY

If public relays are unavailable, the administrator may configure PRIVATE RELAY
using the existing relay settings. All participants must be able to reach the
same relay account and use their own restricted MQTT access tokens. Do not
share master/admin tokens, and do not enter unrelated account passwords. This
option is not needed for ordinary automatic hosting or offline play.


4. TURN-BASED PLAY
==============================================================================

To select turn-based play, use HOST ROOM even if you will play alone.
The host can set:

    Preparation time:  1 to 30 minutes (default: 5)
    Actions per turn:  1 to 12        (default: 5)

PHASE 1 — INITIATIVE

After START GAME, each human clicks ROLL D20 in the TURN CONTROL panel.
The computer commands roll automatically. The highest roll goes first, with
high ties resolved by the game. In Quadrant War, subsequent turns proceed
clockwise: NORTHCOM -> EASTCOM -> OCEANCOM -> SOUTHCOM -> repeat, beginning
at the command that won initiative.

PHASE 2 — PREPARATION

All commands can prepare simultaneously. During the countdown, use the PLACE
buttons to deploy your starting units. Offensive actions are locked.

  - Each human must successfully place at least one unit before the
    DEPLOYMENT READY button is enabled.
  - Click DEPLOYMENT READY when finished.
  - Click RESUME DEPLOYMENT if you need to make additional placements before
    play begins.
  - Combat starts only after the preparation timer has elapsed AND all
    deployments are marked ready. The first player cannot fire early.

PHASE 3 — ACTIVE TURNS

The TURN CONTROL panel shows the round, whose turn it is, and the remaining
actions. Wait until it says YOUR TURN before issuing turn-controlled orders.
Select and perform actions using the map or command buttons.

Missile launch rules:
  - The first launch from a silo consumes one action.
  - That same silo may fire up to five missiles total during the turn,
    subject to its available ammunition.
  - The first launch from a sub consumes one action.
  - That same sub may fire up to two missiles total during the turn,
    subject to its loaded ammunition.
  - Each additional launcher consumes a separate action the first time it
    fires. Limits refresh at the next turn for that command; ammunition
    itself does not regenerate automatically.
  - Other turn-controlled deployment, movement, sortie and reload orders
    also consume actions.

Read the status messages if an action is refused. Wait for the host to confirm
an action before clicking again. The action counter is the controlling limit.

Click END TURN when you are finished. The game allows outstanding combat to
resolve and then passes control. Automatic defensive activity continues
during resolution. In real-time mode there is no turn order or action budget.

If a turn-control button is missing, open PANELS and restore TURN CONTROL to
Docked or Floating. It only appears during a turn-based match.


5. MAP NAVIGATION AND BASIC CONTROLS
==============================================================================

  - Mouse wheel: zoom in/out around the pointer.
  - Left-click: select a unit, target, or placement point.
  - Hold the left mouse button and drag: pan the zoomed map.
    A short click is not a drag; a drag does not issue a combat or placement
    command. At FIT, the full map is visible, so zoom in before panning.
  - Right/middle mouse drag: alternative map panning.
  - MAP + / MAP -: zoom controls.
  - FIT: reset to the full-world view.
  - ESC: cancel current selection, placement, or queued fire controls.

SELECT / TARGET / EXECUTE

The game's fire-control interface uses three short left clicks:

  1. Select a friendly operational launcher (silo, sub or air base).
  2. Select an available opposing target on the map.
  3. Click the map again to confirm the selected command.

Check the selected source and target indicators before confirming. The source
normally stays selected after execution. ESC clears the current selection.
Alternatively, use the matching LAUNCH, SUB LAUNCH or BOMBERS control.

The first launch can trigger a temporary DEFCON launch lock. During that
period the interface shows the countdown and may queue eligible shots until
the lock ends. ESC clears queued shots. Do not keep clicking if the terminal
reports a refused action, lost contact or depleted ammunition.

The map quickbar provides frequently used controls. The command sidebar also
contains the full groups of offense, deployment, sensors and system controls.


6. DEPLOYING AND OPERATING UNITS
==============================================================================

Click the relevant PLACE button, then the desired valid map location. The
mode/status line explains what the next click will do. Scroll or zoom in for
precise placement. Press ESC if you want to cancel placement.

UNIT                  CONTROL / BASIC USE
--------------------  -------------------------------------------------------
Fixed radar           PLACE RADAR, then friendly land.
SAM / AA              PLACE SAM/AA, then friendly land. Batteries engage
                      detected threats automatically, subject to ammunition.
Air base / airstrip   PLACE AIRSTRIP, then friendly land.
Submarine             PLACE SUB, then a friendly anchor-marked refill depot.
Mobile radar          MOBILE RADAR +, then friendly land.
Reactor               Where the reactor placement control is available,
                      select it and choose valid land. Reactors are vulnerable
                      infrastructure, not missile launchers.
Existing silos        Starting installations include assigned warheads.
                      Select a silo to view its available inventory.

In four-command play, fixed deployments must stay in your own command's
quadrant. SAMs and mobile radar must remain on valid land when moving. Units
cannot be placed beyond the programmed force caps.

Movement:
  - Select a submarine, then use MOVE SUB or issue an open-water destination.
  - Select a friendly SAM, use MOVE SAM, then choose valid land.
  - Click MOVE RADAR, select an MR marker, then choose a friendly land
    destination.
  - Aircraft: select the airplane and click a new destination.

REFILL AND RECOVERY

  - Anchors mark submarine refill depots. Select a friendly submarine and use
    RELOAD SUB, or direct it to an available friendly anchor. Wait for its
    reload to finish. Reloading is subject to surviving missile inventory.
  - Bombers return to their air bases and become available again when the
    return flight completes. Lost aircraft do not perform a return flight.
  - AWACS and spy planes can land: select the airborne aircraft and click a
    friendly operational air base. A landed aircraft releases its inventory
    slot for a later sortie; a shot-down airframe is permanently lost.

DEFAULT FORCE LIMITS (PLAYER-DEPLOYED INVENTORY)

    Fixed radars             5
    Mobile ground radars     4
    Submarines               4 (up to 20 loaded missiles each)
    Airstrips                8 (six bomber airframes per new airstrip)
    SAM batteries            8 (six interceptors per new battery)
    AWACS                    6 airframes
    Spy planes               3 airframes
    Extra built reactors     3
    Satellite / ELINT / SOSUS 1 toggle/system each

These caps include applicable starting, deployed and lost or committed units.
Built-in map installations and computer starting forces can differ from the
player deployment limits. Watch FORCE STATUS to see the available inventory.
A silo's per-turn salvo cap is separate from its total stored warheads.


7. SENSORS AND FOG OF WAR
==============================================================================

Enemy units and installations may not be visible or selectable without current
sensor contact. This is intentional. A contact can disappear again when its
sensor coverage is lost. Your own units and the neutral map remain visible.

The SENSOR NETWORK control group, or SENSORS on the map quickbar, opens the
additional reconnaissance options. Toggle systems are optional and can be
switched OFF at any time.

  FIXED RADAR
      Stationary coverage. The game displays a coverage circle. Radar can
      establish tracks and trigger automatic defense where available.

  MOBILE RADAR
      Deploy using MOBILE RADAR +. Reposition using MOVE RADAR. It provides
      detection coverage from its current location.

  SUBMARINE RADAR
      A submarine carries a mobile detection circle that follows it as it
      moves. The circle is a game display, not an obstacle.

  AWACS — Airborne Warning and Control System
      Provides airborne radar coverage. Select an air base first to choose
      its takeoff location. Click AWACS (or press W), then choose the orbit
      point on the map. If no air base is selected, the nearest live base is
      used. Click the airplane to reposition or return it to a base.

  SPY PLANE
      Reconnaissance aircraft, not a missile-interception aircraft. Select an
      air base, click SPY PLANE and then choose the destination. Move or land
      it in the same way as AWACS.

  SATELLITE
      Gives a launch-detection notice. It does not create a precise radar
      track and does not automatically intercept missiles by itself.

  ELINT — Electronic Intelligence
      Optional passive reconnaissance. With ELINT ON, the game can identify
      radar and SAM contacts in the vicinity of your active mobile scouts.
      It can be left OFF if you do not wish to use it.

  SOSUS — Sound Surveillance System
      Optional underwater listening mechanic. With SOSUS ON, the game can
      reveal enemy submarines near friendly listening units and stations.
      It does not replace air-defense radar.

Aircraft can be lost during play. Returning to a base ends their airborne
coverage. Enemy contacts that are no longer covered can become hidden again.
The force and warhead reports may contain aggregate figures even when the
actual enemy locations are not visible. Visible force counts are not complete
enemy reconnaissance inventories.


8. FLOATING PANELS AND MULTIPLE MONITORS
==============================================================================

You can customize the command center without changing the game itself.

Click PANELS in the top header while a game is active. Each listed panel has
its own display mode and appearance settings.

DOCKED
    Returns the panel to its normal location in the interface.

FLOATING
    Opens a movable, resizable panel over the original map. Drag its title
    bar to reposition it. Drag the resize corner to adjust its dimensions.
    Use ⧉ on a section header as a shortcut where available.

EXTRA MONITOR
    Opens that section as a separate native Windows window. Move it to a
    second or third monitor and resize it like any desktop window. It displays
    the same ongoing game, not a separate copy. Supported buttons and controls
    operate the original game.

HIDDEN
    Removes the panel until you need it again. Open PANELS and choose another
    mode to restore it. Hiding a panel does not stop its game systems.

INDIVIDUAL APPEARANCE SETTINGS

  - TRANSPARENCY ON/OFF — toggle panel transparency. OFF is fully opaque.
  - OPACITY — adjust how much the map or desktop shows through (10–100%).
    Turn transparency ON to apply reduced opacity.
  - FONT — scale text and panel contents (75–175%). Map zoom is separate.
  - 2ND SCREEN — send a floating panel to a separate native window.
  - PIN / UNPIN — keep a native panel above other windows, or release it.
  - DOCK — restore normal in-game position.
  - HIDE — remove the selected panel from view.

SUGGESTED SINGLE-MONITOR LAYOUT

Use Docked or Floating for your preferred panels. Hide the ones you do not
currently need to give the map more room. Keep TURN CONTROL available if
playing turn-based. The FORCE STATUS, WEAPONS CONTROL, and FALLOUT EFFECTS
sections can be opened when needed.

SUGGESTED TWO-MONITOR LAYOUT

Keep the main map and preferred controls on your primary monitor. Use Extra
monitor for the fallout board, faction stats, combat damage, and terminal.
Organize these windows on the second monitor.

PANEL RECOVERY

  - MAP ONLY hides the managed panels for a larger map.
  - RESTORE v133 resets the panel layout, visibility, fonts and opacity.
    This is only a layout reset, not a downgrade of the game.
  - FULL SCREEN toggles the desktop application's fullscreen mode.
  - SETTINGS contains monitor presets, map width, global font scale,
    screen effects, map fit and other display preferences.

Your panel positions and appearance settings are saved locally. Narrow
stat tables can be scrolled sideways. If a native window's transparency does
not work correctly on your system, use Floating instead.


9. STATISTICS, AMMUNITION AND GAME ENDINGS
==============================================================================

FORCE STATUS / QUAD COMMAND STATUS

Read your current unit limits, availability and ammunition. PTS is the
game's scoring value; KILL and LOSS are game event counters. The visible
enemy force figures depend on reconnaissance and are not a complete count
of every enemy unit.

MISSILE INVENTORY (introduced in v145)

Each command's starting missile inventory is assigned to its silos and loaded
submarines. Firing expends inventory. Destroyed platforms lose their remaining
assigned ammunition. A successful hit damages a silo; its fifth successful
hit destroys it. Reloading transfers existing stock into a submarine rather
than generating new missiles.

The faction board reports:
  WARHEADS REMAINING   Total missile stock currently surviving.
  SILO STOCK           Stock available in surviving operational silos.
  SUB LOADED           Remaining missiles loaded into live submarines.
  WARHEADS FIRED       Missile inventory already expended.
  WARHEADS LOST        Stock lost through destruction.

  Starting inventory = remaining + fired + lost.
  Remaining inventory = silo stock + loaded submarine stock.

Bomber airframes, SAM ammunition and defensive interceptor stocks are separate.

POPULATION AND INFRASTRUCTURE

  REMAINING             Surviving population in the simulated region.
  CASUALTIES            Total direct, fallout and crisis losses.
  DIRECT LOSSES         Immediate losses from simulated impacts.
  FALLOUT LOSSES        Additional simulated radiation-related losses.
  CRISIS LOSSES         Additional losses from infrastructure collapse.
  POPULATION IMPACTS    Recorded population-damaging impact events.
  WATER CONTAMINATED    Higher is worse. Starts at 0%.
  FOOD CONTAMINATED     Higher is worse. Starts at 0%.
  MEDICAL CAPACITY      Lower is worse. Starts at 100%.
  POWER CAPACITY        Lower is worse. Starts at 100%.
  TRANSPORT CAPACITY    Lower is worse. Starts at 100%.

The global supply board is a population-weighted average across regions.
Regional statistics are separate; USA/USSR national rows are not needed in
four-command play. Infrastructure crisis is a fictional gameplay mechanic.
It is evaluated each completed turn-based round, or at 15-second intervals
in real-time play. It is not a real-world consequence or mortality forecast.

END OF GAME

There is no fixed 40-turn survival ending. The intended ending conditions are:
  FULL EXTINCTION — simulated world population is exhausted.
  STALEMATE — population survives, but no player has legal actions and no
              unresolved combat remains. An ongoing real-time crisis can
              delay stalemate while the simulation continues.

The displayed score is not the only indication of progress. Check the fallout
board, faction inventories and live force status throughout the game.


10. KEYBOARD SHORTCUTS
==============================================================================

    L       Launch using the selected source and target
    I       Intercept an inbound track
    W       AWACS deployment
    N       Negotiate (hotline)
    S       Print situation/status report
    F       Toggle floating fallout panel (legacy whole-panel control)
    C       Toggle floating command/sidebar panel (legacy whole-panel control)
    G       Toggle map/full-panel docking (legacy whole-panel control)
    ESC     Cancel selection or active placement mode / queued fire

Mouse wheel zooms the map. Hold left mouse and drag to pan.

Use PANELS for independent control of individual docks. Keyboard shortcuts
are not intended to interfere with typing a callsign, room code or terminal
command. Click outside the text box before using game hotkeys.


11. TROUBLESHOOTING AND EXITING THE GAME
==============================================================================

"COULD NOT REACH ANY MULTIPLAYER RELAY"
    Internet hosting uses shared relay services. They can be temporarily
    unavailable or blocked by a network. Open RELAY SETTINGS / CONNECTION
    TEST and select TEST SELECTED RELAYS. Wait for the results (up to about
    20 seconds). Use an authorized alternate network if necessary. If you
    only want to play against computers, choose OFFLINE and HOST ROOM.
    Do not disable antivirus or firewall protections.

"LOCAL ONLY" ROOM CODE
    This is an offline computer match. It cannot accept remote players.
    To host online, return to the lobby, select AUTOMATIC, ensure you have
    internet access, and open a new room.

"ROOM NOT FOUND" OR "VERSION MISMATCH"
    Check the room code and confirm everybody is running v146. The host
    must have an active online lobby. Do not try to join an offline room.

START GAME IS GREYED OUT
    Every slot must be filled by a human or computer, and every human must
    click READY. A turn-based match subsequently also requires initiative
    rolls, successful starting deployments, and DEPLOYMENT READY confirmation.

I CANNOT FIRE
    Make sure it is your turn, preparation is complete, the selected source
    is operational and loaded, and you have a valid target. Review the launch
    lock countdown, the turn action limit and the terminal message. Zoom in to
    distinguish adjacent map symbols. A hidden or destroyed target cannot be
    selected.

I CANNOT PLACE A UNIT
    Check that the placement mode is active, the location is legal for that
    unit, and your deployment limit is not reached. Submarines must begin at
    a friendly anchor. Use the status message for the specific reason.

I CANNOT SEE ENEMY UNITS
    Fog of war is active. Contacts require detection coverage. Check that
    the relevant optional sensor is ON and the sensing units are still alive.

I CANNOT FIND A PANEL OR THE MAP IS TOO SMALL
    Open PANELS. Choose Docked, Floating or Extra monitor to restore
    individual panels. Use RESTORE v133 if the layout has become confusing.
    Use FIT to recover the full map. If a panel opens off-screen, restore
    the layout or use Floating instead of Extra monitor.

RETURN TO THE MENU
    Click MENU in the in-game header and confirm when prompted. This leaves
    the current match and returns you to the lobby; progress is not preserved
    as a resumable saved game.

EXIT THE APPLICATION
    Click EXIT GAME in the header or main menu and click again to confirm.
    Leaving an active internet game may interrupt the other participants,
    especially if you are the host.

SUPPORT
    When reporting a problem, include your game version, mode (Classic or
    Quadrant War), real-time or turn-based format, whether the game was
    offline or online, and the exact status message. For layout problems,
    include the monitor resolution and a screenshot if possible. Never
    include a private relay token in a support message or screenshot.


12. MULTIPLAYER PLAYER CHAT
==============================================================================

  1. Join or host an internet multiplayer room as usual.
  2. In the lobby, find PLAYER CHAT below the team picker.
  3. During play, click CHAT in the game header to open the floating dock.
  4. Choose ALL CHAT to message all human players in the room, or DIRECT
     followed by a player's callsign and faction for a one-on-one message.
  5. Type your message and press Enter or SEND. Up to 400 characters per
     message are allowed. Messages are available during preparation and
     other players' turns and do not use actions.
  6. The CHAT button and channel selector show new-message counts.
     Choose the indicated channel to read the conversation. Incoming
     messages never switch the recipient while you are composing.
  7. In PANELS, locate PLAYER CHAT. Select Docked, Floating, Extra monitor,
     or Hidden. Its own transparency, opacity and font controls work
     like the other command panels.

Chat is only for human players. Computers are not chat recipients.
Offline rooms remain playable without a network; chat is disabled when
no other humans are connected. Chat history is temporary, not saved
to disk when you exit the game.

Direct messages are visible only to the sender and intended player in
the game interface, but they are not end-to-end encrypted. The host and
relay infrastructure may access message content. Do not send confidential
information. Everyone must run v146 to join the same online game.

==============================================================================
                    Copyright © ICKULUS Software, LLC
                  W.O.P.R. — Desktop v146 Player Guide
==============================================================================
