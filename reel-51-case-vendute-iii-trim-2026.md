# Reel #51 — Case vendute III trimestre 2026 (mappa, 17/12/2026)

```python
STYLE = "mappa"
HEADER = "CASE VENDUTE · III TRIM 2026"
SCENES = [
    [("Sai dove si comprano più case in Italia, adesso?", 0.15), ("Te lo mostro sulla mappa.", 0.25)],
    [("Tra luglio e settembre sono state vendute oltre [174.000|centosettantaquattromila] case:", 0.05),
     ("lo [0,4%|zero virgola quattro per cento] in meno di un anno fa.", 0.25)],
    [("Il Nord-ovest pesa di più: una casa su tre,", 0.05), ("ma cala dello [0,6%.|zero virgola sei per cento.]", 0.1),
     ("Il Nord-est perde il [2,1%.|due virgola uno per cento.]", 0.25)],
    [("Il Sud invece cresce del [2%.|due per cento.]", 0.1), ("Centro quasi fermo, Isole meno [2%.|due per cento.]", 0.25)],
    [("In città corrono Genova, più [5,3%,|cinque virgola tre per cento,]", 0.05), ("e Roma, più [4,1%.|quattro virgola uno.]", 0.1),
     ("Milano frena: meno [5,8%.|cinque virgola otto per cento.]", 0.25)],
    [("Quasi un acquisto su due è con il mutuo,", 0.05), ("e il tasso medio sale al [3,64%.|tre virgola sessantaquattro per cento.]", 0.1),
     ("Su [140.000|centoquarantamila] euro in [25|venticinque] anni, circa [22|ventidue] euro al mese in più di un anno fa.", 0.25)],
    [("Tu dove compreresti casa? Scrivilo nei commenti.", 0.1), ("Salvalo e seguimi per altre mappe dei tuoi soldi.", 0.3)],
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
NW = (9.0, 45.0)
NE = (11.6, 45.6)
SUD = (15.6, 40.9)
CITY = (11.8, 42.6)
F = "Fonte: Agenzia Entrate-OMI, statistiche III trim. 2026"
NOVEST = ["Lombardia", "Piemonte", "Liguria", "Valle d'Aosta"]
NOREST = ["Veneto", "Friuli", "Trentino", "Emilia"]
SUDR = ["Campania", "Puglia", "Basilicata", "Calabria", "Molise", "Abruzzo"]
CENTRO = ["Lazio", "Toscana", "Umbria", "Marche"]

def build(i, dur, a, words):
    T = Clock(words, a); sc = Scene(dur); sc.footer = F
    if i == 0:
        sc.camera((0, IT, 0.82), (dur, IT, 1.0))
        sc.scatter(70, a + 0.2, kind="house", size=36, dur=1.8, seed=7)
        sc.hand("?", ("xy", 540, 700), T("mappa"), size=260, rot=8)
    elif i == 1:
        sc.camera((0, IT, 1.0), (dur, IT, 1.05))
        sc.scatter(120, a + 0.1, kind="house", size=28, dur=2.0, seed=11, accent=0.1)
        sc.dim(T("174.000") - 0.2, None, 0.35)
        sc.hand("174.207 case", ("xy", 540, 720), T("174.000"), size=120, rot=-6)
        sc.pill("luglio-settembre 2026", (540, 880), T("luglio"))
        sc.badge("−0,4% in un anno", (540, 1040), T("0,4%"), color=RED, size=50)
    elif i == 2:
        sc.camera((0, IT, 1.05), (0.9, NW, 2.0), (T("Nord-est") - 0.3, NW, 2.05), (T("Nord-est") + 0.6, NE, 2.0), (dur, NE, 2.05))
        for k, r in enumerate(NOVEST):
            sc.region(r, a + 0.4 + 0.1 * k, T("Nord-est"), color=YELLOW, alpha=100)
        sc.pill("Nord-ovest · 59.054 case", (540, 420), a + 0.5, T("Nord-est") - 0.1)
        sc.hand("1 su 3", ("xy", 330, 1080), T("una"), T("Nord-est") - 0.1, size=120, rot=-6)
        sc.badge("−0,6%", (780, 1080), T("0,6%"), T("Nord-est") - 0.1, color=RED, size=56)
        for k, r in enumerate(NOREST):
            sc.region(r, T("Nord-est") + 0.3 + 0.1 * k, color=RED, alpha=95)
        sc.pill("Nord-est · 33.162 case", (540, 420), T("Nord-est") + 0.2)
        sc.badge("−2,1%", (540, 1100), T("2,1%"), color=RED, size=64)
    elif i == 3:
        sc.camera((0, NE, 2.05), (1.1, SUD, 1.75), (T("Centro") - 0.2, SUD, 1.8), (T("Centro") + 0.8, IT, 1.05), (dur, IT, 1.08))
        for k, r in enumerate(SUDR):
            sc.region(r, a + 0.6 + 0.08 * k, color=GREEN, alpha=110)
        sc.badge("Sud +2,0% · 30.188 case", (540, 430), T("2%"), T("Centro") - 0.1, color=GREEN, size=46)
        for k, r in enumerate(CENTRO):
            sc.region(r, T("Centro") + 0.2 + 0.08 * k, color=BLUE, alpha=100)
        sc.pill("Centro +0,3%", (300, 1230), T("Centro") + 0.2)
        sc.region("Sicilia", T("Isole"), color=RED, alpha=95)
        sc.region("Sardegna", T("Isole") + 0.1, color=RED, alpha=95)
        sc.pill("Isole −2,0%", (780, 1230), T("Isole") + 0.1)
    elif i == 4:
        sc.camera((0, IT, 1.08), (0.8, CITY, 1.1), (dur, CITY, 1.1))
        sc.icon("pin", "Genova", T("Genova"), size=74, color=GREEN)
        sc.hand("Genova +5,3%", ("xy", 320, 740), T("5,3%"), size=86, color=GREEN, rot=-5)
        sc.icon("pin", "Roma", T("Roma"), size=74, color=GREEN)
        sc.hand("Roma +4,1%\n8.670 case", ("xy", 790, 1070), T("4,1%"), size=78, color=GREEN, rot=-5)
        sc.icon("pin", "Milano", T("Milano"), size=74, color=RED)
        sc.hand("Milano −5,8%", ("xy", 680, 430), T("5,8%"), size=86, color=RED, rot=-5)
        sc.pill("in calo anche Firenze −5,1% e Palermo −4,4%", (540, 1230), T("5,8%") + 0.3, size=34)
    elif i == 5:
        sc.camera((0, CITY, 1.1), (1.2, IT, 1.0), (dur, IT, 1.03))
        sc.dim(a + 0.2, None, 0.55)
        sc.prow(2, 1, (540, 560), a + 0.2, size=150, step=0.15)
        sc.pill("48% degli acquisti di privati con mutuo", (540, 720), T("mutuo"))
        sc.hand("3,64%", ("xy", 540, 860), T("3,64%"), size=140, rot=-5)
        sc.pill("tasso medio · era 3,35% un anno fa", (540, 990), T("3,64%") + 0.4)
        sc.badge("+22 € al mese*", (540, 1120), T("22"), color=RED, size=54)
        sc.pill("*esempio: 140.000 € · 25 anni · tasso fisso", (540, 1220), T("22") + 0.2, size=30)
    elif i == 6:
        sc.camera((0, IT, 1.03), (dur, IT, 0.92))
        sc.icons("pin", ["Milano", "Roma", "Napoli", "Palermo", "Genova", "Torino", "Firenze", "Bologna", "Bari", "Cagliari"],
                 a + 0.1, step=0.1, size=58, color=YELLOW)
        sc.hand("E tu?", ("xy", 540, 700), T("dove"), size=150, rot=-6)
        sc.cta(T("Salvalo"))
    return sc
```
