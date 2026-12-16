# Changelog

All notable changes to this repository are listed here. Each release gets its
own DOI on Zenodo; the concept DOI in the README always points to the latest.

## [Unreleased]

### Added
- TCP diagram template: optional congestion window and threshold boxes (VC and Umbral / cwnd and
  ssthresh) outside each host's table, turned on per exercise. Students write a value only in the
  tick where it changes; the rows below show the current value faded. They are saved, exported and
  printed with the exercise, and the example uses them (slow start, ssthresh = 8, cwnd from 1 to 2).
- TCP: the byte stream and its windows (`tcp-byte-stream`, sessions 3.3 and 3.4): a step-by-step
  simulation where the file, the sender window, the network, the receive buffer and the receiving
  application share one byte axis, with Kurose's state variables explained at every step, the
  sequence diagram in ticks and the table of segments. Nine scenarios: sliding window, zero window,
  retransmission timer, fast retransmit, lost ACK, slow start and congestion avoidance,
  min{cwnd, rwnd}, fast recovery and timeout under congestion control. Source in
  `src/tcp-byte-stream` (engine tested by `test_motor.js`).
- TCP diagram template: timers (drawn on a host's time line in half-tick steps, created by clicking
  the line between two ticks or from a segment's bar, with start, duration, label and colour;
  overlapping timers get their own lane), a colour for each arrow or timer (a palette that adapts to
  the dark theme, or any colour), labels that no longer overlap when two segments cross in the same
  tick, and a button to hide the side panel. The example now includes the RTO of the data segment.
  Based on changes by Marino Tejedor.
- TCP diagram template (`tcp-diagram-template`, session 3.3): the blank worksheet of the TCP
  exercises in the browser, one row per tick with the segment fields (SN, AN, Flags, W, MSS, Data) on
  each side and the two time lines. Segments arrive half a tick after they leave and can be marked as
  lost, labelled, reversed or deleted; exercises are saved in the browser, exported and imported as
  JSON and printed on A4. Source in `src/tcp-diagram-template`.
- Reliable data transfer: rdt2.0, rdt2.1 and rdt2.2 (`reliable-data-transfer`, session 3.2), the
  stop-and-wait versions for a channel with bit errors and no losses (no timer): ACK/NAK, a corrupted
  reply that makes rdt2.0 deliver a duplicate, the one-bit sequence number of rdt2.1 and the duplicate
  ACK of rdt2.2, with four scenarios and prediction questions on the sender's reaction to each reply.
- Acknowledgment of the University of Alcalá project UAH/EV1827 in the README and in the
  Zenodo metadata (`notes` in `.zenodo.json`).
- Browser cache: cache or server? (`http-cache`, session 2.3): decision tree, sequence
  diagram and cache table for a page visited several times, with exercises. Source in
  `src/http-cache` (engine tested by `test_motor.js`).
- Cookies: state on top of HTTP (`http-cookies`, session 2.3): decision tree, sequence
  diagram with Cookie/Set-Cookie/Referer, cookie store and what each server knows, for several
  sites visited several times (expiry, session cookies, third-party tracking), with exercises.
  Source in `src/http-cookies` (engine tested by `test_motor.js`).
- Topic 3, transport layer (`03-transport-layer`).
- Which socket? UDP and TCP demultiplexing (`transport-demultiplexing`, session 3.1): socket table
  of a server receiving segments from several clients, UDP by (IP_D, PD) and TCP by the 4-tuple
  with welcome and connection sockets, replies with swapped ports, ephemeral ports, deck scenarios,
  prediction mode and exercises. Source in `src/transport-demultiplexing` (engine tested by
  `test_motor.js`).
- UDP checksum step by step (`udp-checksum`, session 3.1): one's complement sum of 16-bit words
  column by column with the carry wrapping around, both receiver checks, and bit errors in the channel
  (single-bit errors detected, compensating pairs not), with exercises. Source in `src/udp-checksum`
  (engine tested by `test_motor.js`).
- The UDP datagram and its pseudo-header (`udp-datagram`, session 3.1): header fields, Length and
  maximum sizes (65 527 B, 65 507 B over IPv4), the 12-byte pseudo-header built from the IPv4 header,
  and the IP → protocol → port cascade, with exercises. Source in `src/udp-datagram`.
- Reliable data transfer: stop-and-wait, GBN and SR (`reliable-data-transfer`, session 3.2):
  space-time diagram over a channel that loses, corrupts or delays packets (click on any packet or ACK),
  sender and receiver windows with sequence numbers modulo 2^k, timers, the book's scenarios (Fig. 3.16,
  3.22, 3.26), a sender utilization calculator, prediction mode and exercises. What the visible slides
  do not cover (maximum window for k-bit sequence numbers, windows that are too large, Fig. 3.27, and a
  channel that reorders) is grouped as an extension. Source in `src/reliable-data-transfer` (engine tested by `test_motor.js`).

### Removed
- Speaker notes and presenter window of the DNS step by step source
  (`src/dns-step-by-step`); the build now matches the published files.

## [0.1.0] - 2026-10-10

DOI: [10.5281/zenodo.23285665](https://doi.org/10.5281/zenodo.23285665)

### Added
- Repository created from the visualizations published on
  [edelahozuah.github.io](https://edelahozuah.github.io/docencia/ar1/)
  (topics 1 and 2 of Network Architecture I, 2026/27):
  14 visualizations, each in Spanish and English.
- `catalog.yml` with titles, descriptions, summaries, concepts and formulas.
- Modular source and build scripts of the delay diagram, persistent HTTP and
  DNS step by step, and the design template of the delay lab.
- `index.html` catalogue page, generated by `scripts/build_index.py`.
- `scripts/check.py`: validates the catalogue and the HTML files.
