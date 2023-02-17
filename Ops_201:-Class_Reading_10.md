# Ops 201: Class 10

*This topic is relevant because it explains what Veeam is and how it works.
- - -

- **VeeamZIP** – Creates an ad-hoc backup of a running VM, which gives you many benefits such as being able to easily copy a backup to another host without having to power off the original VM
- **Powerful** and flexible restores – Supports a number of recovery scenarios, including recovery of an entire VM, guest OS files and individual application items
- **Quick Migration** (VMware) – Migrates a live VM between hosts or datastores with minimal downtime and without requiring clusters, shared storage, or even VMware vMotion or Storage vMotion

*VeeamZIP is helpful when:*

- **You need to update a VM.** Users frequently take a VeeamZIP backup before making any changes to a VM, such as before applying updates or patches.
- **You need to archive a VM.** It’s simple to create a deduplicated and compressed copy of a VM before removing it from your virtual infrastructure.
- **You need to copy a VM to a remote host or test lab.** VeeamZIP encapsulates VM configuration settings so you can easily transfer and run a VM in a different location.

- **Restoring VM files** (.vmdk, .vmx and others for VMware; .vhd, .vhdx, .xml and others for Hyper-V). Veeam Backup Free restores VM files directly from deduplicated, compressed backups without having to extract the VM from the backup.
- **Restoring an entire VM.** You can restore an entire VM to the same location or to a new location.
**Restoring VM disks (VMware).** If a VM disk becomes corrupted by an OS failure or some other cause, you can simply restore the affected VM disk and connect it to the original or recovered VM.
**Restoring guest OS files.** You can restore guest OS files for Windows FAT and NTFS file systems, and also ReFS with OS-level deduplication when running Windows Server 2012. Moreover, a special wizard and a virtual helper appliance provide support for 17 additional file systems. In all cases, Veeam Backup Free Edition is able to restore the guest files without having to extract the entire virtual disk image from the backup

-[Note Refrences](https://www.veeam.com/blog/how-to-get-started-with-veeam-backup-free-edition.html) 


- - -
## Things I want to know more about
-  How many VMs can it back up?
