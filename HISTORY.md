# Istoricul proiectului — can.fw.frd37eu

Acest fișier centralizează cronologic toate modificările majore ale proiectului,
sintetizate din notele de release individuale din `docs/`.

---

## 2026-07-02 — Fundația split Core/FW (DB3)

**Scope:** Infrastructură pentru separarea Core/FW cu update independent de Core.

- **ABI contract și metadata:** adăugate headere `core_contract_db3_abi.h`,
  `_capabilities.h`, `_api_table.h`, `_boot_handshake.h`, `_image_layout.h`,
  `_fw_api.h` în `external/Core_Contract_SDK_DB3/`.
- **Split-image artifacts:** script `build/scripts/split_db3_hex_images.ps1`
  integrat în `AfterMake` DB3; generează `main_db3_release.core.hex` și `.fw.hex`.
- **Boot handshake + fail-safe:** validare ABI/capabilities adăugată în
  `ENTRY/lib.task_main/task_main.c`; LED roșu + loop controlat la incompatibilitate.
- **Boundary enforcement:** guard `check_noncore_core_boundary.ps1` +
  `noncore_core_boundary_allowlist.txt` integrat în `BeforeMake` DB3.
- **Migrare `gpio_iface`:** 10 fișiere migrate de la apeluri directe core la
  API table (`core_contract_db3_fw_api.h`).
- **Build identity:** `BUILD_FW_VERSION = "1.00_91"`.
- **Validare:** `UV4_EXIT_CODE=0`; bench flash+execuție OK; guard boundary OK.

---

## 2026-07-01 — Consolidare decuplare config legacy DB3

**Scope:** Eliminarea dependențelor `config_*.h` legacy din fluxul activ DB3;
migrare GPIO pe API semantic; curățare proiect Keil.

- **GPIO semantic migration:** înlocuite apeluri directe cu wrappers `gpio_iface_*`
  în run-safe, rf-loop, sense (door/trunk/brake/ign/hood/keyin), RSR, led/display.
- **Core contract GPIO decoupling:** noi headere contract pentru output/input/can/
  d2d/dst/tach/misc GPIO.
- **Config decoupling:** `com.inc.config.fw` scos din fluxul activ; headere
  `config_can.h`, `config_firmware.h`, `config_gpio.h`, `config_obd_can.h`,
  `config_prog.h`, `config_pts_ctl.h`, `config_status.h` eliminate; variante
  `_1.h` păstrate ca snapshot.
- **RSR config:** contracte noi `core_contract_db3_rsr_config.h` și
  `_rsr_feature_config.h`; fișiere legacy mutate în `_1.h`.
- **Validare:** `UV4_EXIT_CODE=0`; guard legacy GPIO `Tracked files: 0`; bench OK.

---

## 2026-06-29 — Decuplare config PROG / PTS / STATUS / RSR (DB3)

**Scope:** Migrare configurații PROG, PTS, STATUS și RSR de pe headere legacy
pe setters injectați din vehicle-specific.

- **PROG:** `core_contract_db3_prog_config.c` adăugat; injectare via setters în
  `VEHICLE_SPECIFIC/lib.fw.db3/lib.fw/fw_init.c`.
- **PTS/STATUS:** `core_contract_db3_pts_ctl_config.c` și
  `core_contract_db3_status_config.h`; injectare vehicle-specific prin setters.
- **RSR:** contracte noi `core_contract_db3_rsr_config.h` și
  `_rsr_feature_config.h`; RSR migrat de pe `INC/dball/inc.config.fw`.
- **Build identity:** `BUILD_FW_VERSION = "1.00_94"`.
- **Tag:** `db3-pts-status-decoupling-2026-06-29`.
- **Validare:** `UV4_EXIT_CODE=0`; bench OK.

---

## 2026-06-24 — Sincronizare SDK extern (DB3 + DS4)

**Scope:** Actualizare stare integrare submodule SDK extern.

- Actualizate pointere submodule `external/can.sdk.db3` și `external/can.sdk.ds4`.
- Adăugate/actualizate artefacte de cunoaștere externă în `external/WIKI/`.
- Continuare tranziție spre arhitectură independentă de Core.
- **Validare:** build Keil DB3 `UV4_EXIT_CODE=0`.

---

## 2026-06-15 — Baseline inițial (Core Contract DB3 + VEHICLE_SPECIFIC)

**Scope:** Adăugare Core Contract DB3 și baseline vehicle-specific în versionare.

- **Core Contract DB3 (nou):** folder `external/Core_Contract_SDK_DB3/` cu
  contracte pentru can, dbg, firmware, gpio, obd_can, pts_ctl, status config + init.
- **Proiect Keil:** introduce/actualizare `FRD37EU_DB3.uvproj` și
  `FRD37EU_DS4.uvproj`.
- **VEHICLE_SPECIFIC baseline:** directoare și fișiere adăugate în versionare:
  `com.lib.detect`, `com.lib.func`, `com.lib.sense`, `lib.config.db3`,
  `lib.config.ds4`, `lib.fw.db3`, `lib.fw.ds4`.
- **Submodul `can.sdk.db3`:** actualizat la commit `201f15b`; bootstrap contract
  inclus în `core_init()`; setări bench adăugate.
- **Build identity:** `APP_VERSION = "1.00_12"`.
- **Taguri publicate (can.sdk.db3):** `db3-contract-v1`, `v1.0.0-db3-contract`.
