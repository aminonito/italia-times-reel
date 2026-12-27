# Reel #61 — Nati in Italia 2025 con almeno un genitore straniero (mappa-immigrazione, 27/12/2026)

Voce im_nicola · 47,7 s · stile mappa · Metricool 27/12 07:00 (IG + YT Shorts + TikTok)

## script.py
```python
STYLE = "mappa"
HEADER = "NATI IN ITALIA · 2025"
SCENES = [
    [("Sai dove nascono più bambini con almeno un genitore straniero?", 0.15), ("Te lo mostro sulla mappa.", 0.25)],
    [("Nel [2025|duemilaventicinque] in Italia sono nati quasi [356.000|trecentocinquantaseimila] bambini,", 0.05), ("il minimo di sempre.", 0.15),
     ("Oltre [80.000|ottantamila] hanno almeno un genitore straniero:", 0.05), ("più di uno su cinque.", 0.25)],
    [("Al Nord sono il [31%:|trentuno per cento:]", 0.05), ("quasi uno su tre.", 0.1),
     ("Al Centro, circa uno su quattro.", 0.25)],
    [("Nel Mezzogiorno, il [10%:|dieci per cento:]", 0.05), ("tre volte meno che al Nord.", 0.25)],
    [("In una classe di [20|venti] bambini,", 0.05), ("al Nord circa [6|sei] hanno almeno un genitore straniero.", 0.05), ("Al Sud, [2.|due.]", 0.25)],
    [("Ma le nascite calano per tutti:", 0.05), ("con genitori entrambi stranieri, meno [3,1%.|tre virgola uno per cento.]", 0.05),
     ("Entrambi italiani, meno [4,8%.|quattro virgola otto.]", 0.05), ("Crescono solo le coppie miste.", 0.25)],
    [("Nella tua città lo vedi? Scrivilo nei commenti.", 0.1), ("Segui ITALIA TIMES per altre mappe.", 0.3)],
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
NORD = ["Piemonte", "Valle", "Lombardia", "Trentino", "Veneto", "Friuli", "Liguria", "Emilia"]
CENTRO = ["Toscana", "Umbria", "Marche", "Lazio"]
SUD = ["Abruzzo", "Molise", "Campania", "Puglia", "Basilicata", "Calabria", "Sicilia", "Sardegna"]
PN = (10.6, 45.0); PC = (12.3, 42.9); PSUD = (14.3, 39.9)
F = "Fonte: ISTAT, Natalità e fecondità 2025 (21/10/2026)"

def build(i, dur, a, words):
    T = Clock(words, a); sc = Scene(dur); sc.footer = F
    if i == 0:
        sc.camera((0, IT, 0.84), (dur, IT, 1.0))
        sc.scatter(70, a + 0.2, kind="baby", size=34, dur=1.8, seed=7, accent=0.22)
        sc.hand("?", ("xy", 540, 760), T("mappa"), size=260, rot=8)
    elif i == 1:
        sc.camera((0, IT, 1.0), (dur, IT, 1.05))
        sc.dim(T("Oltre") - 0.2, None, 0.35)
        sc.hand("356.000 nati", ("xy", 540, 560), T("356.000"), size=110, rot=-6)
        sc.pill("minimo storico", (540, 700), T("minimo"))
        sc.prow(5, 1, (540, 930), T("Oltre"), size=150, kcolor=YELLOW, step=0.12, kind="baby")
        sc.badge("più di 1 su 5 · 22,6%", (540, 1140), T("cinque"), color=RED, size=46)
    elif i == 2:
        sc.camera((0, IT, 1.05), (T("Nord") + 0.6, (10.9, 44.2), 1.55), (dur, (11.6, 43.6), 1.5))
        sc.regions(NORD, T("Nord"), color=YELLOW, alpha=110)
        sc.badge("NORD 31,2%", (540, 460), T("31"), color=RED, size=56)
        sc.pill("quasi 1 su 3", (540, 570), T("quasi"))
        sc.regions(CENTRO, T("Centro"), color=BLUE, alpha=110)
        sc.badge("CENTRO 24,7%", (540, 1150), T("Centro"), color=(40, 110, 200), size=50)
    elif i == 3:
        sc.camera((0, (11.6, 43.6), 1.5), (T("Mezzogiorno") + 0.7, (14.6, 40.0), 1.45), (dur, (14.6, 40.0), 1.5))
        sc.regions(SUD, T("Mezzogiorno"), color=GREEN, alpha=110)
        sc.badge("MEZZOGIORNO 10%", (540, 460), T("10"), color=(30, 140, 80), size=54)
        sc.hand("3 volte meno\ndel Nord", ("xy", 560, 1130), T("tre"), size=86, color=WHITE, rot=-5)
    elif i == 4:
        sc.camera((0, (14.6, 40.0), 1.5), (1.0, IT, 1.0), (dur, IT, 1.02))
        sc.dim(a, None, 0.55)
        sc.pill("esempio: classe di 20 bambini", (540, 430), a + 0.1)
        sc.hand("NORD", ("xy", 540, 560), T("Nord"), size=80, color=WHITE, rot=0)
        sc.prow(10, 3, (540, 680), T("Nord"), size=86, step=0.05, kind="baby")
        sc.prow(10, 3, (540, 790), T("Nord") + 0.5, size=86, step=0.05, kind="baby")
        sc.hand("SUD", ("xy", 540, 930), T("Sud"), size=80, color=WHITE, rot=0)
        sc.prow(10, 1, (540, 1050), T("Sud"), size=86, step=0.05, kind="baby", kcolor=GREEN)
        sc.prow(10, 1, (540, 1160), T("Sud") + 0.3, size=86, step=0.05, kind="baby", kcolor=GREEN)
        sc.footer = "Calcolo d'esempio su dati ISTAT 2025 (31,2% e 10%)"
    elif i == 5:
        sc.camera((0, IT, 1.02), (dur, IT, 0.95))
        sc.dim(a, None, 0.5)
        sc.pill("nati 2025 rispetto al 2024", (540, 430), a + 0.1)
        sc.badge("genitori stranieri  −3,1%", (540, 600), T("stranieri"), color=RED, size=50)
        sc.badge("genitori italiani  −4,8%", (540, 800), T("italiani"), color=RED, size=50)
        sc.badge("coppie miste  +4,2%", (540, 1000), T("Crescono"), color=(30, 140, 80), size=50)
    elif i == 6:
        sc.camera((0, IT, 0.95), (dur, IT, 0.9))
        sc.icons("pin", ["Milano", "Torino", "Bologna", "Firenze", "Roma", "Napoli", "Bari", "Palermo", "Cagliari", "Venezia"],
                 a + 0.1, step=0.1, size=58, color=YELLOW)
        sc.hand("E nella\ntua città?", ("xy", 540, 720), a + 0.2, size=130, rot=-6)
        sc.cta(T("Segui"), "Salvalo.")
    return sc
```
