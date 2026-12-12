# Marvel RETEU A171WEH.36-31 prebuilts

Unchanged prepared stock inputs for **Motorola marvel / XT2605-2 / RETEU /
Android 17 A171WEH.36-31**. The version directory contains the GKI kernel,
DTB, DTBO, early vendor boot modules with their metadata, additional
recovery modules, and both complete DLKM images. It does not contain stock
boot/vendor_boot images or the firmware archive.

The [firmware lock](reteu-a171weh.36-31.json) records the mirror URL and
SHA-256 of the five selected firmware inputs. It does not assert a hash of
the entire upstream ZIP. The authoritative output digest is pinned
[independently in the device tree](https://github.com/zrDroid/android_device_motorola_avenger/blob/324a3abfb198b55500a3d6d479240af7e7019ff9/tools/reteu-a171weh.36-31.json).

From the repository root, verify a fresh checkout:

```sh
set -e
printf '%s  %s\n' 331dabe33101345c5d6e7cc162ae17886a53ac734ea24c49226aa9f9b5cbb9f4 SHA256SUMS | sha256sum --strict -c -
(cd reteu-a171weh.36-31 && sha256sum --strict -c ../SHA256SUMS)
test "$(cat reteu-a171weh.36-31/.verified)" = 331dabe33101345c5d6e7cc162ae17886a53ac734ea24c49226aa9f9b5cbb9f4
```

The version directory contains 314 hashed files plus the unchanged
preparation marker. The marker is not a substitute for checking hashes.
No Git LFS is needed; the largest file is 35,637,760 bytes.
For a firmware refresh use the
[existing device preparation script and guide](https://github.com/zrDroid/android_device_motorola_avenger/blob/324a3abfb198b55500a3d6d479240af7e7019ff9/docs/phase-3a-reteu.md).
The regular build only consumes the prepared files.

See [provenance and license status](NOTICES.md).
