# Reel #57 — Inflazione: Italia vs Europa (23/12/2026, illustrato)

```python
STYLE = "illustrato"
HEADER = "INFLAZIONE · ITALIA VS EUROPA"
SCENES = [
    [("In Europa i prezzi rallentano.", 0.15), ("E in Italia?", 0.3)],
    [("A novembre l'inflazione nell'area euro è scesa al [3,7%.|tre virgola sette per cento.]", 0.15),
     ("In Italia è rimasta al [5,6%.|cinque virgola sei per cento.]", 0.3)],
    [("Guarda le grandi economie:", 0.1), ("Germania [2,7%,|due virgola sette,]", 0.05), ("Francia [3,2%,|tre virgola due,]", 0.05),
     ("Spagna [4,1%.|quattro virgola uno.]", 0.15), ("L'Italia è la più alta.", 0.3)],
    [("Il motivo è l'energia.", 0.15), ("In un anno la luce in tutela è salita del [60%,|sessanta per cento,]", 0.05),
     ("il gas in tutela del [64%.|sessantaquattro per cento.]", 0.3)],
    [("Cosa significa per te?", 0.1), ("Con l'indice ISTAT al [5,4%,|cinque virgola quattro per cento,]", 0.05),
     ("una spesa da [1.000|mille] euro di un anno fa oggi costa circa [1.054|millecinquantaquattro] euro.", 0.3)],
    [("Senza energia e cibi freschi, però,", 0.05), ("l'inflazione scende a [1,7%.|uno virgola sette per cento.]", 0.15),
     ("Il problema è la bolletta, non tutto il carrello.", 0.3)],
    [("Nella tua bolletta lo hai visto? Scrivilo nei commenti.", 0.1), ("Salvalo e seguimi per capire i tuoi soldi.", 0.3)],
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
from illus import *

class Clock:
    def __init__(self, words, a): self.w, self.a = words, a
    def __call__(self, prefix, nth=0, end=False):
        hits = [w for w in self.w if w[0].lower().startswith(prefix.lower())]
        if not hits: raise KeyError(prefix)
        w = hits[min(nth, len(hits) - 1)]
        return self.a + (w[2] if end else w[1])

def pct(v): return f"{v:.1f}%".replace(".", ",")
FE = "Fonte: Eurostat, IPCA novembre 2026 (17/12/2026)"
FI = "Fonte: ISTAT, prezzi al consumo novembre 2026 (16/12/2026)"

def build(i, dur, a, words):
    T = Clock(words, a); sc = Scene(dur)
    if i == 0:
        sc.footer = FE
        sc.title("I prezzi in *Europa*\nrallentano...", (540, 470), a, size=70)
        sc.icon("down", (300, 860), T("rallentano"), size=200, color=GREEN, bob=False)
        sc.icon("up", (780, 860), T("Italia"), size=200, color=RED, bob=False)
        sc.stamp("E IN ITALIA?", (540, 1150), T("Italia"), size=64)
    elif i == 1:
        sc.footer = FE
        sc.card("", (540, 560), T("novembre"), w=820, size=140, count=(0, 3.7, pct), color=BLUE, sub="inflazione *area euro*")
        sc.card("", (540, 1020), T("Italia"), w=820, size=160, count=(0, 5.6, pct), sub="inflazione *Italia*")
        sc.sfx.append((T("3,7"), "pop")); sc.sfx.append((T("5,6"), "pop"))
    elif i == 2:
        sc.footer = "Fonte: Eurostat, IPCA novembre 2026 (stima flash 1/12 per DE, FR, ES)"
        sc.title("Inflazione · *novembre 2026*", (540, 410), a, size=58)
        t0 = T("Germania")
        sc.bars([("Germania", 2.7, LBLUE, "2,7%"), ("Francia", 3.2, LBLUE, "3,2%"), ("Spagna", 4.1, BLUE, "4,1%"), ("Italia", 5.6, RED, "5,6%")],
                (130, 600, 950, 1180), t0, step=(T("Spagna") - t0) / 2, vmax=6.6)
        sc.title("media area euro: *3,7%*", (540, 500), a + 0.3, size=44)
        sc.stamp("ITALIA: LA PIÙ ALTA", (380, 700), T("L'Italia"), size=50, rot=-6)
    elif i == 3:
        sc.footer = FI + " · in un anno"
        sc.icon("bills", (540, 560), a, T("In") - 0.1, size=260)
        sc.title("Il motivo?\n*l'energia*", (540, 900), T("motivo"), T("In") - 0.1, size=80)
        sc.bars([("Luce", 60.2, GOLD, "+60%"), ("Gas", 63.9, RED, "+64%")], (240, 540, 840, 1170),
                T("luce"), step=T("gas") - T("luce"), vmax=75)
        sc.title("in *tutela* · in un anno", (540, 450), T("luce"), size=52)
    elif i == 4:
        sc.footer = "ISTAT, NIC novembre 2026 · calcolo: 1.000 × 1,054"
        sc.people(1, (540, 560), a, size=230)
        sc.card("5,4%", (540, 820), T("l'indice"), T("una") - 0.1, w=700, size=130, sub="indice *ISTAT* (NIC)")
        sc.card("1.000 €", (300, 900), T("1.000"), w=400, size=90, color=NAVY, sub="un anno fa")
        sc.icon("up", (540, 900), T("oggi"), size=90, color=RED, bob=False, sfx=None)
        sc.card("", (780, 900), T("costa"), w=400, size=90, count=(1000, 1054, lambda v: f"{int(round(v)):,}".replace(",", ".") + " €"), sub="oggi")
        sc.stamp("+54 €", (540, 1150), T("1.054"), size=64)
    elif i == 5:
        sc.footer = "ISTAT, novembre 2026 · fondo: senza energia e freschi"
        sc.bars([("Generale", 5.4, RED, "5,4%"), ("Carrello", 2.2, BLUE, "2,2%"), ("Di fondo", 1.7, GREEN, "1,7%")],
                (150, 560, 930, 1180), T("Senza"), step=0.45, vmax=6.4)
        sc.sfx.append((T("1,7"), "ding"))
        sc.title("A pesare è la *bolletta*", (540, 440), T("problema"), size=60)
    elif i == 6:
        sc.footer = "Fonti: Eurostat, ISTAT"
        sc.title("E la *tua bolletta*?", (540, 470), a, size=74)
        sc.icon("doc", (540, 800), a + 0.2, size=220)
        sc.people(3, (540, 1120), T("Scrivilo"), size=150, step=0.1)
        sc.cta(T("Salvalo"))
    return sc
```
