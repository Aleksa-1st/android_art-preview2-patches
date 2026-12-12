# SM-T560 Preview 2 changes for art

This repository supplies the Preview 2 source patch for the Wi-Fi Samsung Galaxy Tab E SM-T560, running LineageOS 19.1 on Android 12L. Use a private ashmem mapping for ART JIT.

Apply preview2.patch at art on upstream commit f192ca3ca279cadc41aecd225c6b4d555bce6360. The patch reconstructs Git tree 910d79b58f8ca3f1fd7f51e51350d012d38ce683. The manifest pins the original upstream checkout and the helper validates the patch digest and reconstructed tree before applying it. [Upstream repository](https://android.googlesource.com/platform/art) · [Pinned manifest](https://github.com/NikeDudeeGAMER/android_manifest_gtelwifi_preview2).

AOSP, LineageOS and the Preview 2 port contributors retain attribution. ORIGIN.json records the upstream revision and the published Preview 2 source series that supplied these updates. Upstream commits and file-level notices remain available in the pinned source. The Apache 2.0 license and relevant upstream notice files accompany the patch. File-specific terms continue to apply to the corresponding source.

The patch is intended for the published Preview 2 source baseline. A fresh Android build and hardware qualification remain pending. [Preview 2 release and source archive](https://github.com/NikeDudeeGAMER/lineage-19.1-gtelwifi/releases/tag/preview-2).
