# Reel #54 — Stranieri in Italia, censimento 2025 (mappa-immigrazione, 20/12/2026)

Voce if_sara · 54,8 s (voce 50,4 s) · stile mappa · Metricool 20/12 07:00 (IG + YT Shorts + TikTok)

Fonte: ISTAT, Popolazione residente e dinamica demografica anno 2025 (17/12/2026) https://www.istat.it/comunicato-stampa/popolazione-residente-e-dinamica-demografica-anno-2025/

## script.py
```python
STYLE = "mappa"
HEADER = "STRANIERI · CENSIMENTO 2025"
SCENES = [
    [("Stranieri in Italia: dove aumentano?", 0.15), ("I nuovi dati ISTAT, sulla mappa.", 0.3)],
    [("A fine [2025|duemilaventicinque] i residenti stranieri sono quasi [5,5|cinque virgola cinque] milioni.", 0.1),
     ("Il [9,3%|nove virgola tre per cento] della popolazione.", 0.3)],
    [("In un anno, quasi [120.000|centoventimila] in più:", 0.05), ("più [2,2%.|due virgola due per cento.]", 0.15),
     ("Mentre gli abitanti totali calano.", 0.3)],
    [("Più di un terzo vive nel Nord-ovest,", 0.05), ("dove sono quasi [12|dodici] residenti su [100.|cento.]", 0.15),
     ("Al Sud poco più di [5,|cinque,]", 0.05), ("nelle Isole poco più di [4.|quattro.]", 0.3)],
    [("La Lombardia cresce più di tutte:", 0.05), ("oltre [23.000|ventitremila] stranieri in più.", 0.15),
     ("Ma il comune di Milano ne perde quasi [3.800.|tremilaottocento.]", 0.3)],
    [("In proporzione crescono di più Puglia, Campania e Sicilia:", 0.05), ("insieme, quasi un quarto dell'aumento.", 0.15),
     ("Napoli e Palermo, intorno al [5%.|cinque per cento.]", 0.3)],
    [("E sono più giovani:", 0.05), ("età media [37|trentasette] anni,", 0.05), ("contro [48|quarantotto] degli italiani.", 0.15),
     ("Un dato che pesa sul lavoro di domani.", 0.3)],
    [("Nella tua città lo vedi? Scrivilo nei commenti.", 0.1), ("Salvalo e seguimi per altre mappe.", 0.3)],
]
import re
def tokens(cl):
    out = []
    for m in re.finditer(r"\[([^|\]]*)\|([^\]]*)\]|(\S+)", cl):
        if m.group(3): out.append((m.group(3), m.group(3)))
        else: out.append((m.group(1), m.group(2)))
    return out
```

## scenes.py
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
NO = ["Piemonte", "Valle", "Lombardia", "Liguria"]
SUD = ["Abruzzo", "Molise", "Campania", "Puglia", "Basilicata", "Calabria"]
ISOLE = ["Sicilia", "Sardegna"]
PNO = (8.9, 45.1)
PSUD = (12.6, 39.9)
PMID = (14.8, 39.6)
F = "Fonte: ISTAT, popolazione residente al 31/12/2025 (dati del 17/12/2026)"

def build(i, dur, a, words):
    T = Clock(words, a); sc = Scene(dur); sc.footer = F
    if i == 0:
        sc.camera((0, IT, 0.84), (dur, IT, 1.0))
        sc.scatter(70, a + 0.2, kind="person", size=30, dur=1.6, seed=21)
        sc.hand("?", ("xy", 540, 760), T("dove"), size=260, rot=8)
        sc.pill("Censimento ISTAT · nuovi dati", (540, 1180), T("nuovi"))
    elif i == 1:
        sc.camera((0, IT, 1.0), (dur, IT, 1.05))
        sc.scatter(120, a + 0.1, kind="person", size=28, dur=2.0, seed=33, accent=0.1)
        sc.hand("5,5 milioni", ("xy", 540, 620), T("5,5"), size=120, rot=-6)
        sc.badge("9,3% della popolazione", (540, 1030), T("9,3%"), color=RED, size=48)
        sc.pill("residenti con cittadinanza straniera", (540, 1180), T("residenti"))
    elif i == 2:
        sc.camera((0, IT, 1.05), (dur, IT, 1.1))
        sc.dim(a, None, 0.5)
        sc.hand("+120.000", ("xy", 540, 650), T("120.000"), size=150, rot=-5)
        sc.badge("+2,2% in un anno", (540, 880), T("2,2%"), color=GREEN, size=50)
        sc.prow(5, 0, (540, 1040), a + 0.3, size=90, step=0.08)
        sc.pill("abitanti totali: -36.110", (540, 1190), T("Mentre"))
    elif i == 3:
        sc.camera((0, IT, 1.1), (T("Nord") - 0.3, PNO, 2.0), (T("Sud") - 0.4, PNO, 2.0), (T("Sud") + 0.6, PSUD, 1.25), (dur, PSUD, 1.3))
        for r in NO: sc.region(r, T("Nord"), T("Sud") - 0.2, color=YELLOW, alpha=105)
        sc.hand("più di 1 su 3", ("xy", 540, 470), T("terzo"), T("Sud") - 0.2, size=96, rot=-5)
        sc.badge("quasi 12 su 100 residenti", (540, 1180), T("12"), T("Sud") - 0.2, color=RED, size=44)
        for r in SUD: sc.region(r, T("Sud"), color=BLUE, alpha=100)
        for r in ISOLE: sc.region(r, T("Isole"), color=GREEN, alpha=100)
        sc.hand("Sud 5,2%", ("xy", 760, 560), T("5,"), size=100, color=WHITE, rot=-5)
        sc.hand("Isole 4,3%", ("xy", 330, 1020), T("4."), size=100, color=YELLOW, rot=-5)
    elif i == 4:
        sc.camera((0, PSUD, 1.3), (0.9, "Lombardia", 2.4), (T("Milano") - 0.3, "Lombardia", 2.5), (T("Milano") + 0.4, "Milano", 3.2), (dur, "Milano", 3.3))
        sc.region("Lombardia", a + 0.6, color=GREEN, alpha=95)
        sc.hand("+23.529", ("xy", 540, 480), T("23.000"), T("Milano") - 0.1, size=120, rot=-6)
        sc.pill("stranieri in più in Lombardia", (540, 1180), T("stranieri"), T("Milano") - 0.1)
        sc.icon("pin", "Milano", T("comune"), size=90, color=RED)
        sc.badge("Comune di Milano: -3.812 (-1,4%)", (540, 1180), T("perde"), color=RED, size=42)
    elif i == 5:
        sc.camera((0, "Milano", 3.3), (1.1, PMID, 1.7), (dur, PMID, 1.8))
        sc.region("Puglia", T("Puglia"), color=GREEN, alpha=110)
        sc.region("Campania", T("Campania"), color=GREEN, alpha=110)
        sc.region("Sicilia", T("Sicilia"), color=GREEN, alpha=110)
        sc.badge("quasi 1/4 dell'aumento", (540, 470), T("quarto"), color=GREEN, size=46)
        sc.icon("pin", "Napoli", T("Napoli"), size=80, color=YELLOW)
        sc.icon("pin", "Palermo", T("Palermo"), size=80, color=YELLOW)
        sc.hand("circa +5%", ("xy", 420, 800), T("5%"), size=96, rot=-5)
    elif i == 6:
        sc.camera((0, PMID, 1.8), (1.0, IT, 1.0), (dur, IT, 1.04))
        sc.dim(a, None, 0.55)
        sc.hand("37 anni", ("xy", 300, 640), T("37"), size=120, rot=-5)
        sc.pill("età media stranieri", (300, 780), T("37"))
        sc.hand("48 anni", ("xy", 790, 640), T("48"), size=120, color=WHITE, rot=-5)
        sc.pill("età media italiani", (790, 780), T("48"))
        sc.pill("una popolazione più giovane", (540, 1000), T("lavoro"))
    elif i == 7:
        sc.camera((0, IT, 1.04), (dur, IT, 0.92))
        sc.icons("pin", ["Milano", "Roma", "Napoli", "Palermo", "Torino", "Genova", "Bologna", "Bari", "Firenze", "Cagliari"],
                 a + 0.1, step=0.1, size=58, color=YELLOW)
        sc.hand("E tu?", ("xy", 540, 700), T("vedi"), size=150, rot=-6)
        sc.cta(T("Salvalo"))
    return sc
```
