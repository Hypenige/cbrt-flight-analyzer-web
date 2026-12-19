wine-tahoma.woff2 is the Tahoma clone from the Wine project (https://www.winehq.org), taken from Ubuntu's
fonts-wine package (fonts/tahoma.ttf). Copyright (c) 1993-2022 the Wine project authors. It is free software
under the GNU Lesser General Public License, version 2.1 or later: see wine-tahoma-LGPL-2.1.txt.

Changes: converted to WOFF2, and the embedded bitmap tables (BDF, EBDT, EBLC), VDMX and FFTM were removed so
browsers draw the outlines. The glyphs are unchanged. The original is in Wine's source (fonts/tahoma.sfd).

The web app uses the computer's own Tahoma when it has one (every Windows PC does) and this copy otherwise.
The Windows app uses Windows' Tahoma and ships no font.
