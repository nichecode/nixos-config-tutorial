# Lesson 08: Plan Storage Before Touching It

This is a **red** lesson. You will design and review; you will not partition or
format anything yet.

Disko can express partitions and filesystems as Nix, which makes the desired
layout reviewable and repeatable. It is also capable of destroying the contents
of the selected device. Declarative does not mean harmless.

## Make the decisions explicit

Create `INSTALL_PLAN.md` with answers to:

1. Is this a full-disk NixOS install or dual boot?
2. What exact data must be preserved?
3. Where is the backup, and has a file been restored from it?
4. What does `lsblk` identify as the target disk?
5. Which other disks or USB drives will be unplugged?
6. Will the system use ext4 or Btrfs, and why?
7. Is full-disk encryption required? How will its recovery material be stored?
8. How large should swap be? Is hibernation required?
9. Which boot method and EFI partition will be used?
10. What is the recovery plan if the first boot fails?

Do not paste a disk serial into a public document or AI chat.

## Sketch the layout

Draw a table, for example:

| Area | Purpose | Size | Filesystem | May erase? |
| --- | --- | ---: | --- | --- |
| EFI partition | UEFI boot | decide | FAT32 | decide |
| NixOS root | system and data | decide | ext4/Btrfs | decide |
| Swap | memory/hibernation | decide | swap | decide |

The word “decide” is intentional. Replace it using the hardware
facts and goals, not by copying somebody else's sizes.

## Review gate

Have a second person compare `INSTALL_PLAN.md` against a fresh `lsblk` output.
The reviewer should be able to point to the target and the backup independently.
An AI may explain a proposed Disko expression, but it is not the second human
review and must not choose the target device.

Commit the plan, but run no partitioning command.

## Completion checklist

- [ ] I explicitly chose full-disk or dual boot.
- [ ] I can explain each row of my storage layout.
- [ ] I recorded backup, encryption, swap, boot, and recovery decisions.
- [ ] I did not run a partitioning or formatting command.
- [ ] A second person reviewed the target and recovery plan.
- [ ] I ticked Lesson 08 in [PROGRESS.md](../PROGRESS.md).

Next: [Lesson 09](09-desktop-and-user.md).
