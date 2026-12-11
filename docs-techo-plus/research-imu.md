# T-Echo Plus: BHI260AP IMU integration research

Scope: research only. Evidence comes from the LilyGo T-Echo repo clone (SensorLib, schematics, examples) and from the MeshCore tree. The web fetch was restricted, so I could not read the Bosch datasheet. Datasheet-type numbers below are labelled UNVERIFIED.

## 1. Firmware image, size, storage

- LilyGo's own examples (SensorBHI260AP, BHI260AP_StepCounter, Factory) all use `BOSCH_APP30_SHUTTLE_BHI260_FW`. That image is `bosch_app30_shuttle_bhi260.h`, with the raw blob `Bosch_APP30_SHUTTLE_BHI260.fw` at **109,252 bytes**.
  - The `_turbo` variant is 109,248 bytes.
  - The BMM150, BME68x and BMP390 variants are 111 to 120 KB. The GPIO and klio variants are 119 to 135 KB.
  - The `-flash` variants (115 KB and up) are only for an external SPI flash. They are not needed.
- Which virtual sensors the shuttle image contains:
  - Confirmed: `BHI260AP_StepCounter` runs on this image, so step counter and step detector are present. Accelerometer passthrough and gyro passthrough also run on it (SensorBHI260AP example).
  - NOT verified: tilt (ID 48), significant motion (55), wake gesture (57), glance (59), pickup (61), wrist tilt (67), any-motion LP (142/143). SensorLib defines all these IDs in `bosch/BoschSensorID.hpp`, but nothing in the repo proves the image includes them.
  - Check on hardware: `bhy.getSensorInfo().printInfo(Serial)` lists the images's virtual sensors. Unsupported IDs come back as not present.
  - Fallback: the no-extra-sensor Bosch image is the same family, so there is no smaller image that adds gesture sensors. If a gesture is missing, fall back to host-side logic on accel data.
- Flash fit (my arithmetic):
  - Current use is 413,752 B.
  - Blob adds 109,252 B, giving 523,004 B.
  - Bosch `bhy2*.c` plus the SensorLib wrapper add roughly 15 to 30 KB (ESTIMATE; only needed .c files get linked).
  - Total is about 540 to 555 KB of 712,704 B, leaving about 160 KB.
  - **Fits.** The blob is 37% of the remaining headroom.
- Storing the blob:
  - **Recommended: `const uint8_t[]` in internal flash** (`xxd -i`). The `.fw` has a Bosch magic header (`0x2b 0x66` at offset 0) and the upload code checks it. It is simple, atomic with the app image, and has no provisioning step.
  - QSPI alternative: MeshCore's QSPI flash (ZD25WQ16B, 2 MB) is mounted as LittleFS for DataStore (`CustomLFS_QSPIFlash`, `-D QSPIFLASH=1`).
    - It is a filesystem, not raw flash, so the blob would be a file that must be provisioned separately. That means extra tooling, a failure mode when the FS is wiped, and `meshdev-fix-fs` style resets deleting it.
    - It would use 109 KB of 2 MB, and it needs a streamed upload via `bhy2_upload_firmware_to_ram_partly`.
    - Benefit: about 109 KB less app flash. Not worth it at this headroom.
- No external flash on the BHI260 module (`schematic/T-BHI260_V1.1.pdf`): QSPI_D0..D3, CLK and CSN pins exist on the chip, but no flash part appears in the netlist text; U3 is an MS4553S (level shifter). HOSTBOOT is present. So the firmware must be uploaded to RAM every boot. Treat the schematic read as high confidence, not proof.

## 2. Polling cost and low power

- IRQ pin (HIRQ) is not routed on the T-Echo (README: NC). All LilyGo examples use `bhy.update()` polling.
- `update()` calls `bhy2_get_and_process_fifo()`: one `memset` of the work buffer, then one I2C read of the interrupt status register. Only if bits are set does it read the FIFO length (2 B) and data.
- Idle poll cost (my arithmetic, UNVERIFIED on hardware):
  - Write reg, restart, read 1 byte is about 4 bytes on the wire.
  - About 0.1 ms at 400 kHz and about 0.4 ms at 100 kHz, plus `memset` of the buffer (small).
  - Poll every 100 to 250 ms. CPU cost is under 0.1%. I2C energy is negligible next to the BLE and radio duty.
  - The nRF52 TWIM driver in this core is blocking, but 0.1 to 0.4 ms is fine.
- Sensor power: UNVERIFIED. I do not have datasheet figures.
  - Order of magnitude from memory: tens of uA for low-power accel-only feature detection, and hundreds of uA to low mA with fusion or gyro running.
  - Must be measured with a power profiler on the board.
  - Rule: never enable gyro or fusion sensors. Enable only accelerometer-based feature sensors.
- Low-power "wake-up-only" mode:
  - The firmware ID list includes Low Power (LP) feature sensors: `STEP_COUNTER_LP` (136), `STEP_DETECTOR_LP` (137), `SIGNIFICANT_MOTION_LP` (138), `ANY_MOTION_LP` (142), plus `_WU` variants (139 to 141, 143).
  - These run on the BMI260 feature engine, so the BHI core can sleep. Whether they exist in this image is UNVERIFIED (see section 1).
  - Wake-up (`_WU`) sensors write to the wake-up FIFO. With no IRQ the host just polls. The host cannot "sleep and be woken"; the nRF52 has to wake on its own timer anyway.
  - There is no host-controlled deep sleep API in SensorLib. When no virtual sensors are enabled the kernel idles itself (datasheet-level claim, UNVERIFIED).
  - RESETN pin: the SensorLib supports `setPins(rst)`, but whether RESETN is wired to an nRF GPIO on the Plus is UNVERIFIED. Holding it low would give the lowest power, at the cost of a 3 to 10 s re-upload.
- Non-wake-up FIFO can overflow and drop events if the host polls rarely. Use `_WU` sensors for event types, or poll often enough.

## 3. Gestures for waking the e-paper

- Candidates by reliability for a wearable:
  1. **Wake gesture (57)** and **glance gesture (59)**: Android-style one-shot "raise to look" detectors, tuned for wrist-worn devices. Best match to "wake the e-paper", IF the image includes them.
  2. **Pickup gesture (61)**: fires when the device is lifted from a resting position. Better for a handheld or lanyard device than for a wrist.
  3. **Wrist tilt (67)** (BMI260 wrist-gesture feature): wrist specific.
  4. **Any-motion LP (142/143)** or **significant motion (55)**: coarse, but works anywhere. Significant motion needs several steps of walking, which is poor for a quick look.
  5. **Tilt detector (48)**: orientation change threshold. Cheap and robust.
- Pocket and lanyard reality:
  - Wrist algorithms assume the device sits on a forearm and rotates about the wrist. On a lanyard, swing and body movement trigger false wakes, and "raise" has a different motion signature. Expect poor precision.
  - Likely best behaviour: pickup or any-motion followed by a quiet period, used only to light the display. A false wake of a e-paper only costs a refresh and a little power. A missed wake falls back to the button.
  - Make it a user setting (off by default) and rate-limit wakes (for example one per 10 s).
- Double-tap: the BMI260 behind the BHI260 has no tap detector, and the bhi3 multi-tap code in SensorLib is for BHI3, not this part. A host tap detector would need 100 to 200 Hz accel batches, which means a higher sensor power draw and a frequent poll. **Not recommended.**

## 4. Risks

- Shared I2C:
  - BHI260 is on 0x28 with BME280 (0x77), DRV2605 (0x5A) and PCF8563 (0x51). No address clash.
  - `EnvironmentSensorManager::scanI2CBus` probes every address (`beginTransmission` and `endTransmission`) and only inits known parts. It does not probe 0x28 as a known part (VL53L0X is 0x29, MLX90614 is 0x5A and could clash with the DRV2605 on a Plus; already an existing concern). A bare address probe on the BHI260 during or after upload should be harmless, but do not scan the bus in the middle of a firmware upload.
  - Arduino `Wire` is not thread safe, and MeshCore uses it from loop context only (`TechoBoard::begin` calls `Wire.begin()`). If all I2C users run from the main loop, nothing interleaves. The BHI260 upload must be done either fully inside setup, or in chunks from the loop with no other I2C call in between.
  - Wire is at the default 100 kHz (`Wire_nRF52.cpp` sets K100); MeshCore never calls `Wire.setClock`. BME280, DRV2605, PCF8563 and BHI260 all support 400 kHz, so it is safe to set 400 kHz globally. Test the RTC and BME280 afterward.
  - SensorLib `SensorCommI2C::begin` calls `wire.begin()` again (no pins on Arduino nRF52). The overload `begin(Wire, addr)` without SDA and SCL must be used. Passing pins (as the ESP-oriented example does) is not valid on this core.
- Boot time (my arithmetic):
  - 109,252 B at 100 kHz is about 9 bits per byte, so about 9.8 s plus chunk overhead: **about 10 to 11 s**. At 400 kHz about 2.7 to 3.2 s.
  - The library uses 32-byte read and write chunks on non-ESP platforms (`_max_rw_length = 32`). That is about 3,400 transactions.
  - Do not block boot for this. Options: start it from the loop after the UI and BLE are up, or use `bhy2_upload_firmware_to_ram_partly` to send one 32 to 256 byte chunk per loop pass (about 1 ms each at 400 kHz). Be careful with the "one transfer per loop" idea; the kernel must receive a continuous command, so check the partial API's contract on hardware.
  - Add a boot-time probe of 0x28 (and product ID) so a non-Plus T-Echo skips all of this. The Plus build env already exists (`LilyGo_T-Echo-Plus_companion_radio_ble`, `TECHO_PLUS=1`).
- License:
  - SensorLib is MIT (Lewis He). Bosch `bhy2*.c` API is BSD-3-Clause (Bosch Sensortec, 2023).
  - The `.fw` blobs: no license text is present in the clone next to the blobs. LilyGo redistributes them inside an MIT repo, but the blobs are Bosch binary firmware, and their redistribution terms are **UNVERIFIED**. The Bosch BHY2_SensorAPI repo ships the same firmware images; confirm its licence file (likely a Bosch firmware licence, not the BSD-3 source licence) before committing the blob into MeshCore. MeshCore is MIT.
  - Safer alternative: fetch the blob at build time from the SensorLib dependency (PlatformIO `lib_deps`) instead of committing it. That keeps the redistribution decision with the user.
- RAM (ESTIMATE, UNVERIFIED): the `bhy2_dev` struct, the callback tables and the FIFO work buffer (`malloc`ed in SensorLib; size set by `max_process_buffer_size`, default not confirmed here, typically 512 B to 2 KB) total about 3 to 8 KB. The current headroom is about 83 KB (235,520 minus 151,872), so this is fine. Prefer a static buffer instead of `malloc` to keep behaviour deterministic.
- Other: the SensorLib pulls many headers (touch, RTC, etc.); only `SensorBHI260AP.*` and the `bosch/` folder need to link. SensorLib uses `log_d` and `log_e` macros that do not exist on Adafruit nRF52 and may need stubs. Note `SensorBHI260AP.cpp` also has an `_boot_from_flash` path that must stay disabled.

## 5. Plan and recommendation

Steps (file names are proposals):
1. Bench-only sketch first, outside MeshCore (a PlatformIO env with the LilyGo example): confirm `begin(Wire, 0x28)` works on a real Plus, time the upload at 100 and 400 kHz, print the sensor list from `getSensorInfo()`, and measure idle current with and without the sensors enabled.
2. `variants/lilygo_techo/platformio.ini`: in the Plus env add `-D HAS_BHI260=1` and `lib_deps` for SensorLib (`lewisxhe/SensorLib`, pinned). Add `build_src_filter` for `helpers/ui/Bhi260Motion.cpp`. Consider `lib_ldf_mode = chain` to avoid pulling the whole library.
3. `variants/lilygo_techo/bhi260_fw.h`: the blob as `const uint8_t[]` (or reference the library's `bosch_app30_shuttle_bhi260.h`), subject to the licence check.
4. `src/helpers/ui/Bhi260Motion.h/.cpp` (new): `begin(TwoWire&)` probes 0x28, uploads the firmware in a non-blocking state machine, enables one accel-based wake sensor (wake gesture or pickup, with any-motion as fallback) at low rate with the `_WU` variant, and `poll()` every 200 ms returns a "gesture happened" flag. Rate-limit and debounce.
5. `variants/lilygo_techo/TechoBoard.cpp`: call `Wire.setClock(400000)` after `Wire.begin()` (or just around the upload).
6. `src/helpers/ui/companion-new/UITask.cpp`: in `loop()`, if the display is off and `Bhi260Motion::poll()` fires, turn the display on and extend `_auto_off`, as the button handler does. Add a pref (default off) so users can disable it.
7. Keep the Plus env separate from the plain T-Echo env so the plain T-Echo image is unchanged.
8. Test matrix: boot with the IMU absent (non-Plus), BME280 telemetry and RTC reads while the upload runs, BLE connect during the upload, long-run false-wake rate on a lanyard, battery current over 24 h.

Cannot be verified without hardware: which virtual sensors the image really exposes, actual upload time, polling and sensor current, gesture reliability on a lanyard, RESETN wiring, the blob licence, partial-upload behaviour.

Recommendation: **conditional GO for an experiment, NO-GO to ship by default.**
- Flash and RAM fit comfortably, and the code path is proven by LilyGo's examples.
- The big unknowns are the sensor list in the image, the blob licence, and the value of gesture wake for a lanyard device.
- Do step 1 first. Proceed to MeshCore integration only if wake or pickup is in the sensor list and the idle current is a small fraction of the budget. Ship it behind a default-off setting.
