# Photos — automatic backup from phones

**English** | [Українська](README.uk.md) · [← Back to main docs](../README.md)

Photos and videos from the two family phones (Android) are copied to the server every night. The server sorts them into one shared folder by year and month, and they can be edited from the PC and viewed on the TV. Every few months the sorted folders are moved to an external hard drive.

No extra container is needed: a phone app writes to a Samba share, and a small script in the Samba container (CT 103) does the sorting.

## 1. How it works

```mermaid
flowchart LR
  P1["Phone 1<br/>DCIM/Camera"] -->|"FolderSync<br/>nightly, home Wi-Fi"| I1["_inbox/ihor"]
  P2["Phone 2<br/>DCIM/Camera"] -->|"FolderSync<br/>nightly, home Wi-Fi"| I2["_inbox/maryana"]
  P1 -.->|"Google Photos"| G[("Google cloud")]
  P2 -.->|"Google Photos"| G
  I1 --> S{{"sort-photos<br/>every 10 min"}}
  I2 --> S
  S --> Y["photos/YYYY/MM"]
  Y --> PC["PC: M:\photos<br/>view and edit"]
  Y --> TV["Jellyfin<br/>TV"]
  Y -.->|"every few months"| HDD[("External HDD")]
```

1. **FolderSync** on each phone copies new files from `DCIM/Camera` to the Samba share `photos-inbox`, each phone into its own subfolder. It runs every night at 03:00, only on the home Wi‑Fi and only while charging. It can also be started by hand at any time.
2. **Copy, not move.** Nothing is deleted on the phone. Google Photos keeps working as before and stays the offsite copy.
3. **`sort-photos`** runs every 10 minutes. It takes the new files from the inbox and moves them to `photos/YYYY/MM/` by the date the photo was **taken**. Photos from both phones end up in the same folders.
4. **The PC** sees the result as `M:\photos`; **the TV** sees it as the Jellyfin library **Photos**.
5. **Freeing up the phone** is a manual step: **Google Photos → Free up space**. It deletes only items that are already in the Google cloud, and by then they are on the server too.

## 2. Folder structure

```
/mnt/nvme-pool/media/photos/        → M:\photos on the PC, /media/photos in CT 101 and 103
├── 2024/
├── 2025/
├── 2026/
│   ├── 10/   PXL_20261009_065821362.jpg, …
│   └── 11/
├── _inbox/                         Samba share [photos-inbox]; .ignore (hidden from Jellyfin)
│   ├── ihor/                       written by phone 1
│   └── maryana/                    written by phone 2
└── _unsorted/                      leftovers that are not photos/videos; .ignore
```

Owner `media` (host UID 101000), mode `775`, the same as the rest of the media tree.

## 3. Server side

### Samba share for the phones

The phones log in as a separate Samba user `photos`. They see only the inbox, not the media, the backups or the sorted photos.

```ini
[photos-inbox]
   path = /media/photos/_inbox
   browseable = yes
   writable = yes
   valid users = photos media
   force user = media
   force group = media
   create mask = 0664
   directory mask = 0775
```

Creating the user (on the Proxmox host; the password is typed by you):

```bash
pct exec 103 -- useradd -M -s /usr/sbin/nologin photos
pct exec 103 -- smbpasswd -a photos
```

### Sorting script

`/usr/local/bin/sort-photos` in CT 103, run by cron as user `media` every 10 minutes (`/etc/cron.d/sort-photos`). Requires `libimage-exiftool-perl`.

| Rule | Why |
|---|---|
| Date = EXIF *DateTimeOriginal* → video *CreateDate* → file date | photos land in the month they were taken, not the month they were uploaded |
| Only `jpg/jpeg, heic/heif, png, dng, webp, gif, avif, mp4, mov, 3gp, mkv` | FolderSync uploads into temporary `*.tacitpart` files; they are never sorted |
| A file must be unchanged on the server for 2 minutes (`-cmin`) | do not touch a file that is still being written. The server time is used, because FolderSync sets the original photo date on the file |
| Same name, same content already in `YYYY/MM` → incoming copy deleted | no duplicates if a photo is uploaded twice or comes from both phones |
| Same name, different content → saved as `name_1.jpg` | nothing is overwritten |
| Any other file left in the inbox for a day → `_unsorted/` | interrupted uploads do not pile up in the inbox |

Every action is logged in `/var/log/sort-photos.log` (`OK`, `DUP removed`, `SKIP`, `UNSORTED`, `ERROR`).

```bash
# last actions
pct exec 103 -- tail -n 20 /var/log/sort-photos.log
# run now, without waiting for cron
pct exec 103 -- runuser -u media -- /usr/local/bin/sort-photos
```

<details>
<summary>Script source</summary>

```bash
#!/bin/bash
# Sort phone photos/videos from the inbox into /media/photos/YYYY/MM by capture date.
# Runs as user "media" from cron. Identical duplicates are dropped.
# Only known photo/video extensions are sorted. Anything else (e.g. temp files of
# interrupted uploads) is left alone and moved to /media/photos/_unsorted after 1 day.
set -u
cd / || exit 1
INBOX=/media/photos/_inbox
DEST=/media/photos
UNSORTED=/media/photos/_unsorted
LOG=/var/log/sort-photos.log
MEDIA_RE='.*\.(jpe?g|heic|heif|png|dng|webp|gif|avif|mp4|mov|3gp|mkv)$'

exec 9>/tmp/sort-photos.lock
flock -n 9 || exit 0

log() { echo "$(date '+%F %T') $*" >> "$LOG"; }

find "$INBOX" -regextype posix-extended -mindepth 2 -type f ! -name '.*' -cmin +2 \
     -iregex "$MEDIA_RE" -print0 |
while IFS= read -r -d '' f; do
  ym=$(exiftool -q -m -api QuickTimeUTC -d '%Y/%m' -s3 \
         -DateTimeOriginal -CreateDate -FileModifyDate "$f" 2>/dev/null |
       grep -m1 -E '^(19[89][0-9]|20[0-9]{2})/(0[1-9]|1[0-2])$')
  if [ -z "$ym" ]; then log "SKIP no date: $f"; continue; fi
  dir="$DEST/$ym"
  mkdir -p "$dir" || { log "ERROR mkdir $dir"; continue; }
  name=$(basename "$f")
  if [[ "$name" == *.* ]]; then base="${name%.*}"; ext=".${name##*.}"; else base="$name"; ext=""; fi
  target="$dir/$name"; n=0
  while [ -e "$target" ]; do
    if cmp -s "$f" "$target"; then rm -f "$f"; log "DUP removed: $f (= $target)"; continue 2; fi
    n=$((n+1)); target="$dir/${base}_$n$ext"
  done
  mv -n "$f" "$target" && log "OK $f -> $target"
done

# Leftovers that are not photos/videos (e.g. interrupted uploads), older than 1 day
find "$INBOX" -regextype posix-extended -mindepth 2 -type f -cmin +1440 \
     ! -iregex "$MEDIA_RE" -print0 |
while IFS= read -r -d '' f; do
  mkdir -p "$UNSORTED" && mv -n "$f" "$UNSORTED/" && log "UNSORTED $f -> $UNSORTED/"
done
```

</details>

## 4. Phone setup (FolderSync)

Tested on a Google Pixel 8 Pro with the Ukrainian interface. Menu names may differ slightly between versions. Repeat everything on the second phone; only the server folder changes (`/maryana` instead of `/ihor`).

### 4.1 Install and grant permissions

Install **FolderSync** (Tacit Dynamics) from Google Play; the free version with ads is enough. On first start it asks for permissions:

| Permission | Grant | Why |
|---|---|---|
| **All files access** | ✅ | read `DCIM/Camera`. A folder-only grant is not enough: the pair then fails with "File access permission not found" |
| **Local network** | ✅ | without it, new Android versions block access to `192.168.1.13` |
| **Location, "Allow all the time"**, precise | ✅ | Android shows the Wi‑Fi name only to apps with location access. Without it, the "home Wi‑Fi only" rule fails with "sync not allowed on this Wi‑Fi". Location must also be switched on in quick settings |
| **Media location** | ✅ | otherwise Android strips the GPS coordinates from the copied photos |
| **Battery optimisation off** | ✅ | otherwise Android may skip the night run |
| **Notifications** | ✅ | to see sync errors |
| Contacts, camera, microphone, USB storage | ❌ | not needed |

<img src="screenshots/foldersync-permissions.png" alt="FolderSync permissions" width="300">

### 4.2 Server account

**Accounts → +** → **SMB2/SMB3**:

| Field | Value |
|---|---|
| Name | `Home server` |
| Server | `192.168.1.13`, port `445` |
| User / password | `photos` / the password set with `smbpasswd` |
| Domain | empty |
| Share | `photos-inbox` (no slashes) |

Press **Test**, then save.

### 4.3 Folder pair

**Folderpairs → +**, then follow the wizard:

| Step | Value |
|---|---|
| Sync type | **To right folder** (one-way, phone → server). **Not** two-way |
| Left folder | **Device storage** → `DCIM/Camera` (`/storage/emulated/0/DCIM/Camera/`) |
| Right folder | **Home server** → `/ihor` (on the second phone `/maryana`) |
| Schedule | daily, start at **03:00** |
| Name | e.g. `Camera > Home server` |

<img src="screenshots/foldersync-summary.png" alt="Folder pair summary" width="300">

### 4.4 Pair settings

After saving, open the pair (pencil icon) and check every tab.

**Sync options:**

| Option | Value | Why |
|---|---|---|
| Sync deletions | ☐ off | **required**: otherwise files that the script moves out of the inbox could be deleted on the phone |
| Delete after transfer / Move files to target folder | ☐ off | we copy; the phone is cleaned with Google Photos |
| Use temp-file scheme | ✅ on | a file appears under its real name only when fully uploaded |
| Overwrite old files | **Never** | photos do not change |
| Conflicts | Skip file | — |
| **Rescan source files only if modified (ignore target deletion)** | ✅ **on** | **required**: otherwise every photo is uploaded again each night, because the script has moved it out of the inbox |
| Instant sync | ☐ off | nightly sync is enough. Turn it on if you want photos on the PC right after shooting |
| Copy files to time-stamped folder | ☐ off | — |

**Connection:** Wi‑Fi ✅; mobile data, Ethernet, VPN, roaming ☐; **allowed Wi‑Fi networks** = the exact name of the home network (no trailing comma; add both names if the router has separate 2.4/5 GHz networks); **sync only while charging** ✅; notifications only for errors.

**Filters:** exclude files whose **name starts with `.`**. These are Android's `.trashed-…` and `.pending-…` files.

### 4.5 Manual run and first sync

- To run a sync now: open the pair and press **▶ Sync**, or add a home-screen shortcut or widget for the pair.
- The first sync uploads the whole camera roll (about 9 GB / 900 files on the first phone). Keep the phone on the charger and on Wi‑Fi. The server sorts files in batches while the upload is running.
- If the upload is interrupted (Wi‑Fi off), just press **Sync** again: finished files are not uploaded twice, and the half-written temp file is replaced.

## 5. Freeing space on the phone

The phone is cleaned by hand, for example every few months together with the move to the external drive:

1. Make sure the last FolderSync run finished without errors.
2. **Google Photos → profile → Free up space.** Google deletes from the phone **only photos that are already backed up to the cloud**.

The photos stay in Google Photos (cloud copy), on the server and later on the external drive. Edits made on the PC do not reach Google Photos.

After a trip without Wi‑Fi, wait until Google Photos shows "Backup complete" before freeing space. If Google Photos uses **Storage saver**, the cloud keeps compressed copies; the originals are on the server only.

## 6. Viewing on the TV (Jellyfin)

**Dashboard → Libraries → Add Media Library**:

| Setting | Value |
|---|---|
| Content type | **Home Videos and Photos** |
| Display name | `Photos` |
| Folders | `/media/photos` |
| Display the photos, Enable real time monitoring | ✅ |
| Nfo, Save artwork into media folders | ☐ (Jellyfin must not write into the photo folders) |
| Trickplay, Chapter images | ☐ (saves CPU) |

![Library settings](screenshots/jellyfin-library-1.png)
![Library settings, images](screenshots/jellyfin-library-2.png)

- `_inbox/` and `_unsorted/` contain an empty `.ignore` file, so Jellyfin skips them.
- **Sorting:** in the library press **Sort** → **Name**, **Descending**. Years and months go newest first, and Pixel file names (`PXL_YYYYMMDD_HHMMSS`) are in shooting order. When the folders hold files from phones with different naming, use **Release date** (the EXIF date) instead. The choice is saved per profile and per device, so set it once on the PC and once on the TV.
- **Access:** **Dashboard → Users → user → Access**. Untick *Enable access to all libraries* and choose the libraries, e.g. hide Photos from the kids.

## 7. Moving to an external drive

Every few months:

1. On the PC open `M:\photos` and **copy** the finished months (e.g. `2026\08`–`2026\10`) to the external drive, keeping the `YYYY\MM` structure.
2. Check that the number of files and the total size match.
3. Delete those folders from `M:\photos`. Jellyfin removes them from the library on its own.

Never touch `_inbox`. The current month can stay on the server until the next move.

## 8. Limitations and notes

- **Home Wi‑Fi only.** The server is behind CGNAT, so phones sync only at home. Remote access is on the roadmap.
- **No server backup of photos.** The copies are: the phone until it is cleaned, Google Photos (the cloud) and the external drive. Between moves the full-quality originals are on the server NVMe only.
- **Do not downscale on the server.** Pixel shoots 12.5 MP by default; that is enough for a 4K TV (8.3 MP) and prints up to A3. Use 50 MP only for single shots. Videos take most of the space, so for everyday clips 1080p is enough.
- **HEVC 10-bit video** from the phone plays fine on the Samsung TV, but in a PC browser it may be transcoded on the CPU and stutter.
- **Explorer** may show an old folder state for a while; press **F5**.

## Changelog

| Date | Change |
|---|---|
| 2026-11-20 | Photo backup set up: FolderSync on the phones, Samba inbox, sorting script, Jellyfin library |
