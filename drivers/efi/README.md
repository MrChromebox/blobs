# UEFI UNDI / USB NIC drivers for edk2 payload

Prebuilt X64 EFI drivers loaded from CBFS as `efi/<filename>` by
UefiPayloadPkg/CbfsPayloadAssetsDxe. Enable CONFIG_EDK2_NETWORK_DRIVERS
to add all of them to CBFS.

See `sources.txt` for upstream versions and download URLs.
ASIX drivers are LGPLv3; see `LICENSE_ASIX.txt`.
Realtek UNDI binaries are redistributed under Realtek's terms from their
public UEFI driver downloads (no separate license file is published with
the zip packages).
