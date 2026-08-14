# Lesson 07: Learn the Dell's Hardware

Configuration should follow evidence. Before choosing storage, graphics, or
firmware settings, identify the actual machine.

## Read-only inventory

From the Dell's current Linux system or a NixOS installer USB, run:

```console
cat /sys/devices/virtual/dmi/id/product_name
lscpu | sed -n '1,20p'
lsblk -o NAME,SIZE,MODEL,TYPE,FSTYPE,MOUNTPOINTS,TRAN
lspci -nn
```

Save useful conclusions in a new `HARDWARE.md`, but do not commit serial numbers,
service tags, MAC addresses, public IP addresses, or Wi-Fi credentials.

Questions to answer:

- Does `product_name` say `XPS 13 9360`, `XPS 13 9370`, or something else?
- Is the CPU `x86_64`?
- Is the main storage NVMe or SATA, and how large is it?
- Is there one GPU or both integrated and discrete graphics?
- Which Wi-Fi device is present?
- Is UEFI enabled?

“Dell XPS 13 from 2017” is useful context but not an exact hardware identifier.
Upstream `nixos-hardware` has distinct profiles for the
[9360](https://github.com/NixOS/nixos-hardware/tree/master/dell/xps/13-9360)
and
[9370](https://github.com/NixOS/nixos-hardware/tree/master/dell/xps/13-9370).
Do not select either profile until the Dell reports its model directly.

## Preview generated module facts

From the NixOS installer environment, `nixos-generate-config` can inspect loaded
hardware and filesystems:

```console
nixos-generate-config --show-hardware-config
```

Read the output, but do not copy it into the repository yet. In a live installer
it can describe the installer's temporary mounts rather than the future NixOS
root. Record only understood hardware conclusions in `HARDWARE.md`.

The real `hardware-configuration.nix` is generated later, after the chosen target
filesystems exist and are mounted under `/mnt`. It is a starting observation,
not magic, and must be reviewed before it is imported.

## Checkpoint

Inspect and commit the sanitized inventory:

```console
git diff
git add HARDWARE.md
git commit -m "docs: record the Dell hardware facts"
```

## Completion checklist

- [ ] I ran the inventory commands on the actual Dell.
- [ ] I can identify its CPU architecture, storage, graphics, and Wi-Fi.
- [ ] `HARDWARE.md` contains conclusions but no unique identifiers or secrets.
- [ ] I understand why live-installer mounts are not the final filesystems.
- [ ] I inspected and committed the hardware notes.
- [ ] I ticked Lesson 07 in [PROGRESS.md](../PROGRESS.md).

Next: [Lesson 08](08-plan-storage.md).
