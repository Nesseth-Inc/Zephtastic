# ZephTastic

ZephTastic is Zephyr firmware for LoRa mesh companions and routers. Project release **0.2-beta** targets the Meshtastic 2.8.2 phone and radio protocols at upstream tag `v2.8.2.d5f1619`. This independent beta provides USB-installable firmware for Heltec T114 V2, Heltec T096 and RAK4631. It adds an experimental USB-managed T096 router and keeps USB metadata and connection-status reads available during MeshBeacon radio recovery. The 2.8.1 tag remains the regression baseline. [0.2-beta firmware source](https://github.com/Nesseth-Inc/Zephtastic/tree/fb934b925482b5f3bdb5dc30a1b5f2510351dddb)

The ordinary XIAO companion has 16 trusted private contacts. The separately signed expanded companion supports 198 after the owner explicitly enables it over USB. Both support USB, Bluetooth LE and Wi-Fi. Browser messaging uses the device's existing access controls. Device and file administration stay local. ZT suppresses relaying Position packets that exceed the channel's precision setting. Hardware support for a handset, relay topology or accessory requires tests on that combination.

## 0.2-beta board downloads

Choose the package for your board and revision. Verify the SHA-256 of the download, extract it, and read its installation instructions before flashing. [0.2-beta release](https://github.com/Nesseth-Inc/Zephtastic/releases/tag/0.2-beta) · [SHA256SUMS](https://github.com/Nesseth-Inc/Zephtastic/releases/download/0.2-beta/SHA256SUMS)

| Board | Download | Installation and test evidence |
| --- | --- | --- |
| Heltec T096 companion | [680 and 728 KiB firmware ZIP](https://github.com/Nesseth-Inc/Zephtastic/releases/download/0.2-beta/zephtastic-0.2-beta-heltec-t096-test.zip) | The 728 KiB extended image passed USB, stock Android BLE and two-radio tests on a T096. The 680 KiB companion was verified offline. Both use fresh-install layouts. Back up the device and run the matching layout check on a verified 1 MiB readback before installing either image. |
| Heltec T096 headless router | [Experimental 680 KiB firmware ZIP](https://github.com/Nesseth-Inc/Zephtastic/releases/download/0.2-beta/zephtastic-0.2-beta-heltec-t096-router-experimental.zip) | USB-managed router for the 680 KiB fresh-install layout. Build and image checks passed. Physical three-node forwarding remains unverified. |
| Heltec T114 V2 | [V2 firmware ZIP](https://github.com/Nesseth-Inc/Zephtastic/releases/download/0.2-beta/zephtastic-0.2-beta-heltec-t114-v2-test.zip) | Application-only UF2, hardware model **69**. The 0.2-beta image was verified offline. An earlier V2 bench image completed USB and BLE configuration. |
| RAK4631 WisBlock | [RAK19003 Mini firmware ZIP](https://github.com/Nesseth-Inc/Zephtastic/releases/download/0.2-beta/zephtastic-0.2-beta-rak4631-rak19003-mini-firmware.zip) | Application-only UF2 for the RAK19003 Mini Base with S140 6.1.1 and no optional RAK12002 RTC. Build and image checks passed offline. Hardware testing is open. |
| Heltec WiFi LoRa 32 V4 | [V4 build-source ZIP](https://github.com/Nesseth-Inc/Zephtastic/releases/download/0.2-beta/zephtastic-0.2-beta-heltec-v4-build-sources.zip) | Source only. The V4.2 R2, V4.3 R2 and V4.3 R8 profiles built. LoRa is receive-only pending hardware testing and transmit-power calibration for each amplifier. |
| XIAO ESP32-S3 with Wio-SX1262 | [Project source archive](https://github.com/Nesseth-Inc/Zephtastic/releases/download/0.2-beta/zephtastic-0.2-beta-source.tar.gz) | Source only. The ordinary XIAO profile passed the 0.2-beta build checks. Hardware and updater results from the 0.1-beta qualification are linked below. |

The release includes matching project source, Nordic dependencies and notices, and the pinned Meshtastic schemas and generator. Prebuilt XIAO and V4 firmware remain on hold while the corresponding-source question for the linked Espressif radio libraries is open. [Nordic dependencies and notices](https://github.com/Nesseth-Inc/Zephtastic/releases/download/0.2-beta/zephtastic-0.2-beta-nordic-dependencies-and-notices.tar.gz) · [Protocol sources](https://github.com/Nesseth-Inc/Zephtastic/releases/download/0.2-beta/zephtastic-0.2-beta-protocol-sources.tar.gz) · [License notices](https://github.com/Nesseth-Inc/Zephtastic/releases/download/0.2-beta/LICENSES.txt)

**T096 owners running 0.1-beta** can keep the radio chip at its lowest drive by setting LoRa TX power explicitly to **−9 dBm**. Auto and higher settings can drive the chip harder. Version 0.2-beta fixes the chip drive at −9 dBm on all three T096 profiles, including when older saved settings request more. The external amplifier determines the board’s delivered power, which has not been calibrated with this firmware. Use the package for your existing layout and follow its backup and layout-check procedure before upgrading. [T096 storage layouts](mt_only/docs/T096-FRESH-DOMAIN.md)

**T096 hardware evidence (0.2-beta, 728 KiB companion).** After the update and reboot, the release image retained the enrolled key and a newly saved owner name. Stock USB returned hardware model 127, all eight channel records and device metadata. Stock Android paired with an empty app database and read the new name over BLE. A second radio received a direct traceroute on the automatic US LongFast channel at −6 dBm RSSI and +6.5 dB SNR. The T096 received the matching reply. Cold power-loss recovery remains untested.

Two separate tests used a diagnostic build of an earlier 728 KiB candidate. The firmware injected a lost TX completion and a failed home-channel restore. USB remained responsive through 15 read cycles with the lost completion and 16 read cycles with the failed restore.

**Earlier hardware evidence (0.1-beta, November 26, 2026).** The T114 V2 and T096 bench images kept settings in RAM. Both completed three USB configuration exchanges. The T114 completed BLE configuration on retry. The T096 advertised over BLE and disconnected before configuration completed. XIAO migration and BLE update tests used a preceding ordinary preview. Mixed-transport and profile-restore tests used instrumented or separately signed builds. [0.1-beta release](https://github.com/Nesseth-Inc/Zephtastic/releases/tag/0.1-beta) · [XIAO results and known issues](mt_only/docs/XIAO-BETA.md)

When reporting results, include your board revision or WisBlock base, image filename and SHA-256, and which USB, BLE, power-cycle or over-the-air checks passed or failed. [Report a test result or issue](https://github.com/Nesseth-Inc/Zephtastic/issues)

## Companion and router roles

Use the image for your board. The TX-capable builds share one routing implementation across roles. A fresh companion configuration starts as CLIENT_MUTE, which suppresses forwarding. Use the phone to select CLIENT for ordinary rebroadcast, or ROUTER or ROUTER_LATE for a dedicated routing node. The T114 V2 and RAK4631 builds also start with transmission disabled. Both Meshtastic 2.8.2 and this firmware map the retired REPEATER setting to CLIENT. Forwarding also requires an appropriate region, enabled transmission and a rebroadcast setting that permits the packet. The receive-only Heltec V4 profiles cannot forward packets. Physical three-node relay testing is still open.

On a fresh T096, complete the USB identity enrollment before testing the radio. The 0.2-beta 680 KiB companion leaves 42,536 bytes of application flash and 14,880 bytes of static RAM free. The 728 KiB extended companion leaves 552 bytes of application flash and 3,812 bytes of static RAM free. These are linker measurements for each image. Changing the runtime role does not free either resource. [T096 enrollment and storage layouts](mt_only/docs/T096-FRESH-DOMAIN.md#first-enrollment)

### Experimental USB-managed T096 router

The source profile `t096-router-680` uses the same 680 KiB fresh-domain partition layout. It runs the SX1262 relay without a phone. USB supports local settings and PKI enrollment. The image omits Bluetooth, the display, GNSS and accessory telemetry. USB refuses phone-originated RF messages and MQTT proxy downlinks. The experimental 0.2-beta router image leaves 196,228 bytes of application flash and 68,732 bytes of static RAM free.

A fresh unit reports `ROUTER`, the stock core-port rebroadcast mode and an unmessagable owner. Select the appropriate region and complete USB enrollment before operation. Explicit TX disable, region restrictions and the T096 fixed −9 dBm chip-drive limit still apply. A compatible 680 KiB installation with a stored companion role keeps that setting and holds RF until you select `ROUTER` or `ROUTER_LATE` over USB and reboot. Existing 728 KiB, legacy or unknown layouts require their own recovery and installation procedure. The [T096 fresh-install guide](mt_only/docs/T096-FRESH-DOMAIN.md) describes the storage requirements.

With SDK 1.0.1's `arm-zephyr-eabi` toolchain, CMake, Ninja, DTC, gperf and a Python virtual environment, run these commands from the checkout with `ZT_WORK` set to a new directory outside it. The build produces `t096-router-680/zephyr/zephyr.uf2` and `t096-router-680/memory.json`.

```sh
python mt_only/scripts/prepare-deps.py "$ZT_WORK/deps"
python -m pip install -r "$ZT_WORK/deps/zephyr/scripts/requirements-base.txt"
python mt_only/scripts/ci-board-build.py t096-router-680 --deps "$ZT_WORK/deps" \
  --sdk "$ZEPHYR_SDK_INSTALL_DIR" --build "$ZT_WORK/t096-router-680"
```

## Board identity for source builds

ZT selects the Meshtastic hardware model from the Zephyr board at build time. For example, a Heltec T114 V2 reports 69, a T096 reports 127, and the two Heltec V4 revisions share 110. The V4 R8 reports 132. The phone API, radio announcements and MQTT map reports use the same selection. [Automatic board mappings](mt_only/src/BoardIdentity.h)

For a carrier or board revision that Zephyr cannot distinguish, set `CONFIG_MT_HARDWARE_MODEL` in the board's application configuration. For example, `CONFIG_MT_HARDWARE_MODEL=10` selects a verified Heltec LoRa 32 V2.1. Zero selects automatic detection, and an unidentified board reports `UNSET`. Private ports can use 255. Unassigned numbers and the vendor placeholders 28 and 104 fail the build. Drivers and radio settings still follow the physical board. The device declines client-initiated firmware updates when the selected model differs from the physical board or the build has no matching updater target. [Meshtastic 2.8.2 model numbers](https://github.com/meshtastic/protobufs/blob/8d0ed0c135f91ad1d6f9c60bc341277d64946bce/meshtastic/mesh.proto#L221)

## XIAO build and update compatibility

The privately qualified signed **0.1-beta** XIAO firmware reports **2.8.2+136**. The factory image is for a backed-up XIAO ESP32-S3 with Wio-SX1262 and 8 MiB flash. It replaces the bootloader, application and settings. A device already enrolled in this ordinary release signing series can install a newer signed application over BLE, Wi-Fi or USB. Stock firmware and development previews use other signing authorities and require the factory migration procedure. [XIAO installation and recovery](mt_only/docs/XIAO-UPDATES.md) · [Stock identity migration](mt_only/docs/STOCK-IDENTITY-IMPORT.md)

The ordinary series uses a P-256 verification key with SHA-256 SPKI fingerprint `0cc69ef819b9dcd74319724a023c244b0063e004938c0e45889cfd48e42dc074`. Use this public key and the recorded build timestamp to reproduce the 0.1-beta unsigned application and bootloader. [Ordinary release public key](mt_only/boards/keys/xiao-ordinary-release-v1.pem)

## Build the XIAO from source

Start from a clean Git checkout. Use a directory outside it for downloads, keys and build output. Install Git, CMake, Ninja, devicetree compiler, OpenSSL, Python 3.12 or newer with venv, and the Zephyr SDK **1.0.1** with the Xtensa ESP32-S3 toolchain. Point `ZEPHYR_SDK_INSTALL_DIR` at that SDK and `ZT_WORK` at your external work directory.

```sh
: "${ZT_WORK:?Set ZT_WORK to a new directory outside the checkout}"
: "${ZEPHYR_SDK_INSTALL_DIR:?Set ZEPHYR_SDK_INSTALL_DIR to the installed SDK}"
mkdir -p "$ZT_WORK"
python3.12 -m venv "$ZT_WORK/venv"
. "$ZT_WORK/venv/bin/activate"
python mt_only/scripts/prepare-deps.py "$ZT_WORK/deps"
export ZEPHYR_BASE="$ZT_WORK/deps/zephyr"
export ZT_MODULES="$ZT_WORK/deps/modules"
export MCUBOOT="$ZT_WORK/mcuboot"
git init -q "$MCUBOOT"
git -C "$MCUBOOT" fetch --depth 1 https://github.com/mcu-tools/mcuboot aa32eaaad41cc345e6f6e6633368a4766fe23c25
git -C "$MCUBOOT" checkout --detach FETCH_HEAD
python -m pip install -r "$ZEPHYR_BASE/scripts/requirements-base.txt" \
    -r "$ZT_MODULES/hal/espressif/zephyr/requirements.txt" "$MCUBOOT/scripts"
export SOURCE_DATE_EPOCH=1795713761  # Fixed for the 0.1-beta release series
```

The dependency lock specifies each source revision, overlay and downloaded vendor blob. The MCUboot revision above matches the pinned Zephyr manifest. The release builder embeds a P-256 **public** verification key. Use a disposable local key for a development build. Keep private signing material outside the checkout and package.

```sh
(umask 077 && test ! -e "$ZT_WORK/dev-signer.pem" && openssl genpkey -algorithm EC -pkeyopt ec_paramgen_curve:P-256 -out "$ZT_WORK/dev-signer.pem")
openssl pkey -in "$ZT_WORK/dev-signer.pem" -pubout -out "$ZT_WORK/dev-public.pem"
python mt_only/scripts/xiao_release.py build \
    --zephyr "$ZEPHYR_BASE" --modules "$ZT_MODULES" --mcuboot "$MCUBOOT" \
    --sdk "$ZEPHYR_SDK_INSTALL_DIR" --source-date-epoch "$SOURCE_DATE_EPOCH" \
    --public-key "$ZT_WORK/dev-public.pem" --build "$ZT_WORK/build-ordinary"
```

For a byte comparison with an earlier build, supply the same SDK, public key and recorded source date epoch. Compare the unsigned application and bootloader before packaging the signed image.

The builder checks the resolved board configuration, flash layout, and public key in the application and bootloader. For the expanded build, use its own P-256 key, a new output directory, and add `--xiao-expanded-contacts --ordinary-public-key "$ZT_WORK/dev-public.pem"`. Use a new work directory for a new signer. The factory image replaces all 8 MiB of flash. Save and verify the device's recovery image before an installation. [Migrating a stock node identity](mt_only/docs/STOCK-IDENTITY-IMPORT.md) · [Signing, update files and recovery](mt_only/docs/XIAO-UPDATES.md) · [198-key activation and recovery limits](mt_only/docs/XIAO-EXPANDED-CONTACTS.md)

## Compatibility checks

The private-runner firmware checks exercise pinned upstream tests, the stock Python phone client and the supported board builds. Each completed group records the commit, test results or board memory measurements. [Tests, coverage and module priorities](mt_only/docs/UPSTREAM-QUALIFICATION.md)

For the module inventory check, use an upstream Meshtastic firmware checkout containing the two pinned commits. Run from the preview root with `STOCK` pointing to that checkout.

```sh
python mt_only/scripts/check-upstream-module-inventory.py --stock "$STOCK" --version 2.8.1
python mt_only/scripts/check-upstream-module-inventory.py --stock "$STOCK" --version 2.8.2
```

The firmware comparison uses stock commit `d5f16191ca28b01b5024f590f04a67f25d66f1b1` and protobufs `8d0ed0c135f91ad1d6f9c60bc341277d64946bce`. The earlier regression fixtures use firmware `8e6a88d06f44cad26f1e8d7cd402939ccacb9b4c`. The 0.1-beta XIAO update paths have bench coverage. Physical handset updates, sustained mixed-version radio traffic, and a real three-node relay with the direct path blocked remain qualification work. [Upstream firmware changes](https://github.com/meshtastic/firmware/compare/v2.8.1.8e6a88d...v2.8.2.d5f1619) · [Module coverage](mt_only/docs/UPSTREAM-MODULE-INVENTORY.md)

## Source and licenses

The application, board profiles, pinned dependency overlays, host tests and release tools are under `mt_only/`. Platform adapters, board definitions, cryptography and stock comparison sources are under `zephcore/`. Component notices accompany their sources. MIT covers original project-owned ZephTastic material without another applicable license. File and component licenses take precedence, including GPL-3.0-only on the application code marked with that identifier. Include the copyright and license notice when redistributing copies or substantial portions. ZephCore and other upstream authors retain their copyrights and license terms. The incorporated Meshtastic firmware code is GPLv3. Distributing a combined firmware image that includes it requires meeting the GPLv3 terms for the combined work, including providing its corresponding source. Each board package identifies the additional sources and notices for that build. [Project license](LICENSE) · [Meshtastic donor license](zephcore/bench/upstream-differential/source/LICENSE) · [ZephCore notice](zephcore/helpers/LICENSE.ZephCore) · [Sensor library notices](mt_only/docs/licenses)
