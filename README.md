## Richard Murray

Heritage computing researcher — rural Québec, Canada. I diagnose, repair and
document Z80/CP/M-era computer systems on real hardware, working in French
(VOF — *version originale française*) with Claude (Anthropic) as day-to-day
co-author and lab partner.

### Current work — Zorton Utilities (2026)

Reproducible software archaeology on a real Z80 machine (RC2014 Zed Pro II):

- **Found, proved and fixed a data-corrupting bug shipped worldwide since 1992**
  in UNZIP for CP/M — 34 years old, still present in current distributions. The
  corrupting write addresses were computed analytically before patching;
  validated on 214 files, then on real hardware.
- **Zorton Utilities** — a French-language diagnostic and certification suite
  for Z80/CP/M machines: hardware health tests (UART loopback, LCD, RTC, RAM,
  ROM, disk surface), a Norton-style disk cartographer (ATLAS), machine-readable
  hardware "DNA" descriptions, and keystroke capture/replay for reproducible
  bug reports.
- **A display standard for CP/M full-screen tools** — the termcap CP/M never
  had, with *measured* (not assumed) terminal geometry and timing calibrated by
  experiment on the real machine.

→ Main repository: [**zorton-utilities**](https://github.com/rmurray484/zorton-utilities)
→ Case studies (in French): [bugs found, proved and fixed on real hardware](https://github.com/rmurray484/zorton-utilities/tree/main/docs/etudes-de-cas)
→ Games: [**cpm-jeux**](https://github.com/rmurray484/cpm-jeux) — Zudoku, a French-language
sudoku with proven-unique puzzles (MIT), running on the real machine

### Verified upstream contributions (co-authored with Claude)

| Project | Contribution | Status |
|---|---|---|
| Mesa RADV | [#15302](https://gitlab.freedesktop.org/mesa/mesa/-/issues/15302) — driver heap corruption | **Fixed in Mesa 26.0.5** |
| llama.cpp | [#22128](https://github.com/ggml-org/llama.cpp/issues/22128) — Vulkan/RADV heap corruption (Navi 21) | Closed |
| llama.cpp | [#22127](https://github.com/ggml-org/llama.cpp/issues/22127) — prompt-cache logging | Closed |
| smartmontools | [#564](https://github.com/smartmontools/smartmontools/issues/564) — Seagate IronWolf drivedb fix | Closed |
| z80pack | [#559](https://github.com/udo-munk/z80pack/issues/559) — netsrv.c monitoring endpoint | Open |
| FreeRDP | [#12708](https://github.com/FreeRDP/FreeRDP/issues/12708) — Windows 11 logon-info backport | Open |

### Background

8 years as Linux operations analyst for the Québec provincial government
(2010-2018), including mainframe CICS/MQS infrastructure — 5 of those years
embedded as the Linux expert at the Ministry of Health & Social Services.
30+ years of hands-on IT and electronics. Amateur radio VA2RFC.

Previously: **Colossus** — a colossal, self-funded vintage-computing data
preservation effort, run in parallel with a team of 30+ Claude instances.
Archived in 2026. It left behind the upstream contributions above, and the
hardest lesson of the trade: **one human governs one AI well.** Today's work
applies that lesson — one machine, one AI, everything proven and public.

### En français

Je travaille en **VOF — version originale française** : mes logiciels naissent
en français, comme si le développement du Z80 n'avait jamais arrêté chez nous.
Zorton Utilities : diagnostics et certification pour machines Z80/CP/M,
documentation et données ouvertes pour la communauté rétro francophone.

### Contact

richard@colossus-ia.org — Québec, Canada
