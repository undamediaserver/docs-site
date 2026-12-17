---
title: "NDI® sources"
description: "Receive NDI sources from vMix, OBS, NDI cameras and other software on your network, and publish them as Unda streams you can watch, restream, record and send to TV."
---

# NDI® sources

[NDI®](https://ndi.video/) carries video and sound between computers and
cameras on a local network: vMix, OBS (with the DistroAV plugin), NDI cameras
and NDI's own tools all send it. Unda receives an NDI source as a
[pull input](/guide/pull-inputs) and publishes it as a stream, so you can
watch it on the player page, restream it, record it, send it to a
[TV output](/guide/udp) or a [multi-channel bundle](/guide/mpts), or rank it
among a channel's [inputs](/guide/channel-inputs).

NDI® is a registered trademark of Vizrt NDI AB. Unda uses NDI's own library,
under NDI's licence: [ndi.video](https://ndi.video/).

## What you need

- **Unda installed as a service on a 64-bit Intel or AMD Linux server**, on
  the same network as the NDI sources. The [installer](/guide/install) adds
  NDI support by itself: Unda's companion program `unda-ndi`, NDI's library
  and Avahi's client library, which NDI needs (`--no-ndi` leaves them out).
  On a server installed before, run the install command again.
- **Or Unda in Docker on a 64-bit Intel or AMD Linux machine**, installed
  with the installer's `--docker` and no domain: its image carries NDI
  support, and that setup shares the machine's network (with a domain,
  Docker's own network hides NDI's announcements).
- **On Windows**, run Unda in WSL with mirrored networking, so it sees the
  PC's networks ([Unda on Windows](/guide/windows)). Docker Desktop's own
  network hides NDI's announcements from the container: use WSL instead.
- **Not available** on servers with other processors (ARM): NDI publishes no
  Linux library for them. The dashboard
  says so when you look for NDI sources there.
- The **Professional**, **TV Station** or **Broadcast** package (licence feature `pull`).
  Operators, admins and owners add NDI sources.

## Add an NDI source

1. Turn the sender's NDI output on: in vMix, the NDI output of the mix or of
   an input; in OBS with DistroAV, **Tools → DistroAV NDI Settings → Main
   Output**; on a camera, its NDI setting.
2. In the dashboard, open **Broadcast → Pull inputs** and click **Find NDI
   sources**. Unda lists the sources it finds, each with the computer it is
   on.
3. Pick one. Unda fills in its address (`ndi://` and the source's name, for
   example `ndi://STUDIO-PC (vMix - Output 1)`), a stream name and the
   computer's address. Change the stream name if you like, then click **Add
   pull input**.

The stream is live within a few seconds.

### When a source isn't listed

Unda looks for sources three ways: NDI's own discovery on the network, a scan
of the private network on each of the server's network cards (it knocks on
TCP port 5960, which every NDI computer answers on; at most 1,024 addresses a
card, never public ones), and the computers you name. If a source is missing:

- type its computer's IP address in **Computers to ask directly** and click
  **Find NDI sources** again (up to 16 addresses, IP addresses only, not
  names);
- check the sender's firewall: on Windows, allow vMix or OBS on private
  networks when Windows Firewall asks;
- check that the server and the sender are on the same network, or on
  networks routed to each other.

The addresses are saved with the input, and Unda asks those computers each
time it connects.

## What Unda does with it

- **Pictures** keep the source's size and frame rate and are encoded to
  H.264, at most 8 Mb/s, a keyframe every 2 seconds and no B-frames, so
  [Low latency](/guide/webrtc) viewers see them in order. Interlaced pictures
  are deinterlaced.
- **Sound** is encoded to AAC. A source without sound gets silence, so
  players and TV outputs always have a sound track.
- **Lip sync:** each picture is paired with its own sound. Measured from a
  test source, the sound came within 4 ms of its picture.
- **CPU:** the server's processor encodes every NDI input. On a recent Mac,
  OBS's 1280×720 30 fps output took about a third of one core; a 1080p
  source or a slower server takes more. **Server → Status** shows the real
  figure once it runs.

## When the sender stops

If the source goes away (the sender closes its output, the network drops),
Unda holds the stream, with its last picture, for 10 seconds (**Hold when the
source drops**, on the input), then ends it, and a channel using it as an
input switches to its next one. Unda keeps trying, and the stream comes back
by itself when the source returns.

## Over the internet

NDI is made for local networks. For a sender in another building or city,
send SRT instead: vMix and OBS both do, and Unda takes it directly
([SRT](/guide/srt)).

## What has been checked

See [What works with Unda](/guide/compatibility#sending-to-unda). If your
NDI equipment is marked "should work", tell us what it is and we can test
it with you.
