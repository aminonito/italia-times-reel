# Reel #65 — A che età si va in pensione (mappa, 31/12/2026)

```python
STYLE = "mappa"
HEADER = "A CHE ETÀ SI VA IN PENSIONE"
SCENES = [
    [("Sai in quale regione si va in pensione prima?", 0.12), ("Tra Nord e Sud, quasi quattro anni di differenza.", 0.25)],
    [("Nel [2025|duemilaventicinque] gli uomini sono andati in pensione in media a [64|sessantaquattro] anni,", 0.05),
     ("le donne a più di [65.|sessantacinque.]", 0.25)],
    [("Primo il Trentino-Alto Adige:", 0.05), ("uomini a [62|sessantadue] anni e [3|tre] mesi,", 0.03),
     ("donne a [64.|sessantaquattro.]", 0.08), ("Sotto i [63|sessantatré] anche Veneto e Valle d'Aosta.", 0.25)],
    [("Al Sud, in Calabria, gli uomini escono a [66|sessantasei] anni e [2|due] mesi.", 0.08),
     ("In Umbria le donne arrivano a [67.|sessantasette.]", 0.25)],
    [("Perché?", 0.05), ("Al Nord carriere più continue e più pensioni anticipate.", 0.05),
     ("Al Sud più pensioni di vecchiaia, a [67|sessantasette] anni.", 0.25)],
    [("Esempio con le regole di oggi:", 0.05), ("chi lavora dai [20|venti] anni senza buchi", 0.02),
     ("arriva ai contributi per l'anticipata a quasi [63|sessantatré] anni.", 0.08),
     ("Con i buchi, si rischia di aspettare i [67.|sessantasette.]", 0.25)],
    [("Tu in che regione vivi? Scrivilo nei commenti.", 0.08), ("Salvalo e seguimi.", 0.3)],
]
import re
def tokens(cl):
    out = []
    for m in re.finditer(r"\[([^|\]]*)\|([^\]]*)\]|(\S+)", cl):
        if m.group(3): out.append((m.group(3), m.group(3)))
        else: out.append((m.group(1), m.group(2)))
    return out
```

```python
from mapstyle import *

class Clock:
    def __init__(self, words, a): self.w, self.a = words, a
    def __call__(self, prefix, nth=0, end=False):
        hits = [w for w in self.w if w[0].lower().startswith(prefix.lower())]
        if not hits: raise KeyError(prefix)
        w = hits[min(nth, len(hits) - 1)]
        return self.a + (w[2] if end else w[1])

IT = (12.4, 42.1)
NORD = (9.9, 45.4)
SUD = (14.9, 40.0)
F = "Fonte: CIV-INPS, Rendiconto sociale (dati 2025)"

def build(i, dur, a, words):
    T = Clock(words, a); sc = Scene(dur); sc.footer = F
    if i == 0:
        sc.camera((0, IT, 0.84), (dur, IT, 1.0))
        sc.scatter(70, a + 0.15, kind="person", size=30, dur=1.8, seed=7, accent=0.15)
        sc.hand("?", ("xy", 540, 700), T("prima"), size=260, rot=8)
        sc.badge("quasi 4 anni di differenza", (540, 1180), T("quasi"), color=RED, size=46)
    elif i == 1:
        sc.camera((0, IT, 1.0), (dur, IT, 1.05))
        sc.dim(a + 0.1, None, 0.45)
        sc.pill("Età media di pensionamento · 2025", (540, 430), a + 0.1)
        sc.hand("Uomini\n64 anni", ("xy", 300, 760), T("64"), size=112, color=BLUE, rot=-6)
        sc.hand("Donne\n65+ anni", ("xy", 780, 760), T("65"), size=112, color=YELLOW, rot=-6)
        sc.badge("limite di vecchiaia: 67 anni", (540, 1060), T("donne"), color=GREEN, size=44)
    elif i == 2:
        sc.camera((0, IT, 1.05), (T("Primo") + 0.6, (11.3, 46.2), 2.4), (T("63") - 0.3, NORD, 1.6), (dur, NORD, 1.65))
        sc.region("Trentino", T("Primo"), color=GREEN, alpha=110)
        sc.hand("Uomini 62 anni e 3 mesi", ("xy", 540, 460), T("62"), T("63") - 0.4, size=78, color=WHITE, rot=-4)
        sc.hand("Donne 64 anni", ("xy", 540, 1180), T("64"), T("63") - 0.4, size=84, color=YELLOW, rot=-4)
        sc.region("Veneto", T("Veneto"), color=GREEN, alpha=80)
        sc.region("Valle", T("Valle"), color=GREEN, alpha=80)
        sc.badge("Uomini sotto i 63 anni", (540, 1180), T("63"), color=GREEN, size=44)
    elif i == 3:
        sc.camera((0, NORD, 1.65), (T("Calabria") + 0.2, (16.2, 39.3), 2.3), (T("Umbria") - 0.8, (16.2, 39.3), 2.35), (T("Umbria") - 0.05, (12.5, 42.9), 2.3), (dur, (12.5, 42.9), 2.4))
        sc.region("Calabria", T("Calabria"), color=RED, alpha=110)
        sc.hand("Uomini\n66 anni e 2 mesi", ("xy", 380, 520), T("66"), T("Umbria") - 0.3, size=84, color=WHITE, rot=-5)
        sc.region("Umbria", T("Umbria"), color=YELLOW, alpha=110)
        sc.hand("Donne 67 anni", ("xy", 540, 1150), T("67"), size=96, color=YELLOW, rot=-5)
    elif i == 4:
        sc.camera((0, (12.5, 42.9), 2.4), (1.0, IT, 1.0), (dur, IT, 1.03))
        for r in ["Trentino", "Veneto", "Valle", "Lombardia", "Friuli", "Emilia", "Piemonte"]:
            sc.region(r, T("Nord"), color=GREEN, alpha=85)
        for r in ["Calabria", "Campania", "Sicilia", "Basilicata", "Puglia", "Sardegna"]:
            sc.region(r, T("Sud"), color=RED, alpha=85)
        sc.pill("Nord: più pensioni anticipate", (620, 650), T("Nord"))
        sc.pill("Sud: più pensioni di vecchiaia (67 anni)", (540, 1200), T("Sud"))
        sc.icons("factory", ["Milano", "Torino", "Venezia", "Bologna"], T("carriere"), step=0.12, size=52, color=WHITE)
    elif i == 5:
        sc.camera((0, IT, 1.03), (dur, IT, 1.08))
        sc.dim(a, None, 0.62)
        sc.pill("Regole 2026 · anticipata uomini: 42 anni e 10 mesi di contributi", (540, 420), a + 0.1, size=30)
        sc.hand("Inizio a 20 anni", ("xy", 540, 600), T("20"), size=90, color=WHITE, rot=-4)
        sc.hand("quasi 63 anni", ("xy", 540, 800), T("63"), size=120, color=GREEN, rot=-5)
        sc.badge("con i buchi: fino a 67 anni", (540, 1080), T("buchi", 1), color=RED, size=48)
    elif i == 6:
        sc.camera((0, IT, 1.08), (dur, IT, 0.92))
        sc.icons("pin", ["Bolzano", "Venezia", "Milano", "Torino", "Bologna", "Firenze", "Roma", "Napoli", "Bari", "Catanzaro", "Palermo", "Cagliari"],
                 a + 0.1, step=0.08, size=58, color=YELLOW)
        sc.hand("E tu?", ("xy", 540, 700), T("regione"), size=150, rot=-6)
        sc.cta(T("Salvalo"))
    return sc
```
