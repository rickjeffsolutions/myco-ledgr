# CHANGELOG

All notable changes to MycoLedgr Pro will be documented here.

---

## [2.4.1] - 2026-05-28

- Hotfix for the FSMA 204 export bug where traceability records were dropping the substrate lot number on the second and third flush entries — this was breaking KDE linkage for anyone running oysters on straw (#1337). Sorry, should have caught this in staging.
- Fixed sensor polling interval not persisting after a grow room was archived and re-activated.

---

## [2.4.0] - 2026-04-03

- Contamination correlation engine now supports multi-variable regression across flush number, inoculation temp, and supplier lot — basically if your trichoderma rate spikes you'll actually know whether to blame the grain or the humidity controller (#892).
- Post-mortem reports got a significant overhaul: failure summaries now break down by contamination vector category (bacterial wet rot vs. mold competitors) and include a timeline overlay against your sensor logs from that batch.
- Spawn batch dashboard finally shows cumulative biological efficiency per strain across all flushes, not just the most recent one. Should have been there from the start honestly.
- Performance improvements.

---

## [2.3.2] - 2026-01-17

- Patched an edge case where the sterilization log would accept a PSI entry of 0 without flagging it, which was silently producing compliant-looking FSMA records for batches that never actually hit temp (#441). If you ran grain sterilization logs between Nov 14 and Jan 17 please re-audit those records — added a one-time validation script under Settings > Data Integrity.
- Minor fixes.

---

## [2.3.0] - 2025-09-02

- Initial release of the environmental sensor integration layer — supports Inkbird, SensorPush, and generic Modbus RTU devices. Grow room RH, CO2, and temp readings now log directly to the batch timeline without manual entry.
- FSMA 204 record generation is now fully automated end-to-end; traceability documents export as FDA-compliant JSON-LD or CSV depending on what your distributor actually wants to receive.
- Rewrote the substrate lot tracking module from scratch because the old one was held together with duct tape and I couldn't keep adding features to it. Migration runs automatically on first launch — back up your database first anyway.