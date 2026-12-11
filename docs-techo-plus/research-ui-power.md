# T-Echo Plus: UI and power research (read-only)

Scope: env LilyGo_T-Echo_companion_radio_ble (and the derived LilyGo_T-Echo-Plus_companion_radio_ble).
Evidence is the code in /home/user/MeshCore plus the installed GxEPD2 1.6.2 and Adafruit nRF52 core sources.
Datasheet figures marked (memory) are NOT verified: www.ti.com and files.waveshare.com were unreachable (network allowlist). Allow them if you want those numbers checked.
Line numbers refer to the tree as of HEAD f8b0148 (UITask.cpp = 1461 lines).

## PART A - UI

### A1. How drawing is abstracted
- DisplayDriver (src/helpers/ui/DisplayDriver.h): width()/height(), startFrame, setTextSize(1..3), setColor, setCursor, print, printWordWrap (default = print), fillRect, drawRect, drawXbm, getTextWidth, drawTextCentered/RightAlign/Ellipsized, endFrame, isEink, forceFullRefresh, setBusyHook, turnOn/turnOff(blank).
- GxEPDDisplay constructor passes DisplayDriver(128,128): the logical canvas is 128x128, not 128x64 (GxEPDDisplay.h:~48). 128*1.5625 = 200.
- Scaling (GxEPDDisplay.cpp): fillRect/drawRect/drawXbm/setCursor multiply coordinates by EINK_SCALE (1.5625). setCursor also adds EINK_Y_OFFSET=10 logical units (~15.6 px). That offset is a baseline fudge: Adafruit GFX custom fonts use the cursor as the BASELINE. It is applied to text only; rects and bitmaps get no offset.
- Fonts are NOT scaled. setTextSize 1/2/3 = FreeSans9pt / FreeSansBold12pt / FreeSans18pt (physical pixels, line height ~18/~25/~37 px). getTextWidth returns physical width / scale (logical units).
- Consequence: the UI is already using the whole 200x200 panel. Only the coordinate system and font sizes are coarse. The real problem is that page code was written for 64-row OLEDs: e.g. hint text at "64 - 11" (UITask.cpp:495, 501, 687) lands at ~y=98 px, leaving the bottom ~45% empty on those pages. Lists use a 11-12 logical (17-19 px) pitch tuned to one 9pt font.
- Message text: GxEPDDisplay does not override printWordWrap, so it falls back to print(). Adafruit_GFX wraps text by default, but by CHARACTER at the 200 px edge, so words break mid-word. 165 chars of 9pt (~25 chars/line, 18 px/line) is ~7 lines starting at y~55 px and just fits. That is the reason for UI_MSG_PREVIEW_SIZE=165.
- Full frame buffer: GxEPD2_BW<..., HEIGHT> = 200x200/8 = 5000 B RAM, already native 200x200.

### A2. Refresh model
- endFrame (GxEPDDisplay.cpp) computes a CRC32 over every draw call; if unchanged, nothing is sent. Otherwise display.display(true) = partial refresh (~500 ms per library constant partial_refresh_time; full = 2600 ms).
- EINK_REFRESH_LOOP (set in the companion env, main.cpp:135,327,343): setBusyHook so loopCore (mesh, BLE, sensors) keeps running while the panel is busy. Hook must not touch the display. The busy callback calls delay(1), so the CPU sleeps via FreeRTOS idle.
- "Full refresh" here = startFrame: clearScreen(0xFF) + writeScreenBuffer(0xFF) (white flash, 2.6 s), then the frame is drawn as partial. Triggered by forceFullRefresh() (touch button double-click, UITask.cpp:1207) or when _partial_refresh_count >= ui_max_partial.
- GHOSTING: ui_max_partial defaults to EINK_MAX_PARTIAL_REFRESH = 0 (CompanionNodePrefs.h:75), and platformio.ini does not set it. So there is NO automatic anti-ghosting; only manual double-click on the touch button, or CLI "set max_partial N" (docs/companion_cli.md:617).
- BUG / no-op flag: variants/lilygo_techo/platformio.ini:40 sets EINK_SCREENOFF_BLANK, but nothing reads it. The pref default uses UI_SCREENOFF_BLANK (CompanionNodePrefs.h:87). Result: ui_auto_off_blank = 0, so auto-off draws the 24x24 sleep icon (partial) and hibernates; the image stays (zero-power retention, but ghosts persist). Rename the flag if blanking is wanted (costs one 2.6 s flash per screen-off).
- Home pages re-render every 5 s (return 5000); message screen 10 s; sensors every 60 s; the CRC suppresses redundant refreshes. Battery icon fill is quantised to 5% steps from a noisy ADC value; flicker near a boundary causes spurious ~0.5 s partial refreshes (add hysteresis).
- Screen off: turnOff -> drawSleepIcon + display.hibernate() (deep sleep). AUTO_OFF_MILLIS=300000 (5 min).
- After a partial update GxEPD2_154_D67::_Update_Part (0xFC) leaves the analog/booster ON (_power_is_on=true) until powerOff()/hibernate(). endFrame never calls display.powerOff(), so the panel stays powered for up to the 5 min auto-off. Energy is unknown (measure), but vendors also advise against leaving the panel powered when idle (panel stress). See B.

### A3. Smallest-risk way to use 200x200 natively
Do NOT just set scale to 1.0 with a 200x200 logical canvas: every page hardcodes logical coordinates and 11-12 unit pitches; at scale 1 text would overlap and use only the top-left 128 px. Two options:

Option 1 (lowest risk, T-Echo-only, no driver change):
  - Keep 128x128 logical / 1.5625 scale. Add `#ifdef LILYGO_TECHO`/(display.isEink() && display.height()>=120) layout branches in the pages (they already have a `compact_screen = height()<120` split on the home page). Replace the "64 - 11" constants with a bottom anchor `display.height() - 14` (128-based) so hints sit at the panel bottom. Use the spare 40% of vertical space for more rows/info.
  - Pitch: 9pt font line = 18 px = 11.5 logical, so 11-12 is already tight; usable rows from y=18 to ~118 logical = ~8 rows at pitch 12.5.
Option 2 (cleaner, moderate risk): native 200x200
  - GxEPDDisplay: set `DisplayDriver(200,200)`; EINK_SCALE_X/Y=1.0f, EINK_X_OFFSET=0, EINK_Y_OFFSET=0; make setCursor treat y as TOP of line: baseline = y + font ascent(size) (store ascent per size from GFXfont->yAdvance, ~13/17/26 px). Add a virtual `int lineHeight()` (default 11 so other drivers stay unchanged) so pages can use real metrics.
  - drawXbm: integer-scale icons (the 32x32 bluetooth/advert/power icons look small at 1x; add a 2x option, or keep scale only for xbm via a separate `icon_scale`).
  - Then every page's constants (listed below) are re-based from 128 to 200 coordinates. This is the "no rewrite of every page" compromise: pages keep their code structure but get a handful of constants changed; no new screens required.
  - Splash logo is 128 px wide: fits, centre it.

Recommendation: Option 1 first (zero risk to other targets, immediately fixes empty space), Option 2 only if finer font control is wanted. Also consider adding printWordWrap to GxEPDDisplay (GxEPD2 getTextBounds per word; ST7789Display.cpp:138 is a template) - word wrap + message scrolling are the main UI win.

### A4. Concrete layouts (200x200 physical px; fonts 9pt=18 px line, 12pt bold=25, 18pt=37)
Home / status (page FIRST, UITask.cpp:~345-435):
  - Title bar y 0-18: node name (left), battery icon (right) with % text next to it (needs width: icon 24x10 -> 32x14 and add "87%" in 9pt), BLE/GPS/charge glyphs between.
  - y 22: page dots (existing at y=14 logical).
  - Large time (18pt) centered y~60, date 9pt y~100, "MSG: n" 12pt bold y~125, status line y~150 ("< Connected >" or "Pin:123456"), bottom row y~178: GPS state, BLE state, noise/RSSI. Existing code already has the non-compact branch (22/60/80/110 logical); just re-space.
Messages (MsgPreviewScreen, :777-870):
  - Header 18 px: "Unread n" + age (existing), separator at y=20 px.
  - Sender/channel line (secondary, ellipsized) y~24; body from y~46 to ~190 = 8 lines of 9pt at ~25 chars = ~200 chars, enough for MAX_TEXT_LEN=160 (10*CIPHER_BLOCK_SIZE) + sender. Footer 14 px hint ("next / hold: clear").
  - Implement real word wrap (override printWordWrap in GxEPDDisplay) instead of GFX character wrap.
Node list (RECENT / DISCOVERY, :440-465, :645-690):
  - Row pitch 18 px, rows from y=24 to 190 = 9 rows. UI_RECENT_LIST_SIZE=9 already matches (and also sizes DISCOVERED_NODES_TABLE_SIZE and the sensor scroll size). Name left ellipsized, age/SNR right-aligned (existing). Use the free bottom for a hint line ("discover: long press" currently at y=10+11*N, off-panel risk with N=9: 109 logical + offset 10 = 119*1.5625=186 px, ok but collides with last row).

Exact functions/constants to change:
  - UITask.cpp HomeScreen::render (:312): title bar fillRect(0,0,w,12), dots y=14, per-page y=18/20 and pitch 11/12 (RECENT :442-463, GPS :506-561, SENSORS :566-638, DISCOVERY :647-690), bottom hints `64 - 11` (:495,501,687), centre positions (22/60/80/110/43/110), alert popup geometry in UITask::loop (:~1256, uses height()/3 and /32).
  - renderBatteryIndicator (:164-228): icon size/pos, add % text, curve (B2).
  - MsgPreviewScreen::render (:808-843): y=11 separator, 14, 25; printWordWrap.
  - SplashScreen::render (:63): y 3/22/35/48 -> spread over 200 px.
  - GxEPDDisplay.h: DisplayDriver(128,128) ctor; scale/offset members; GxEPDDisplay.cpp setCursor/getTextWidth/drawXbm/fillRect/drawRect (scale math), drawSleepIcon (uses scale), add printWordWrap override + optional powerOff.
  - variants/lilygo_techo/platformio.ini: EINK_SCALE_X/Y, EINK_X/Y_OFFSET (Option 2), UI_RECENT_LIST_SIZE, UI_MSG_PREVIEW_SIZE, EINK_MAX_PARTIAL_REFRESH (new), rename EINK_SCREENOFF_BLANK -> UI_SCREENOFF_BLANK if wanted.
  - Other variants share GxEPDDisplay.cpp (also fallback GxEPD2_150_BN branch at .h:~30): guard any change with EINK_DISPLAY_MODEL / a new macro, e.g. EINK_NATIVE_CANVAS.

### A5. Message storage and scrollable reader
- Store: MsgPreviewScreen ring `unread[MAX_UNREAD_MSGS=32]` of {uint32 timestamp, char origin[62], char msg[UI_MSG_PREVIEW_SIZE=165]} = ~232 B each = ~7.4 KB RAM. Only UNREAD, newest on top; handleInput KEY_NEXT pops (dismisses) the newest and shows the next older one (LIFO); KEY_ENTER (long press) clears all. There is no read history; there is no per-message scroll. addPreview truncates at 164 bytes (can cut a UTF-8 sequence; translateUTF8ToBlocks tolerates it).
- Messages are also queued for the phone (offline queue OFFLINE_QUEUE_SIZE=256) - separate from the UI buffer.
- Inputs on T-Echo: user button P1.10 (PIN_USER_BTN=42, MomentaryButton long=1000 ms, multiclick window 280 ms): click -> KEY_NEXT, double -> KEY_PREV, long -> KEY_ENTER (first 8 s after boot: CLI rescue), triple -> toggle buzzer (Plus build cycles sound/vibe/off). Touch button P0.11 (BACKLIGHT_BTN=PIN_BUTTON2=11): press = wake display + front light + extend timers; double = force full refresh; triple = blank + screen off. Its single click and long press are currently ignored (UITask.cpp:~1207).
- Feasibility of a scrollable reader with 2 buttons: YES, low risk. Proposal: keep the buffer; in MsgPreviewScreen add `int scroll_line`. Touch single click (new case in the bev handler) = scroll down one page of 8 lines (wrap to top), user click = next message (existing), double-click = previous/newer (KEY_PREV is already delivered but MsgPreviewScreen.handleInput ignores it - add it), long press = clear all. Messages are <=160 chars so a message needs at most 1-2 pages at 8 lines; scrolling is rarely needed; the bigger win is word wrap + a "read" history ring (e.g. keep the last 8-16 read messages: ~2-4 KB, trivial vs 83 KB headroom). Each scroll = one ~0.5 s partial refresh. Caveat: touch clicks suffer the same 280 ms multi-click latency and the backlight turns on at every touch (bl_dly=5 s default); decide whether front light should still come on.

## PART B - POWER / BATTERY

### B1. Battery voltage read
- variant.h defines ADC_MULTIPLIER 4.90, ADC_RESOLUTION 14, AREF_VOLTAGE 3.0, BATTERY_PIN 4, BATTERY_SENSE_RES 12 but NONE of these are used by TechoBoard. TechoBoard.cpp:11-28 actually does: analogReference(AR_INTERNAL_3_0) (0.6 V ref, gain 1/5 -> 0-3.0 V), analogReadResolution(12), delay(10), single analogRead(P0.04) * 0.73242 mV * 2.0 (150k/150k divider, TechoBoard.h:9-14). So the "4.90 / 14 bit" numbers in variant.h are dead and misleading; effective resolution 1.46 mV/LSB on VBAT, fine.
- Concerns (verify by comparing with a multimeter at 3.3/3.7/4.1 V):
  1. Source impedance of the divider is 75k; the core's default SAADC acquisition time is 3 us (wiring_analog_nRF52.c:33). nRF52840 needs ~10-15 us for 75-100k source; without a filter cap on the pin the reading is likely LOW. Fix: analogSampleTime(10..15) (core API exists) or average several samples, with a calibrated multiplier. Unknown whether the PCB has an input cap (guess: reading error of a few %).
  2. Single sample, no averaging; blocking delay(10) at every call. Called from HomeScreen::render every 5 s page refresh, every 8 s in the auto-shutdown check, and on app requests (MyMesh.cpp:1512,1911). The 10 ms is harmless but avoidable (the CPU sleeps in vTaskDelay).
  3. No load compensation: during LoRa TX (22 dBm, ~140 mA limit) VBAT sags; reading is only meaningful at rest. Auto-shutdown at 3300 mV (platformio.ini AUTO_SHUTDOWN_MILLIVOLTS=3300, UITask.cpp:1303-1320) can therefore trigger on a TX sag: add N consecutive low reads (e.g. 3) and skip while radio is TX/just after TX.
  4. Constant divider leak ~14 uA at 4.2 V: negligible.

### B2. Percentage
- Only in the UI: renderBatteryIndicator (UITask.cpp:164-176): linear (mv-3000)*100/(4200-3000), BATT_MIN 3000 / BATT_MAX 4200 defaults; the companion protocol sends raw mV (MyMesh.cpp:1512) and the phone app computes its own %.
- Problems: (a) With AUTO_SHUTDOWN at 3300 mV, the linear scale reads only (3300-3000)/1200 = 25% at the moment of shutdown, i.e. the icon never gets below 25%. Set BATT_MIN_MILLIVOLTS=3300 (matching shutdown) at the very least. (b) A LiPo discharge curve is flat in the middle (typical single-cell, light load, guess/general knowledge, cell-dependent): 4.20 V = 100%, 4.10 ~ 90, 4.00 ~ 80, 3.90 ~ 65-70, 3.80 ~ 50-55, 3.70 ~ 35-40, 3.60 ~ 20, 3.50 ~ 10, 3.40 ~ 5, 3.30 ~ 0-2. Linear 3.0-4.2 overstates remaining capacity badly below 3.9 V (3.6 V = 50% vs ~20%). Use a piecewise-linear table (about 10 points) in one shared helper (also usable for the app/telemetry). Also 4.20 V is only reached when the charger terminates; BATT_FULL_PCT=95 logic exists for that.
- 2400 mAh vs 1200 mAh: the cell size does not change a voltage-based percentage or the curve shape (same chemistry); it changes only runtime estimates and (hardware, unknown) the charge current of the on-board charger - I did not find the charger IC in the repo (isExternalPowered only reads VBUSDETECT; no CHG status pin is read). The curve under a given current is slightly flatter/less sagged on the bigger cell (lower C-rate). No code change is needed for capacity unless you add a mAh-based runtime estimate.

### B3. GPS power
- Hardware: variant.cpp:initVariant forces GPS_EN (P1.02=34) LOW at boot. NmeaGpsDriver (src/helpers/sensors/NmeaGpsDriver.h) startHardware: UART begin, GPS_EN HIGH, reset pin released; stopHardware: GPS_EN LOW + reset asserted + UART stays configured (check that Serial1.end() is not needed: UARTE keeps RX pin enabled; with EN low the module output is low, minor). EnvironmentSensorManager.cpp:704-728 start_gps/stop_gps.
- Defaults (CompanionNodePrefs.h:38-43): gps_enabled=0, gps_period=0. So GPS is OFF at boot and when enabled with period 0 it runs CONTINUOUSLY until toggled. UI GPS page: Enter -> toggleGPS (ui_gps_action=0 on T-Echo since PIN_GPS_SWITCH undefined) -> persistent on/off; `ui_gps_action=1` would use triggerGPS()/startOnce (single acquisition then off, via _onceDeadline). Duty cycling exists: `gps period <sec>`; MicroNMEALocationProvider.h: periodic acquisition, stops after 3D fix + >=5 sats or 10 s settle, per-window timeout 5 min, first-fix timeout 1 h, GPS_GUARD optional.
- Power magnitude: L76K acquisition/tracking is tens of mA (memory, Quectel datasheet ~20-30 mA); even one hour of continuous GPS is ~1% of 2400 mAh. This is by far the biggest single drain if left on, so a sane default for GPS users is period mode (e.g. `gps period 900`), and a UI hint when GPS is on. Because EN fully cuts power, every acquisition is likely a cold/warm start (backup battery/RTC retention unknown - hardware check): TTFF can be 30 s to minutes, so duty cycling at short periods saves less than it appears. Needs hardware measurement of TTFF and mA.
- !! Possible pin conflict (needs schematic check, potentially critical): variant.h defines PIN_GPS_RESET (37) and platformio.ini defines SX126X_POWER_EN=37 (TechoBoard.cpp:11-13 drives it HIGH = LoRa power). NmeaGpsDriver (ctor, stopHardware, reset()) drives GPS_RESET (=37, active LOW) LOW. If both really are P1.05, stopping/resetting the GPS cuts power to the SX1262 (and its constructor does so before board.begin() re-enables it). I could not determine from the repo whether the pins are really shared. If they are, GPS stop() would silently kill the radio; set -D PIN_GPS_RESET=-1 style override for the T-Echo or gate the driver's reset pin.
- GPS_L76K not defined for T-Echo, so the $PCAS04 init (and no NMEA sentence reduction, e.g. PCAS03 to limit to GGA/RMC/GSA) is skipped: every enabled second the UART takes ~1 kB/s interrupts (minor).

### B4. LoRa power settings
- SX126X_RX_BOOSTED_GAIN=1 (platformio.ini; rxgain pref default 1, MyMesh.cpp:924). Datasheet: boosted RX costs roughly +0.5-0.8 mA over the power-saving gain for ~2-3 dB better sensitivity (memory, unverified). Runtime-settable (`set rxgain`); making the T-Echo default 0 is a policy decision, not a bug.
- DIO3 TCXO 1.8 V (SX126X_DIO3_TCXO_VOLTAGE=1.8): the TCXO is powered whenever the SX1262 is in RX/TX/STDBY_XOSC (continuous RX), likely ~1 mA scale (guess). Not removable. Also initVariant drives PIN_TXCO=21 HIGH permanently - purpose unclear (possibly a leftover TCXO/ext rail enable). Check the schematic: if it powers something always-on, test with it low (measure).
- Regulator: SX126X_USE_REGULATOR_LDO undefined -> DC-DC (good). Current limit 140 mA, TX 22 dBm.
- RX is CONTINUOUS (CustomSX1262.h:103-105 RX_TIMEOUT_INF; no CAD/duty-cycle RX in companion). Receiver ~5 mA continuous is the dominant baseline. RX duty cycling is not usable without changing the network's preamble (MeshCore preamble 16 symbols) - not a low-risk option.
- SPI/radio sleep on powerOff only (SYSTEMOFF path).

### B5. BLE
- SerialBLEInterface.cpp: PPCP/conn update 15-30 ms interval, slave latency 4, supervision 2 s (lines 12-15); advertising 20 ms fast interval for 30 s then 152.5 ms slow, FOREVER (start(0), restartOnDisconnect) whenever BLE enabled and not connected; TX power +4 dBm (SerialBLEInterface.h BLE_TX_POWER 4).
- LED: Bluefruit.autoConnLed(true) unless -D DISABLE_BLE_LED (not set for T-Echo). The core toggles LED_BLUE every 250 ms (fast adv) / 500 ms (slow adv) and keeps it ON while connected (bluefruit.cpp:112, BLEAdvertising.cpp). That is a continuous LED load while advertising (~50% duty) or connected (100%): estimated 0.5-2 mA (guess, measure) - of the same order as the BLE radio itself. Easiest saving in this report: add `-D DISABLE_BLE_LED` to the T-Echo companion env (flag already supported).
- Relaxing the slow advertising interval to ~500-1000 ms saves tens of uA (guess) at the cost of slower discovery/reconnect: optional. Lowering BLE_TX_POWER to 0 dBm: small average saving, shorter range (optional).
- Bluetooth page toggles enable()/disable(): users can fully stop BLE advertising when not using the app (UI exists: BLUETOOTH page, Enter).

### B6. E-paper policy and power
- Energy per refresh is small (0.5 s partial; vendor typ. tens of mW => ~4 uAh per refresh, memory/estimate); 100 refreshes/day ~ 0.4 mAh. Not a priority; ghosting handling (A2) matters more than energy.
- Idle: analog stays ON after partial updates (see A2) until hibernate at auto-off. Fix: call display.powerOff() at the end of endFrame after display(true) (+~150 ms per frame, +100 ms power-on next frame; sub-second UI latency impact; keep inside busy-hook window). Benefit unknown (needs measurement of idle current with/without) but it is also the vendor-recommended practice for panel longevity.
- Front light DISP_BACKLIGHT (P1.11) only on while touched or 5 s after (ui_backlight_delay=5; bl_keys=0): fine. Make sure LED/backlight pins are LOW in shutdownPeripherals (they are).
- Auto-off 5 min with sleep icon (no blank) is the right low-power behaviour; with blank, add one 2.6 s refresh per screen-off.

### B7. Idle / sleep behaviour
- examples/companion_radio/main.cpp:366: if !hasPendingWork() -> board.sleep(0) -> NRF52Board::sleep: sd_app_evt_wait() x2 (SoftDevice enabled) = System ON WFI/WFE until ANY interrupt. DC/DC enabled (NRF52BoardDCDC). SYSTEMOFF only in powerOff.
- Adafruit core: configUSE_TICKLESS_IDLE=1, tick 1024 Hz (FreeRTOSConfig.h:52-55), loop() runs in a LOW-priority task that never blocks (while(1){loop(); yield();}), so the idle task/tickless path likely never runs; the CPU instead wakes on every 1 ms RTOS tick, runs the whole loop (mesh, radio poll, BLE, sensors, UI buttons, GPS parse) and sleeps again. (Inference from source; verify with a current trace.) Estimated 0.2-0.4 mA average (guess: ~30-100 us per wake at ~3-4 mA), i.e. ~3-5% of a ~7 mA budget.
- Low-risk improvement to trial: in loop(), when no pending work and no BLE/serial traffic, call delay(N) (N=2..5 ms; vTaskDelay -> idle -> tickless sleep) instead of or in addition to sd_app_evt_wait. Radio DIO1 is an interrupt flag and BLE is handled in SoftDevice tasks, so a few ms added latency is tolerable; button polling needs <10 ms; MomentaryButton windows are 280 ms. Needs measurement and a BLE throughput regression test. A cleaner variant: wake the loop task from the DIO1 ISR and buttons (task notification) with a longer timeout.
- hasPendingWork is only outbound queue or dirty contacts (MyMesh.cpp:2616): sleeping is nearly always enabled.
- Plus module (new, commit f8b0148): DRV2605 EN (P0.08) is driven HIGH at begin and never lowered; the chip stays out of standby (library sets mode 0 -> INTTRIG). TI lists standby/shutdown currents in the uA range but idle-active current in the ~mA range (memory, unverified). Fix, low risk: after each effect (DRV2605Vibration::trigger/stop) put the chip in standby by writing MODE register 0x40 (and clear it before go()), or pull PIN_DRV_EN LOW and re-init on trigger. Measure with/without; potentially the second-largest easy win on the Plus. The buzzer pin P0.06 is idle LOW (check buzzer.cpp), no cost.
- BME280: forced mode, sensor sleeps between reads (EnvironmentSensorManager.cpp:224): OK. Sensor page reads every 60 s only on that page.
- PIN_PWR_EN (P0.12) held HIGH forever (variant.cpp:17) - the peripheral rail (purpose per schematic; likely flash/sensors/display). Cutting it while idle is risky (I2C devices, RTC); not recommended without schematic.

### B8. Where the energy goes (estimate, NOT measured)
Assuming BLE on, no GPS, screen mostly off: SX1262 continuous RX ~5 mA (+TCXO ~1?) ; BLE LED 0.5-2 ; nRF52 loop wakeups 0.2-0.4 ; BLE radio ~0.1-0.3 ; e-paper analog-on idle ? ; DRV2605 idle ? (Plus). Total ~ 6-9 mA => 2400 mAh * ~0.85 usable / 7.5 mA ~ 11 days (guess), ~5 days on the 1200 mAh original. GPS continuous would add ~20-30 mA (runtime to ~3-4 days). Ranking of savings: (1) never leave GPS on continuously / use period; (2) disable BLE LED; (3) DRV2605 standby (Plus); (4) RX boosted gain off (trade sensitivity); (5) loop wake rate; (6) e-paper powerOff; (7) advertising interval.

### B9. Concrete low-risk changes
| # | Change | File / location | Expected benefit | Risk | Measure? |
|---|--------|-----------------|------------------|------|----------|
| 1 | -D DISABLE_BLE_LED | variants/lilygo_techo/platformio.ini companion envs (flag read at SerialBLEInterface.cpp:132) | ~0.5-2 mA while advertising/connected (guess) | none | yes, confirm LED current |
| 2 | BATT_MIN_MILLIVOLTS=3300 (and ideally a LiPo lookup table) | platformio.ini flags; UITask.cpp:164-176 | correct % (icon currently stuck >=25% at shutdown) | none | cell curve with your own discharge log |
| 3 | Fix vbat sampling: analogSampleTime(10-15), average 4-8 samples, drop delay(10), remove unused ADC_* in variant.h; shutdown needs 3 consecutive low reads, not just after TX | TechoBoard.cpp:11-28, UITask.cpp:1303-1320 | accuracy, avoid false shutdown on TX sag | low | yes, compare to multimeter |
| 4 | EINK_MAX_PARTIAL_REFRESH (e.g. 30-60) and rename EINK_SCREENOFF_BLANK->UI_SCREENOFF_BLANK if wanted | platformio.ini:40 | automatic anti-ghosting (+2.6 s flash occasionally) | low | visual |
| 5 | display.powerOff() after display(true) in endFrame | GxEPDDisplay.cpp endFrame | idle current + panel longevity | low (+250 ms/frame) | yes |
| 6 | Hysteresis on battery icon / only redraw if % bucket changes by >=1 step twice | UITask.cpp:164-195 | avoids spurious refreshes | none | no |
| 7 | DRV2605 standby after effect | DRV2605Vibration.cpp trigger/stop | possibly ~mA on Plus | low | yes |
| 8 | Idle delay(2-5) in loop when idle to reach tickless sleep | main.cpp:366 / NRF52Board::sleep | ~0.2-0.3 mA (guess) | medium (latency/BLE) | yes |
| 9 | GPS default period (e.g. 15 min) when user enables GPS on this board; clarify GPS page text | CompanionNodePrefs/MyMesh defaults or UI hint | avoids 20+ mA continuous | product choice | yes (TTFF) |
| 10 | Verify/fix PIN_GPS_RESET(37)==SX126X_POWER_EN(37) | variant.h:~150, platformio.ini:23 | prevents radio power cut on GPS stop | n/a | schematic + test: enable then disable GPS, check radio still receives |
| 11 | rxgain default 0 / slow adv 500-1000 ms / BLE_TX_POWER 0 | platformio.ini (-D SX126X_RX_BOOSTED_GAIN=0, BLE_TX_POWER) | ~0.5-0.8 mA / ~0.03 mA / small | sensitivity/range trade | yes |
| 12 | Investigate PIN_TXCO(21) HIGH at init | variant.cpp:26 | unknown | medium | schematic + measure |

### Hardware measurements needed (list)
Idle current with display off/on, BLE on/off, LED on/off; with/without panel powerOff; SX1262 RX boosted vs not; loop wake count (current trace at 1 ms); DRV2605 idle; GPS TTFF and mA after EN cycle; vbat reading vs multimeter at several voltages with 3 us vs 15 us acquisition; discharge curve for the 2400 mAh cell; schematic for pins 37, 21, 12.
