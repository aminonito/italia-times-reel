# Reel #56 — L'Italia dell'assegno unico (22/12/2026, mappa)

```python
STYLE = "mappa"
HEADER = "L'ITALIA DELL'ASSEGNO UNICO"
SCENES = [
    [("Sai in quale regione l'assegno unico per figlio è più alto?", 0.15), ("Te lo mostro sulla mappa.", 0.3)],
    [("Nei primi nove mesi del [2026|duemilaventisei] l'INPS ha pagato [15|quindici] miliardi di euro.", 0.1),
     ("In media, [177|centosettantasette] euro al mese per ogni figlio.", 0.3)],
    [("Ma la mappa si divide.", 0.1), ("A giugno, al Sud e nelle Isole la media era di [189|centottantanove] euro.", 0.1),
     ("Al Nord, [166.|centosessantasei.]", 0.3)],
    [("Il massimo è in Calabria:", 0.08), ("[198|centonovantotto] euro per figlio.", 0.3)],
    [("Il minimo in Valle d'Aosta e in provincia di Bolzano:", 0.08), ("[155|centocinquantacinque] euro.", 0.3)],
    [("Perché? L'importo dipende dall'ISEE.", 0.1), ("Senza ISEE, circa [58|cinquantotto] euro.", 0.08),
     ("Nella fascia più bassa, [227.|duecentoventisette.]", 0.1), ("E lì c'è più della metà dei figli.", 0.3)],
    [("Con due figli, tra Calabria e Bolzano la differenza media supera i [1.000|mille] euro l'anno.", 0.3)],
    [("Tu in che regione vivi? Scrivilo nei commenti.", 0.1), ("Segui ITALIA TIMES: ogni giorno una mappa sui tuoi soldi.", 0.3)],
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
NORD = ["Piemonte", "Valle d'Aosta", "Lombardia", "Trentino", "Veneto", "Friuli", "Liguria", "Emilia"]
SUD = ["Abruzzo", "Molise", "Campania", "Puglia", "Basilicata", "Calabria", "Sicilia", "Sardegna"]
ALPI = (9.4, 46.0)
F = "Fonte: INPS, Osservatorio assegno unico 2026"

def build(i, dur, a, words):
    T = Clock(words, a); sc = Scene(dur); sc.footer = F
    if i == 0:
        sc.camera((0, IT, 0.82), (dur, IT, 1.0))
        sc.scatter(60, a + 0.2, kind="coin", size=34, dur=1.8, seed=8)
        sc.hand("?", ("xy", 540, 720), T("mappa"), size=260, rot=8)
    elif i == 1:
        sc.camera((0, IT, 1.0), (dur, IT, 1.06))
        sc.scatter(110, T("l'INPS"), kind="person", size=28, dur=2.0, seed=12, accent=0.15)
        sc.hand("15 miliardi", ("xy", 400, 1040), T("15"), size=110, rot=-7)
        sc.pill("gennaio-settembre 2026", (400, 900), T("15"), size=34)
        sc.pill("In media 177 € al mese per figlio", (540, 1190), T("177"))
    elif i == 2:
        sc.camera((0, IT, 1.06), (dur, IT, 1.0))
        for r in SUD: sc.region(r, T("Sud"), color=GREEN, alpha=95)
        sc.hand("Sud e Isole\n189 €", ("xy", 800, 1060), T("189"), size=84, rot=-6)
        for r in NORD: sc.region(r, T("Nord"), color=BLUE, alpha=95)
        sc.hand("Nord\n166 €", ("xy", 250, 470), T("166"), size=84, color=YELLOW, rot=-6)
        sc.pill("Media per figlio · giugno 2026", (540, 1200), T("giugno"))
    elif i == 3:
        sc.camera((0, IT, 1.0), (T("Calabria") - 0.1, "Calabria", 2.4), (dur, "Calabria", 2.55))
        sc.region("Calabria", T("Calabria"), color=YELLOW, alpha=110)
        sc.icon("pin", "Catanzaro", T("Calabria") + 0.3, size=70, color=YELLOW)
        sc.hand("198 €", ("xy", 330, 700), T("198"), size=150, rot=-7)
        sc.badge("Il valore più alto d'Italia", (540, 1190), T("198") + 0.3, color=GREEN, size=40)
    elif i == 4:
        sc.camera((0, "Calabria", 2.55), (1.4, ALPI, 2.0), (dur, ALPI, 2.1))
        sc.region("Valle d'Aosta", T("Valle"), color=RED, alpha=120)
        sc.icon("pin", "Aosta", T("Valle") + 0.2, size=64, color=RED)
        sc.icon("pin", "Bolzano", T("Bolzano"), size=64, color=RED)
        sc.hand("Aosta\n155 €", ("xy", 260, 1000), T("155"), size=90, color=WHITE, rot=-5)
        sc.hand("Bolzano\n155 €", ("xy", 800, 560), T("155") + 0.25, size=90, color=WHITE, rot=-5)
        sc.badge("43 € in meno della Calabria", (540, 1190), T("155") + 0.6, color=RED, size=40)
    elif i == 5:
        sc.camera((0, ALPI, 2.1), (1.3, IT, 1.0), (dur, IT, 1.04))
        sc.dim(a + 0.3, None, 0.55)
        sc.pill("L'importo dipende dall'ISEE", (540, 440), T("dipende"))
        sc.hand("senza ISEE\n≈ 58 €", ("xy", 290, 640), T("58"), size=88, color=WHITE, rot=-5)
        sc.hand("ISEE più basso\n227 €", ("xy", 740, 850), T("227"), size=88, rot=-5)
        sc.prow(10, 5, (540, 1010), T("metà"), size=80, step=0.06)
        sc.pill("51% dei figli nella fascia più bassa", (540, 1190), T("metà") + 0.4)
    elif i == 6:
        sc.camera((0, IT, 1.04), (1.0, (12.6, 42.7), 0.9), (dur, (12.6, 42.7), 0.88))
        sc.region("Calabria", a, color=YELLOW, alpha=100)
        sc.icon("pin", "Bolzano", a + 0.1, size=60, color=RED)
        sc.icons("person", [(16.2, 39.6), (16.6, 39.6)], T("due"), step=0.15, size=60, color=YELLOW)
        sc.icons("person", [(11.0, 46.15), (11.6, 46.15)], T("due") + 0.3, step=0.15, size=60, color=WHITE)
        sc.hand("≈ 1.030 €\nl'anno", ("xy", 560, 820), T("1.000"), size=120, rot=-6)
        sc.pill("43 € × 2 figli × 12 mesi · medie, esempio", (540, 1190), T("1.000") + 0.3, size=34)
    elif i == 7:
        sc.camera((0, (12.6, 42.7), 0.88), (dur, IT, 0.92))
        sc.icons("pin", ["Milano", "Roma", "Napoli", "Palermo", "Bari", "Torino", "Firenze", "Cagliari", "Catanzaro", "Bolzano"],
                 a + 0.1, step=0.1, size=58, color=YELLOW)
        sc.hand("E tu?", ("xy", 540, 700), T("regione"), size=150, rot=-6)
        sc.cta(T("Segui"), "Seguici.")
    return sc
```
