# Vilniaus BASIC – ZX ROM (klonui)

`vbasic-64k.rom` – 64 KB ROM ZX Spectrum klonui: lietuviškas Vilniaus BASIC
(BK-0010-01, 1986), libvbasic biblioteka. ROM puslapiai renkami kaip ZX
+2A / +3 (0x7FFD bitas 4 ir 0x1FFD bitas 2), todėl zxeve jį paleidžia kaip
+2A modelį.

- Puslapiai 0–2 – įkrova ir suspausta (zx0) Vilniaus BASIC programa, kuri
  įjungus per ~2,4 s išpakuojama į RAM bankus.
- Puslapis 3 – 48K BASIC ROM (Amstrad; jo paprogramės – klaviatūra, garsas,
  magnetofonas).

zxeve: Mašina → Vilniaus BASIC arba mygtukas „BASIC“. Dar kartą paspaudus
mygtuką – įprastas ZX Spectrum.

Tikroje aparatūroje: 27C512 EPROM, A14 = 0x7FFD bitas 4, A15 = 0x1FFD
bitas 2 (sklendė kaip +2A / +3).

Spectrum ROM – Amstrad nuosavybė (žr. `roms/README.copyright`): platinti
galima, parduoti – ne.
