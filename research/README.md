# Research directory

Original investigation notes. These documents describe _how_ we know what we
know — methods, evidence, dead ends, and open questions — as opposed to the
`docs/` directory, which states what we know.

## Contents

| Document                                         | Subject                                                                                                       |
| ------------------------------------------------ | ------------------------------------------------------------------------------------------------------------- |
| [firmware-extraction.md](firmware-extraction.md) | Getting the controller's software off the device: what's confirmed, what's ruled out, and the remaining paths |
| [fcc-filings.md](fcc-filings.md)                 | The product family's public FCC exhibits and what they reveal                                                 |
| [patents.md](patents.md)                         | The DTV+ system patent as architecture documentation                                                          |

## Method note

All live-device work behind these documents followed the same discipline:

- **Read-only.** No write-class, reset-class, or firmware-class endpoint was
  ever called. (The one exception discussed in the text —
  `check_updates.cgi` — was analysed but not run.)
- **Rate-limited.** The controller's HTTP server allows two concurrent
  sessions and wedges on bursts. All probing was strictly sequential, one
  request at a time, `Connection: close`, with multi-second spacing
  (8 s for the careful captures). Treat 1 request/second as the absolute
  ceiling.
- **Fail-stop.** The device crashes on its own schedule (see
  [../docs/errors-and-known-issues.md](../docs/errors-and-known-issues.md)).
  Any unresponsiveness = stop, power cycle, resume.

If you extend this research, keep the same discipline and document probes
the same way (endpoint, result, byte count, hash).
