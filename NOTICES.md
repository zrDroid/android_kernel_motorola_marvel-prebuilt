# Provenance and license status

- Google GKI build **15601211**, kernel
  `6.1.157-android14-11-ga8b0b542991e-ab15601211`, maps to
  [Google's release index](https://source.android.com/docs/core/architecture/kernel/gki-android14-6_1-release-builds)
  and [android14-6.1-2025-12_r23](https://android.googlesource.com/kernel/common/+/refs/tags/android14-6.1-2025-12_r23),
  commit `a8b0b542991eabd473658cc6e32f4d7eb5bcfc9c`. This is a source
  identification from release metadata, not an independent byte comparison
  of the Google artifact with the stock kernel.
- The DTB was extracted from the locked RETEU vendor_boot and DTBO is the
  locked stock image. Early modules, additional recovery modules and both
  DLKM images are from the same locked RETEU firmware cohort. The vendor
  DLKM image retains its own `etc/NOTICE.xml.gz` unchanged.
- Inspected module occurrences: 294 early, 9 additional recovery, 60 system
  DLKM and 292 vendor DLKM. All carry a GPL-containing `.modinfo` license
  declaration; some contain dual or additional terms. These declarations
  do not determine the licensing or source obligations of every component
  in an image, or of the DTB/DTBO.
- Motorola's official source family has an
  [MMI-A171WEH.36-18 release tag](https://github.com/MotorolaMobilityLLC/kernel-msm/tree/MMI-A171WEH.36-18);
  no exact `36-31` tag was found in the checked official kernel-msm,
  kernel-common, motorola-kernel-modules, kernel-devicetree and
  kernel-display-devicetree repositories. Exact corresponding Motorola/
  Qualcomm source and release inputs for this complete stock cohort have
  **not** been established. The `36-18` sources are leads, not a claim of
  equivalence.
- See [Motorola's OSS notice](https://help.motorola.com/hc/apps/settings/legal/global/de-de/T1507061259.html)
  and [GPLv2 section 3](https://www.gnu.org/licenses/old-licenses/gpl-2.0.en.html#section3).
  This repository makes no blanket license or redistribution claim. Private
  visibility does not resolve open corresponding-source or permission
  questions. Do not make the repository public without separate review.
