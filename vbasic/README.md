# Vilniaus BASIC 1.2.1 – ZX ROM

Lietuviškas **Vilniaus BASIC** (BK-0010-01, ROM 1986.07.24) ZX Spectrum
kompiuteryje **vietoj originalaus ROM**. Įjungus iškart rodomas legendinis
užrašas „БЕЙСИК (ВИЛЬНЮС,1986.07.24)“ ir „OK“ – galima rašyti programas.
Interpretatorius – biblioteka libvbasic 1.2.1: skaičiavimai sutampa su tikru
BK (DEC dvigubas tikslumas, 16 skaitmenų), klaidų paaiškinimai lietuviškai.

Ant tikros geležies dar neišbandyta – tik emuliatoriuje.

## Failai

| Failas | Kas |
|---|---|
| `vbasic-64k.rom` | ROM, 64 KB: puslapiai 0–2 – įkrova ir suspausta (zx0) BASIC programa, puslapis 3 – 48K BASIC ROM (Amstrad; jo paprogramės – klaviatūra, garsas, magnetofonas) |

## Paleidimas zxeve

Meniu **Mašina → Vilniaus BASIC** arba mygtukas **BASIC** įrankių juostoje.
zxeve įkelia ROM kaip +2A modelį (puslapiai renkami kaip +2A / +3). Įjungus
programa per ~2,4 s išpakuojama į RAM bankus. Atgal į įprastą ZX Spectrum –
dar kartą paspaudus mygtuką.

## Klavišai

| Klavišas | Veiksmas |
|---|---|
| ENTER | eilutė / komanda |
| CAPS SHIFT + 5 / 8 / 7 | žymeklis ← / → / ↑ (BK eilutės redaktorius) |
| DELETE | ištrinti simbolį |
| EDIT (CAPS SHIFT + 1) | paskutinė eilutė (BK „ВС“) |
| CAPS SHIFT + 9 | žingsnis (BK „ШАГ“) |
| CAPS SHIFT + SPACE | STOP (BREAK) |

## Trumpai apie kalbą

```
10 FOR I=1 TO 5
20 PRINT I, SQR(I)
30 NEXT
RUN
```

- Viena komanda eilutėje (kaip BK-0010-01); `LIST`, `EDIT`, `RENUM`, `AUTO`.
- Grafika: `CLS`, `COLOR`, `PSET`, `LINE`, `CIRCLE`, `PAINT`, `DRAW`.
- Magnetofonas: `CSAVE` / `CLOAD`, `SAVE` / `LOAD` (ZX juosta, BK failų formatu).
- Sveikieji kintamieji `A%` ir konstantos `1%` – greičiausi.

## Licencijos

libvbasic – Apache 2.0 (c) 2026 Donatas. Kirilicos šriftas – BK-0010
monitoriaus ROM. Spectrum ROM – Amstrad nuosavybė (žr.
`roms/README.copyright`): platinti galima, parduoti – ne.

Tikroje aparatūroje: 27C512 EPROM, A14 = 0x7FFD bitas 4, A15 = 0x1FFD
bitas 2 (sklendė kaip +2A / +3).
