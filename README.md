# Latest Demo (31.05.88) — OKS Import Division & The Sunriders (100% Pure HTML5 Clone)

A 100% self-contained, zero-dependency HTML5 Canvas + Web Audio recreation of the classic 1988 Amiga OCS demo **"Latest Demo"** by **OKS Import Division & The Sunriders** (Code: Marvin The Sunrider · Music: T.S.M. The Sound Machine).

Reverse-engineered directly from the original Amiga executable (`OKS-LatestDemo`):
- **Dual 32-Color (`320×128`, 5-Bitplane) Logos** (`SUNRIDERS OF OKS I.D.` and `PLK 015425 C / 8000 MÜNCHEN 40`, IFF ByteRun1 RLE unpacked) with exact vertical bobbing, 3D cosine vertical flipping, and 2D rubber/jelly sine-wave distortion choreography.
- **Dual-Playfield 3D Cylinder Scroller** with the original `32×32` 3-bitplane golden/silver beveled font, per-scanline horizontal wave distortion, vertical bounce, all `#a`–`#e` scrolltext control codes, and the waving 16-line diamond-chain bar.
- **100% Original 68000 `SoundTracker V2` Music by T.S.M.** executed natively on an embedded pure-JS **Motorola 68000 CPU + Amiga Paula 8364** hardware audio chip emulator (`3,546,895 Hz` PAL clock, 4-channel DMA, L-R-R-L stereo, A500 low-pass filter) with all 62 KB of original PCM samples.
