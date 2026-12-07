# SmileTransfer

Transfer files from one screen to a webcam, via **animated QR codes**, with **no network at all**.

A single self-contained HTML page, only public CDN dependencies, zero backend. Built for the
cases where two machines can't talk to each other directly: an isolated workstation, an air gap,
a VPN that cuts off the local network, USB sticks disallowed. The file crosses the gap as light,
from a screen to a camera.

**Live:** https://artenl.github.io/SmileTransfer/

## Usage

Open `index.html` in a recent browser (or use the live link above).

- **Send tab** — pick a file, adjust the settings, *Start broadcast*. The page shows a loop of
  QR codes cycling through. Use *Fullscreen* for a clearly readable code. This tab works
  everywhere, including over `file://`.
- **Receive tab** — *Start camera*, then point it at the sending screen. The grid fills up as
  packets arrive; once everything is in, integrity is checked (CRC32) and the download fires.

### The camera needs a secure context

A browser only grants webcam access over **HTTPS** or on **localhost**. A plain `file://`
double-click therefore blocks the Receive tab. Two options:

```bash
# From the page's folder:
python3 -m http.server 8000
# then open http://localhost:8000/
```

or serve the page over HTTPS (GitHub Pages above), which fixes it for good.

## Settings

| Setting | Effect |
|---|---|
| Packet size | Smaller = less dense QRs, easier to read, but more frames |
| Speed | Frames per second of the loop |
| Error correction | L / M / Q / H — raise toward H when lighting or angle are poor |

If scanning struggles: lower the packet size or speed, raise the error correction, and back the
camera off a little (often sharper at 30–40 cm than pressed against the screen).

## Protocol

Each QR code carries one line of ASCII text, fields separated by `|`. Two frame types:

```
Header:  QRX1H | <sid> | <numPackets> | <totalSize> | <crc32hex> | <fileNameBase64>
Data:    QRX1D | <sid> | <index>      | <dataBase64>
```

- `sid` — session id (4 chars), so two transfers don't get mixed up.
- The sender **loops** continuously over the whole frame set and re-injects the header
  regularly, so the receiver catches any missed packets on later passes.
- The receiver reassembles the file once it has every index, then verifies the CRC32.

## Throughput and limits

This is low-density optics: count on a few KB to a few tens of KB usefully (text, config, a
zipped skill). For large files a normal network transfer is orders of magnitude faster —
SmileTransfer only earns its keep when no digital channel exists between the two machines.

## Dependencies

- [qrcode-generator](https://github.com/kazuhikoarase/qrcode-generator) — QR generation
- [jsQR](https://github.com/cozmo/jsQR) — reading QRs from the webcam feed

Loaded from jsDelivr. For fully offline use, download those two files next to `index.html` and
point the two `<script>` tags at them.
