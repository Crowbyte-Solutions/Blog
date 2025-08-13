A backup is a copy of your data stored somewhere else so when your computer dies, gets encrypted by ransomware, or disappears in a coffee shop incident, you don't lose everything. Most people think they have backups when they actually have sync services, which means when ransomware encrypts your files, it helpfully syncs that encryption everywhere. Real backups follow the 3-2-1 rule: 3 copies of your data, on 2 different types of media, with 1 copy stored offsite. The "immutable" part means the backup can't be changed or deleted, even if attackers get into your network.

## How does this affect me?

Simple: when your stuff breaks or gets stolen, you either have backups or you don't. Without proper backups, you're one hard drive failure away from losing years of photos, documents, and whatever else you can't replace. Ransomware groups specifically target backup systems because they know you'll pay if recovery is impossible.

The average person loses about 12% of their digital life every decade through various disasters. That's your photos from 2018, your tax documents, your dissertation, whatever. Gone forever because "the cloud" turned out to be just someone else's computer that also broke.

## How do I protect myself?

Follow the 3-2-1 rule, but do it properly. Here's what that actually means:

**Local backups:** Get a NAS (Network Attached Storage) device or external drive. Synology DS220+ runs about $300, QNAP TS-251D2 is similar. These automatically backup your computers overnight. Don't use USB drives as your only backup - they fail more often than you'd think.

**Immutable backups:** Configure your backups so they can't be modified or deleted. Many NAS devices support snapshot functionality. For cloud services, use providers that offer immutable storage like AWS S3 Glacier with Object Lock, or Backblaze B2 with Object Lock. This means even if ransomware encrypts everything, your backups stay clean.

**Offsite storage:** Use a different physical location. Cloud services work: Backblaze Personal costs $60/year for unlimited data. Crashplan runs $120/year for unlimited. AWS S3 costs about $23/month per TB. Google Drive is $100/year for 2TB but it's sync, not backup.

Set up automated testing. Schedule monthly restores of random files to make sure your backups actually work. About 30% of people discover their backup system was broken only when they need it.

## How do I protect others?

Stop telling people that Dropbox or iCloud is a backup strategy. It's not. It's file sync. When their computer gets ransomware, those services will dutifully sync the encrypted files everywhere, including their phone.

Help them set up proper backup rotation. Keep multiple versions of files, not just the latest copy. Most backup software does this automatically, but people turn it off to save space, then wonder why they can't recover the document from before it got corrupted.

For businesses, implement the 3-2-1-1-0 rule: 3 copies, 2 different media types, 1 offsite, 1 immutable, and 0 errors after verification testing.

## Should I panic and buy seventeen backup services immediately?

No, that's stupid and expensive.

Start simple: one local backup to an external drive or NAS, plus one cloud service. Test both monthly. Add complexity later if you need it. The best backup system is the one you'll actually use consistently.

Most people fail at backups not because they chose the wrong technology, but because they set up something too complicated and stopped maintaining it after three months.

## What's the difference between backup and sync?

Backup creates point-in-time copies of your files that can't be changed. Sync keeps files identical across devices in real-time. When ransomware encrypts your files, sync services spread the damage everywhere. Backup services preserve clean copies from before the attack.

Google Drive, Dropbox, OneDrive, and iCloud are sync services pretending to be backups. They're useful for accessing files anywhere, but they won't save you from ransomware, accidental deletion, or file corruption.

## Someone told me RAID is a backup.

Wrong. RAID protects against drive failure, not user error, ransomware, fire, theft, or corruption. RAID 1 means when you accidentally delete something, it's deleted from both drives simultaneously. When ransomware encrypts your files, it encrypts them on both drives. RAID is availability, not backup.

## What about those "unlimited" backup services?

Backblaze Personal and Crashplan are legitimate for personal use, but read the fine print. "Unlimited" often means "unlimited until we decide you're using too much." Business plans have clearer terms but cost more.

For businesses, calculate actual storage needs and compare costs. Unlimited plans make sense if you have 5TB+ per computer. Below that, metered services like AWS or Azure often cost less.

## I think my backup system failed, what do I do?

Test it immediately. Try restoring a few random files from different dates. If that works, restore a larger folder. If that works, you're probably fine.

If restoration fails, don't panic yet. Check if the backup service moved your data to cold storage, which takes hours to retrieve. Check if you're looking in the right location - many services organize backups by date or device.

Document what's not working and contact support. Keep taking new backups while you figure out the restore process.

The worst time to learn how your backup system works is when you desperately need it. Better to discover problems during routine testing than during an emergency.