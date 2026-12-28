# Reel #62 — I 4 contratti d'affitto (neon, 28/12/2026)

```python
STYLE = "neon"
HEADER = "I CONTRATTI D'AFFITTO"
SCENES = [
    [("Cerchi casa in affitto?", 0.1), ("In Italia non esiste un solo contratto:", 0.05), ("ce ne sono quattro.", 0.3)],
    [("Il più comune è il canone libero.", 0.1), ("Dura quattro anni,", 0.05), ("più quattro di rinnovo automatico.", 0.3)],
    [("Poi c'è il canone concordato:", 0.05), ("tre anni più due, con affitto fissato da accordi locali.", 0.1),
     ("Nei comuni ad alta tensione abitativa,", 0.05), ("la cedolare secca scende dal [21%|ventuno] al [10%.|dieci per cento.]", 0.3)],
    [("Per esigenze temporanee c'è il transitorio:", 0.05), ("al massimo [18|diciotto] mesi.", 0.1),
     ("Per gli studenti universitari,", 0.05), ("da [6|sei] a [36|trentasei] mesi.", 0.3)],
    [("E i soldi?", 0.1), ("Esempio: affitto di [700|settecento] euro al mese.", 0.1),
     ("La cauzione non può superare tre mensilità:", 0.05), ("[2.100|duemilacento] euro.", 0.15),
     ("Senza cedolare, il registro costa il [2%|due per cento] dell'affitto annuo:", 0.05), ("[168|centosessantotto] euro, di solito metà a testa.", 0.3)],
    [("Il contratto va registrato entro [30|trenta] giorni.", 0.1), ("Con la cedolare secca,", 0.05), ("niente imposta di registro e niente bollo.", 0.3)],
    [("Tu che contratto hai? Scrivilo nei commenti.", 0.1), ("Salvalo e seguici per capire i tuoi soldi.", 0.3)],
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
from neon import *

class Clock:
    def __init__(self, words, a): self.w, self.a = words, a
    def __call__(self, prefix, nth=0, end=False):
        hits = [w for w in self.w if w[0].lower().startswith(prefix.lower())]
        if not hits: raise KeyError(prefix)
        w = hits[min(nth, len(hits) - 1)]
        return self.a + (w[2] if end else w[1])

def build(i, dur, a, words):
    T = Clock(words, a); sc = Scene(dur)
    if i == 0:
        sc.footer = "Fonte: Agenzia delle Entrate, guida agli affitti · mappa: ISTAT CC BY"
        sc.camera(1.0, 1.06)
        sc.italy(a, cx=540, cy=930, width=800, tilt=24, pins=["Milano", "Roma", "Napoli", "Palermo"],
                 links=[("Milano", (190, 660), "house"), ("Roma", (890, 660), "docs"),
                        ("Napoli", (890, 1180), "coins"), ("Palermo", (190, 1180), "office")],
                 step=0.35, platform_size=240)
        sc.title("4 contratti", T("ce"), line2="d'affitto", y=400, size=92)
    elif i == 1:
        sc.footer = "Fonte: Agenzia delle Entrate, guida agli affitti"
        sc.floor(); sc.camera(1.0, 1.04)
        sc.title("Canone libero", a, line2="il più comune", y=400, size=84)
        sc.card("DURATA", (540, 760), T("Dura"), w=640, h=380, big="4 + 4 anni", theme="blue")
        sc.iso("house", (540, 1120), a + 0.2, size=280)
    elif i == 2:
        sc.footer = "Cedolare secca 10%: canone concordato, comuni ad alta tensione abitativa"
        sc.floor()
        sc.title("Canone concordato", a, y=400, size=80)
        sc.card("DURATA", (285, 700), T("tre"), T("cedolare") - 0.1, w=420, h=380, big="3 + 2", sub="anni", theme="blue")
        sc.card("ACCORDI\nLOCALI", (795, 700), T("accordi"), T("cedolare") - 0.1, w=420, h=380, icon="docs")
        sc.circuit("CEDOLARE SECCA", T("cedolare"), xy=(540, 860), w=620, big="10%", sub="invece del 21%")
    elif i == 3:
        sc.footer = "Fonte: Agenzia delle Entrate, guida agli affitti"
        sc.floor()
        sc.title("Contratti brevi", a, y=400, size=84)
        sc.card("TRANSITORIO", (540, 720), T("transitorio"), w=640, h=340, big="max 18 mesi", theme="teal")
        sc.card("STUDENTI", (540, 1100), T("studenti"), w=640, h=340, big="6 - 36 mesi", theme="blue")
    elif i == 4:
        sc.footer = "Calcolo d'esempio · cauzione max 3 mensilità · registro 2% (minimo 67 €)"
        sc.title("Esempio", a, line2="700 € al mese", y=400, size=84)
        sc.iso("coins", (540, 820), T("Esempio"), T("cauzione") - 0.1, size=320)
        sc.card("CAUZIONE MAX", (540, 760), T("cauzione"), T("Senza") - 0.1, w=640, h=380, big="2.100 €", sub="3 mensilità", theme="blue")
        sc.circuit("IMPOSTA DI REGISTRO", T("Senza"), xy=(540, 920), w=640, big="168 €", sub="2% di 8.400 € · 84 € a testa")
    elif i == 5:
        sc.footer = "Registrazione con modello RLI · Agenzia delle Entrate"
        sc.network("30 GIORNI", a, T("cedolare") - 0.1, n=8, labels=["RLI", "CONTRATTO", "2%", "LOCATORE", "INQUILINO", "CEDOLARE", "BOLLO", "4 + 4"], center_xy=(540, 860))
        sc.card("CEDOLARE SECCA", (540, 800), T("cedolare"), w=660, h=380, icon="docs", theme="teal", sub="niente registro, niente bollo")
    elif i == 6:
        sc.title("E tu?", a, line2="che contratto hai?", y=430, size=96)
        for j, (k, xy) in enumerate([("house", (220, 820)), ("docs", (540, 780)), ("coins", (860, 820)), ("office", (380, 1120)), ("calc", (700, 1120))]):
            sc.iso(k, xy, a + 0.3 + j * 0.15, size=260)
        sc.cta(T("Salvalo"))
    return sc
```
