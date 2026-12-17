---
title: "Squeeze-back ads and the news crawler"
description: "Run ad breaks where the programme shrinks into a box and an advertiser's frame fills the screen, and a news crawler along the bottom of the picture, on 24/7 and live channels."
---

# Squeeze-back ads and the crawler

Two ways to put more on screen without stopping the programme:

- **Squeeze-back ads.** During a break the programme shrinks into a box and
  an advertiser's frame (a picture or a video) fills the rest of the screen.
  After the last ad the programme grows back to full screen. Viewers keep
  hearing the programme the whole time.
- **The crawler.** A line of text moves from right to left in a band along
  the bottom of the picture, like a news ticker.

Both are drawn into the channel's picture, so viewers see them everywhere the
channel goes: the web player, apps, restreams to YouTube or Facebook, and TV
outputs.

## Which channels can have them

- **24/7 channels** (see [24/7 channels](/guide/playout)): the **Graphics**
  tab on the channel's page (the logo, the crawler and the ads), and
  **Squeeze-back** and **Crawler** buttons on its on-air card.
- **Live channels whose inputs are in Seamless mode** (see
  [Channel inputs](/guide/channel-inputs)): the **Graphics** tab on the
  stream's page (the crawler and the ads). They are drawn on every source the channel shows: the
  live encoder, a pulled stream or the backup playlist.

A live channel in **Direct** mode sends its encoder's picture as it is, so
it can't have either. Switch its inputs to Seamless first.

The channel's owner (a client running their own channel) and the server's
staff can add ads, run breaks and set the crawler.

## Ads

An ad is a frame the size of the picture with a see-through box where the
programme goes:

- **A picture (PNG)**, up to 16 MB.
- **A video (MOV)**, up to 4 GB. Export it as **ProRes 4444** or
  **QuickTime Animation**: those keep the transparency. If your program asks
  what kind of alpha, choose straight (unmatted). The video's own sound
  is never used, and its frame rate is changed to the channel's.

Both must be **1920×1080 or 1280×720** (16:9). Other sizes are refused with
the sizes to export. A 1280×720 ad on a 1080p channel plays, but looks soft:
the Graphics tab says so.

### Adding them

On the **Graphics** tab, under **Ads**, drop the files on **Add ads** or
click **choose files**.

- Unda finds the programme's box from the frame's transparency. For a video
  it looks at how the frame is once its artwork is in place, so the artwork
  may slide or fade in.
- For a frame without transparency, click **Mark the box** and drag the box
  into place, or drag a corner to make it bigger or smaller (it keeps 16:9),
  or type where it goes. The preview shows the channel's picture in the box.
  The ad can't play until its box is marked.
- Videos go up in pieces. If the connection breaks, choose the same file again
  and the upload carries on from where it stopped. An unfinished upload is
  listed with **Cancel** and is kept for a day.

Each channel keeps up to 50 ads of its own. The server's staff can also add
**shared ads**, which any channel may use: they drop them on **Into the
shared ads**, on any channel's Graphics tab.

The ads' files are kept in the `ads` folder of the server's data folder
(`/var/lib/unda/state/ads` with the installer, `/data/state/ads` in the
Docker volume). The server's [backups](/guide/install#8-backups-and-upgrades)
carry the pictures (up to 128 MB of them, the newest first), not the videos:
those are too large. Keep your original videos, or copy that folder too, as
you do with your media files.

### Running a break

1. Click **Squeeze-back** on a 24/7 channel's on-air card, or open a live
   channel's **Graphics** tab.
2. Add the ads in the order they play, and give each a length: **15 s**,
   **30 s**, **1 min** or **2 min**. A video shorter than its length plays
   again; a longer one is cut.
3. Click **Start squeeze-back**.

The programme moves into the first ad's box in about a second, and each ad
follows the one before. **Next ad** moves on before an ad's time is up, and
**End now** brings the programme back to full screen at once. Whatever is on
air when the break ends (the next playlist item, or another live source) is
what comes back.

During a break the channel's logo stays on and the crawler is hidden.

### A break at a point in a programme

A playlist item can start breaks by itself: open the item in the playlist
(on a 24/7 channel, or a live channel's backup playlist), then under
**Squeeze-back breaks** click **Add a squeeze-back break**. Give the point
in the file where it starts, like `0:23:10` (counted as the in and out points
are), and its ads with their lengths, then **Save playlist**.

The break starts when the programme reaches that point on air. It doesn't
run if the programme came on air after that point (joined part-way, after a
restart or a skip), nor while another break is on. An ad removed since, or
without a programme box, is left out, and the channel's events say so.

### With an ad break for an ad inserter (SCTE 35)

When a channel's TV outputs send ad cues, its Overview has an **Ad break**
card (see [Ad breaks](/guide/restreaming#ad-breaks-scte-35)): an ad inserter downstream
replaces the programme for the break. Viewers of the channel itself (the web
player, apps, restreams) don't get those ads. To give them ads too, tick
ads under **Squeeze-back on the channel's own picture** before **Start ad
break**: they come on around the programme when the break leaves it (after
the 4-second pre-roll) and share the break's length. **End now** ends them
too, and a break withdrawn before it began never shows them.

### Proof for advertisers

Every ad that went on air is listed with when it started, how long it played
and whether the break was ended early.

- On a 24/7 channel: the **As-run log** tab, **Ads only**, then **Download
  CSV**.
- On a live channel: **Ads played** at the bottom of the Graphics tab,
  **Download the list (CSV)**.

The ads list also shows how often each ad played today and when it last
played.

## The crawler

On the **Graphics** tab, under **Crawler**:

- **Text from:**
  - **Typed**: one item a line, up to 50 lines.
  - **Text file**: a plain `.txt` file, one item a line, up to 64 KB. Upload
    a new one whenever the news changes.
  - **News feeds (RSS)**: the addresses of up to three RSS or Atom feeds,
    from any news site. Click **Add another feed** for the second and third.
    Unda reads them every 5 minutes and shows the newest 5 to 30 headlines of
    each: all of the first feed, then the second, then the third. A headline
    two feeds share is shown once. If a feed stops answering, the card says
    why, its last headlines stay, and the other feeds carry on. Only
    addresses on the public internet are read.

    New headlines follow when the ones on the screen have gone round, so keep
    the lists short: at Normal speed 15 headlines take about 5 minutes to go
    round, 30 about 10.

  The items go round in order, separated by a dot.
- **Text size**: Small, Medium or Large. It follows the picture's height.
- **Speed**: Slow, Normal or Fast. That is about 38, 26 or 19 seconds for a
  letter to cross the screen.
- **Colours**: the band's and the text's, and an optional **label** box on
  the left (such as NEWS) with its own colour. Take a ready colour, or click
  **Any colour** for your station's own.
- **Shows on**: the places the channel's picture comes from. Untick one to
  keep the crawler off while it is on air, for example a live programme that
  has its own graphics. A 24/7 channel lists its filler between programmes
  (and its live input, if it has one); a live channel in Seamless mode lists
  its live encoder, backup encoder, pull stream, playlist or looped video,
  and slate.

To keep the crawler off one programme, open it in the playlist and tick
**Hide the crawler while it plays**. It shows as **no crawler** on the
programme's row. This works in a 24/7 channel's playlist and in a live
channel's backup playlist.

When the crawler is kept off, its text stops where it is. When it shows
again, it carries on from there, so no headline is skipped. The
**Graphics** tab says when it is off the picture for this reason, and the
on-air card's button reads **Crawler: on, hidden now**.

The preview shows the crawler on the channel's picture as you change it.
Set **Crawler** to **On** and click **Save** to put it on air. The
**Crawler** button on a 24/7 channel's on-air card switches it on and off
without changing its settings.

The crawler draws the Latin alphabet, accented letters included (as in French
or Spanish), numbers, punctuation and the euro sign. A character its font
doesn't have, such as a letter of another alphabet, shows as `?`.
