# Obscure Systems Games DB for MiSTer - Casio Loopy

Collection of Casio Loopy software for MiSTer.

The original Japanese cartridge images match the MAME components in big-endian format. English translations are in their own folder. Puppy Love Story has been verified against its official BPS patch. Both the standard and optional 4x Pay versions of [I Want a Room in Loopy Town!](https://romhack.ing/database/content/entry/OQbppucYT2G-VK8-M6W-lQ/i-want-a-room-in-loopy-town-english-translation) have been applied independently to the verified original ROM and match the BPS patch output CRC32s.

### How to install after the database is published

Add the following entry to `downloader.ini` on the root of your MiSTer SD card and run MiSTer Downloader or Update All.

```ini
[ajgowans/osgdb-loopy]
db_url = https://raw.githubusercontent.com/ajgowans/osgdb-loopy/db/db.json.zip
```
