[CATALOG WATCHER FEED]
feed_date: 2026-12-16
watcher: firmware
```
[FINDING]
category: firmware
detail: LuxOS | Antminer S21 Pro+ (A3HB70605 hashboards) / Antminer S21 XP (A3HB70505 hashboards) / Whatsminer air-cooled VL models / Antminers with higher-rated power supplies / Gullpower GPW20 and second-source APW17 PSUs | 2026-12-12 | Improves hashrate by up to 1.5% and reduces duplicate shares on air-cooled Whatsminer VL models; raises power target ceiling on Antminers with higher-rated PSUs; fanset max_speed can go as low as 30 (down from 50) with PSU Bypass; adds S21 Pro+ A3HB70605 and S21 XP A3HB70505 hashboard support and Gullpower GPW20 / second-source APW17 PSU support; TLS pools and dev fee connection now verify pool certificate; adds psufailuresget and resetpsufailures API commands and BOARD_EEPROM_SUBSTITUTED and BOARD_PIC_NOT_RESPONDING events; fixes failover on pools that never send work or reject every share, miners in immersion or quiet fan startup mode staying at startup frequency after curtailment wake, power cut during update blocking future updates, malformed pool jobs stopping the miner
confidence: confirmed
source_url: https://docs.luxor.tech/firmware/changelog
date_found: 2026-12-16
watcher_inferred: false
note: Official LuxOS Changelog prints a dated entry 2026-12-12 (no build number shown); newer than the 2026-11-09 entry in past feeds; same entry also adds Antminer Z15 / Z15 Pro (Equihash) items, omitted here as non-SHA-256.
```
