---
title: Why your SRT feed stops every 71 minutes
description: "An SRT feed that breaks every 71 minutes and comes back when you reconnect it is usually SRT's clock and a latency set far too long. How to spot it, and the one number to check."
date: "2026-12-13"
---

# Why your SRT feed stops every 71 minutes

*13 December 2026 · UndaMedia*

A TV station sent its channel to a provider over SRT. Every hour or so the
provider's picture broke up, then stopped. Someone paused the output and
started it again, and everything was fine, for about another hour. The
station's log showed the same pattern for days: each manual restart came a few
minutes after the connection had been up for **71 minutes and 35 seconds**.

That number is the clue. If you run SRT links, it is worth knowing.

## Where 71 minutes 35 seconds comes from

Every SRT packet carries a timestamp: the microseconds since the connection
started, in a 32-bit field. A 32-bit counter of microseconds runs out after
2³² µs, which is 4,295 seconds, or **71 minutes 35 seconds**. Then it starts
again from zero.

SRT is designed for this. Senders and receivers handle the wrap all the time,
and on a normal link nobody notices. A fault that keeps coming back 71 minutes
35 seconds after a connection starts means something on the link doesn't
handle it, and the restart only "fixes" it because a new connection starts its
clock at zero again.

## The cause here: a latency of 34 seconds

The station's output address ended in `latency=2000000`. Whoever wrote it meant
2 seconds. FFmpeg's SRT option counts latency in microseconds, so in an FFmpeg
command that is right. But in an `srt://` address for Unda and libsrt's own
tools, `latency` is in **milliseconds**: 2,000,000 ms is more than half an hour.

SRT agrees the latency during the handshake in a 16-bit field of milliseconds,
which holds at most 65,535. The 2,000,000 wrapped around to 33,920: the link
ran with a latency of **33.9 seconds**.

We rebuilt the link in our lab with libsrt 1.5.7, the reference SRT library, as
the receiver, and a sender whose clock started 40 seconds before the wrap:

- **At 33.9 s latency** the receiver stopped acknowledging and delivering
  packets the moment the clock wrapped. Its log showed play times off by 71
  minutes, then "No room to store incoming packet" as its buffer filled. 43
  seconds later the sender gave up on every packet as too late, about 1,140
  every 5 seconds, and none were sent again.
- **At 2 s latency** the same receiver ran straight through the wrap without
  losing anything.

That matched the station's dashboard to the letter: "13,261 packets in the
last minute given up as too late · nothing resent". The station changed the
address to `latency=2000`, and the output ran 10 hours without a restart,
through eight more clock wraps.

## A second fault at the same mark

The same number turned up once before, on the receiving side. A channel's SRT
encoder "lost its picture" for about 4 seconds every 72 minutes. That one was
in the SRT library Unda uses to receive: during the wrap it misread one timing
reply as 71 minutes early and corrected its clock by 4.3 seconds. We fixed it
in that library in November, and the fix shipped in version 0.1.50.

Two different faults, one number. When you see 71 minutes, look at the clock
first.

## What to check on your own links

1. **Time the fault from the connection's start.** If it comes back 71 to 80
   minutes after each reconnect, and a restart always clears it, suspect the
   clock wrap.
2. **Check the latency's unit.** In an `srt://` address, `latency=2000` is 2
   seconds. A value in the thousands of seconds is almost always microseconds
   written where milliseconds belong.
3. **Keep latency sensible.** A few times the link's round trip is enough:
   500 to 2,000 ms covers most links between continents. More latency doesn't
   make a link safer past that point, and at tens of seconds the receiver we
   tested stopped at the wrap.
4. **Watch what the sender reports.** Packets "given up as too late" with
   nothing resent mean the receiver has stopped answering, not that the
   network is losing them.

## What Unda does about it

Unda already shows the latency each SRT link agreed with its receiver. From
version 0.1.51, the next release, it also:

- marks a latency of 30 seconds or more as **Latency far too long**, and says
  it stops the link every 71 minutes;
- refuses a new or changed SRT address whose `latency` can't fit the
  handshake, naming the value and suggesting `latency=2000`;
- refuses options it doesn't read, so a typo such as `lalency=800` is caught
  when you save instead of running silently on the default.

See [SRT](/guide/srt) for SRT in Unda, and [Restreaming](/guide/restreaming)
for sending SRT to a provider.
