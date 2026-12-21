# Reel #55 — Interesse legale 2027 (neon, 21/12/2026)

```python
STYLE = "neon"
HEADER = "INTERESSE LEGALE 2027"
SCENES = [
    [("Sai quale tasso più che raddoppia dal primo gennaio?", 0.15), ("L'interesse legale: da [1,6%|uno virgola sei per cento] a [3,4%.|tre virgola quattro per cento.]", 0.3)],
    [("Lo fissa un decreto del Ministero dell'Economia,", 0.05), ("in base ai rendimenti dei titoli di Stato e all'inflazione.", 0.3)],
    [("Dove ti tocca?", 0.1), ("Primo: il ravvedimento operoso.", 0.1), ("Tasse pagate in ritardo: interessi a questo tasso, giorno per giorno.", 0.3)],
    [("Esempio: [10.000|diecimila] euro dovuti il [16|sedici] dicembre e pagati il [16|sedici] marzo.", 0.1), ("Di interessi paghi circa [76|settantasei] euro,", 0.05), ("contro [39|trentanove] con il vecchio tasso. Più la sanzione.", 0.3)],
    [("Secondo: le rate degli accertamenti chiusi dal [2027.|duemilaventisette.]", 0.1), ("Terzo: i ritardi di pagamento tra privati.", 0.1), ("E il deposito cauzionale dell'affitto.", 0.3)],
    [("Cambierà anche il valore fiscale di usufrutto e nuda proprietà,", 0.05), ("ma servono le nuove tabelle del Ministero.", 0.3)],
    [("Hai mai pagato in ritardo? Scrivilo nei commenti.", 0.1), ("Salvalo e segui ITALIA TIMES per capire i tuoi soldi.", 0.3)],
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

F_DM = "Fonte: decreto MEF 14/12/2026, GU n. 291 del 15/12/2026"

def build(i, dur, a, words):
    T = Clock(words, a); sc = Scene(dur)
    if i == 0:
        sc.footer = F_DM + " · mappa: ISTAT CC BY"
        sc.camera(1.0, 1.06)
        sc.italy(a, T("L'interesse") - 0.1, cx=540, cy=900, width=780, tilt=24, pins=["Roma", "Milano", "Napoli"],
                 links=[("Milano", (190, 620), "docs"), ("Roma", (890, 640), "bank"), ("Napoli", (190, 1180), "house"), ("Napoli", (890, 1170), "calc")],
                 step=0.35, platform_size=230)
        sc.title("Più che", a + 0.2, T("L'interesse") - 0.1, line2="raddoppia", y=400, size=92)
        sc.title("Interesse legale", T("L'interesse"), line2="dal 1° gennaio 2027", y=420, size=84)
        sc.card("2026", (290, 860), T("1,6"), w=400, h=380, big="1,6%", theme="blue")
        sc.card("2027", (790, 860), T("3,4"), w=400, h=380, big="3,4%", theme="teal")
    elif i == 1:
        sc.footer = F_DM + " · art. 1284 c.c."
        sc.floor()
        sc.title("Chi lo decide", a, line2="ogni anno", y=410, size=84)
        sc.iso("bank", (540, 720), a + 0.2, size=300)
        sc.card("TITOLI DI STATO", (290, 1120), T("rendimenti"), w=420, h=300, icon="coins")
        sc.card("INFLAZIONE", (790, 1120), T("all'inflazione"), w=420, h=300, icon="euro", theme="blue")
    elif i == 2:
        sc.footer = "Ravvedimento operoso: interessi al tasso legale, calcolati a giorni"
        sc.title("Dove ti tocca?", T("Tasse") - 0.1, line2="1 · ravvedimento", y=400, size=84)
        sc.network("RITARDO", a + 0.3, T("Tasse") - 0.15, n=7, labels=["F24", "IMU", "IVA", "3,4%", "GIORNI", "SANZIONE", "TASSE"], center_xy=(540, 860))
        sc.iso("calc", (540, 800), T("Tasse"), size=300)
        sc.card("INTERESSI ANNUI", (540, 1130), T("giorno"), w=600, h=300, big="3,4%")
    elif i == 3:
        sc.footer = "Calcolo d'esempio: 15 giorni all'1,6% + 75 giorni al 3,4% · sanzione esclusa"
        sc.title("Esempio", a, line2="10.000 € in ritardo", y=410, size=84)
        sc.card("DOVUTI 16/12", (290, 780), T("10.000"), T("76") - 0.15, w=420, h=300, big="10.000 €", theme="blue")
        sc.card("PAGATI 16/03", (790, 780), T("pagati"), T("76") - 0.15, w=420, h=300, big="90 giorni", theme="light")
        sc.circuit("INTERESSI 2027", T("76"), xy=(540, 900), w=540, big="≈ 76 €", sub="con il tasso 2026: ≈ 39 €")
    elif i == 4:
        sc.footer = "Fonti: decreto MEF 14/12/2026 · art. 1284 c.c. · L. 392/1978 art. 11"
        sc.floor()
        sc.title("Dove altro", a, line2="sale il tasso", y=410, size=84)
        sc.grid(a + 0.2, cols=2, rows=2, box=(40, 590, 1040, 1320))
        sc.card("RATE\nACCERTAMENTI", (290, 770), T("Secondo"), w=420, h=310, icon="docs")
        sc.card("RITARDI\nTRA PRIVATI", (790, 770), T("Terzo"), w=420, h=310, icon="shop", theme="blue")
        sc.card("DEPOSITO\nAFFITTO", (290, 1140), T("deposito"), w=420, h=310, icon="house", theme="teal")
        sc.iso("euro", (790, 1150), T("deposito") + 0.4, size=280)
    elif i == 5:
        sc.footer = "Coefficienti usufrutto: decreto ministeriale non ancora pubblicato"
        sc.title("Usufrutto e", a, line2="nuda proprietà", y=410, size=84)
        sc.iso("house", (540, 820), a + 0.2, T("servono") - 0.15, size=340)
        sc.circuit("NUOVE TABELLE", T("servono"), xy=(540, 880), w=520, big="IN ARRIVO", sub="decreto del Ministero")
    elif i == 6:
        sc.title("E tu?", a, line2="mai pagato in ritardo?", y=430, size=76)
        for j, (k, xy) in enumerate([("docs", (220, 800)), ("calc", (540, 760)), ("house", (860, 800)), ("bank", (380, 1110)), ("coins", (700, 1110))]):
            sc.iso(k, xy, a + 0.3 + j * 0.15, size=260)
        sc.cta(T("Salvalo"))
    return sc
```
