# Media Organiser

Media Organiser tidies a folder of films, TV episodes and music into a neat library, with the names that Plex,
Jellyfin, Emby and Kodi understand straight away.

For example, `Avatar.2009.1080p.BluRay.x264.mkv` in your downloads becomes
`Movies\Avatar (2009)\Avatar (2009).mkv`, and `Breaking.Bad.S01E02.mkv` becomes
`Series\Breaking Bad\Season 01\Breaking Bad - S01E02.mkv`.

This page is where test versions are shared. It is a test version: thank you for trying it!

## Download

1. Click **Releases** on the right of this page (or [go straight to the newest version](../../releases/latest)).
2. Under **Assets**, click the file that ends in **.zip** to download it.
   (You can ignore the `.sig` file - the app uses it to check that the download is genuine.)
3. Unzip it into a folder of its own, for example `Documents\Media Organiser`.
4. Double-click **MediaOrganiser.exe**. Nothing needs to be installed.

If Windows says **"Windows protected your PC"**, click **More info**, then **Run anyway**.
Windows shows this for new programs it does not know yet.

Keep MediaOrganiser.exe in the folder you unzipped it to. Its settings belong to that place.

## Your files are safe

- The app never deletes anything on its own. Spare copies and anything it is unsure about go to a
  **Holding** folder inside your library, and only you decide what happens to them there.
- **History & Undo** (top right in the app) can put back every file that was moved.
- Try it on a **copy** of some of your films first, not on your only copy.

## How to use it

1. **Folder to tidy**: the folder with your downloads or messy files.
2. **Your library folder**: where the tidy library should go (an empty folder is fine).
3. **Library style**: the app you watch with (Plex, Jellyfin, Emby or Kodi). It decides how files are named.
4. Follow the bar under the folders. It always shows the next step and the button to press:
   **Scan**, then **Confirm titles**, then **Pick copies**, then **Move files**.
5. Hover over any status in the list to see what will happen to that file.

## New versions

- Each new version is listed under **Releases**, newest at the top, with a short note of what changed.
- The app updates itself: once a day it looks here for a newer version and asks you before installing it.
  It checks that the download is genuine, keeps your settings and choices, and restarts.
  **Settings > Check for updates** looks straight away; **Settings > What's new** shows what changed.
- Updating by hand works too: download the new zip and unzip it into the **same folder**, replacing the old
  MediaOrganiser.exe. (Beta 3 and older cannot update themselves - update those once by hand.)
- The version before an update is kept beside the app as **MediaOrganiser.old.exe** - start that one if the
  new version gives you trouble. Older versions also stay on the Releases page.
- The version you have is shown at the top of the app window.

## Tell us what you think

Found something that does not work? Have an idea, or just a comment? Click the one that fits - a short form
opens with a few simple questions (you need a free GitHub account to post):

- [Something is not working](../../issues/new?template=1-something-is-not-working.yml)
- [An idea or wish](../../issues/new?template=2-an-idea-or-wish.yml)
- [A comment or question](../../issues/new?template=3-a-comment-or-question.yml)

You can also see what others have already reported under [Issues](../../issues)
(on a phone it may be under **More** at the top of the page).

Everything posted under Issues can be seen by anyone, so please do not include personal details.
If you are asked for **diagnostics** (Settings > Save diagnostics puts a zip on your Desktop), do not post
that zip here - it holds your file names. Send it only the way you are told.

## Privacy

The app keeps its logs on your own PC and never sends your files. It goes online only to:

- look up film and series titles on The Movie Database (TMDb) - with your own free key - and songs on MusicBrainz (covers from its Cover Art Archive);
- recognise songs by their sound, if you link AcoustID in Settings (only a sound fingerprint and the song's length);
- ask this page once a day whether a newer version exists (nothing about you or your files is sent);
- send a short report after each look-up, **only if you say Yes** to "Help improve Media Organiser?" (names it
  could not find, errors, counts and timings; paths only below the scanned folder; kept 90 days).
  **See what is sent** shows a report first, and Settings > Configuration turns it off.
