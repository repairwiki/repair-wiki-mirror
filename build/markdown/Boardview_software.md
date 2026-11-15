---
title: "Boardview software"
pageid: 9864
revid: 14306
kind: other
source: "https://repair.wiki/w/Boardview_software"
history: "https://repair.wiki/index.php?title=Boardview_software&action=history"
permalink: "https://repair.wiki/index.php?oldid=14306"
last_edited: "2026-11-14T15:07:26Z"
contributors:
  - "NoPowerFix Bench"
anonymous_edits: 0
categories:
  - "Software"
infobox:
licence: "CC BY-SA 3.0, https://creativecommons.org/licenses/by-sa/3.0/"
snapshot: "2026-11-15"
generated: true
---

# Boardview software

  - Boardview software** opens boardview files. A boardview file is the layout of a circuit board: where each part sits, where each pin is and which net it belongs to. Most repair work at board level starts by finding the part on the board and the same part on the schematic, so many viewers also open the schematic PDF next to the board.

- Disclosure: the editor who wrote this page works on one of the listed programs, NoPowerFix Board Viewer. See the talk page.*

## What a boardview file is
A boardview file stores the part positions, pin positions and net names of one board. It is not the schematic. The file format depends on the board maker and on the tool that made it. Some formats are open, some are encrypted and only open in one viewer.

## Viewers
Facts are from each maker's own page, as of 14 November 2026.

| Name | Price | Platforms | Formats named by the maker | Schematic PDF | Source |
| --- | --- | --- | --- | --- | --- |
| OpenBoardView | Free, open source | Cross platform | Not listed on the official site | Not stated |  |
| FlexBV | Free edition (watermarked) and paid licence, single licence $229 USD on the official page | Windows 10/11 64-bit, macOS, Linux x86_64 | 40+ formats, the page names Altium, KiCad, Allegro, ODB++, IPC-2581, IPC-D-356, GenCAD, Gerber, XZZ, ASUS .fz and Samsung .cad | Linked schematic in the paid edition, the page says the free edition has no PDF viewer |  |
| NoPowerFix Board Viewer | Free public beta, Microsoft Store | Windows 10 (1809 or later) and Windows 11, 64-bit | Test_Link and BRD2 .brd, Eagle .brd, BVR/BVR3, GenCAD .cad, ASC, CAST .cst, Apple BoardView .bv, KiCad, Altium ASCII, IPC-D-356, IPC-2581, ODB++, also inside zip, 7z or rar. Encrypted files (XZZ .pcb, ASUS .fz, Tebo .tvw) are not supported in the beta | Any PDF, side by side with the board |  |

### Other viewers
These are also used in repair shops. Their details were not checked against an official page yet, please add them with a source: BoardViewer (boardviewer.net), Nexus BoardViewer, ZXW, WuXinJi, XinZhiZao, Borneo.

## Notes
- Boardview files and schematics belong to the board maker. Viewers do not come with them.
- A viewer shows what is in the file. It does not find the fault for you, you still measure the board.
- Format support changes between versions, so check the maker's page before you rely on this table.

## References
[^1]
[^2]
[^3]
</references>

[^1]: <ref name="obv">OpenBoardView, official site: https://openboardview.org/ , retrieved 14 November 2026.
[^2]: FlexBV6, official page: https://pldaniels.com/flexbv6/ , retrieved 14 November 2026.
[^3]: NoPowerFix Board Viewer, official page: https://nopowerfix.com/board-viewer/ , retrieved 14 November 2026. Maker's own page.
