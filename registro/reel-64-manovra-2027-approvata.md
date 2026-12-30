# Reel #64 — Manovra 2027 approvata (illustrato, 30/12/2026)

```python
STYLE = "illustrato"
HEADER = "MANOVRA 2027 APPROVATA"
SCENES = [
    [("La manovra 2027 è legge:", 0.05), ("approvata il [29|ventinove] dicembre.", 0.1), ("Cosa cambia per te?", 0.25)],
    [("Vale circa [26|ventisei] miliardi.", 0.1), ("Al Senato [107|centosette] sì e [60|sessanta] no.", 0.1), ("Manca solo la Gazzetta Ufficiale.", 0.25)],
    [("La novità più grande: l'IRPEF.", 0.1), ("Il [33%|trentatré per cento] arriva fino a [55.000|cinquantacinquemila] euro,", 0.05), ("non più [50.000.|cinquantamila.]", 0.1), ("Solo per il [2027.|duemilaventisette.]", 0.25)],
    [("Sotto i [50.000|cinquantamila] euro non cambia nulla.", 0.1), ("Con [52.000|cinquantaduemila] risparmi [200|duecento] euro.", 0.1), ("Da [55.000|cinquantacinquemila] in su, il massimo: [500|cinquecento] euro l'anno.", 0.25)],
    [("Forfettari:", 0.05), ("il limite sale da [85.000|ottantacinquemila] a [100.000|centomila] euro.", 0.1), ("Per l'IVA resta [85.000.|ottantacinquemila.]", 0.25)],
    [("Bonus casa confermato:", 0.05), ("[50%|cinquanta per cento] sulla prima casa, [36%|trentasei] sulle altre.", 0.1), ("E [300|trecento] euro per le spese sanitarie di molti over [75.|settantacinque.]", 0.25)],
    [("Quale novità ti tocca? Scrivilo nei commenti.", 0.1), ("Segui ITALIA TIMES: ogni giorno i tuoi soldi, spiegati.", 0.3)],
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

FS = "Fonte: Senato, voto finale 29/12/2026 · legge in attesa di Gazzetta Ufficiale"
FI = "Calcolo: 10 punti (dal 43% al 33%) sulla parte tra 50.000 e 55.000 € · solo 2027"

def build(i, dur, a, words):
    T = Clock(words, a); sc = Scene(dur); sc.footer = FS
    if i == 0:
        sc.icon("doc", (330, 640), a, size=260)
        sc.icon("flag", (760, 600), a + 0.25, size=200, bob=False)
        sc.stamp("APPROVATA", (540, 870), T("approvata"), size=80)
        sc.card("29 dicembre", (540, 1150), T("29"), w=760, size=100, sub="voto finale *al Senato*")
        sc.title("Cosa cambia *per te*?", (540, 430), T("Cosa"), size=72)
    elif i == 1:
        sc.card("26 mld", (540, 530), T("26"), w=700, size=120, sub="valore *circa*")
        sc.bars([("Sì", 107, GREEN, "107"), ("No", 60, RED, "60")], (300, 720, 780, 1030), T("107"),
                step=T("60") - T("107"), vmax=125)
        sc.stamp("MANCA LA GAZZETTA", (540, 1185), T("Manca"), size=52, rot=-6)
    elif i == 2:
        sc.footer = "Fonte: legge di bilancio 2027 (A.S. 2132), scaglioni IRPEF per il solo 2027"
        sc.title("Scaglioni IRPEF *2027*", (540, 450), a)
        sc.timeline([("*23%*", "fino a 28.000", BLUE, T("33%") - 0.3), ("*33%*", "fino a 55.000", RED, T("33%")),
                     ("*43%*", "oltre 55.000", NAVY, T("55.000") + 0.4)], 800, a, x0=200, x1=880)
        sc.stamp("PRIMA: 50.000", (540, 1080), T("50.000"), T("Solo") - 0.15, size=58)
        sc.card("solo 2027", (540, 1110), T("2027"), w=600, size=90, color=NAVY)
    elif i == 3:
        sc.footer = FI
        sc.title("Quanto *risparmi* in un anno", (540, 440), a)
        sc.bars([("50.000", 2, GREY, "0 €"), ("52.000", 200, BLUE, "200 €"), ("55.000+", 500, RED, "500 €")],
                (180, 560, 900, 1010), T("50.000"), step=0.9, vmax=580)
        sc.stamp("MAX CIRCA 42 € AL MESE", (540, 1180), T("massimo"), size=48, rot=-4)
    elif i == 4:
        sc.footer = "Fonte: legge di bilancio 2027, regime forfettario"
        sc.icon("person", (300, 640), a, size=230, mood="happy")
        sc.card("100.000 €", (680, 600), T("85.000"), w=560, size=96, sub="limite *ricavi*", count=(85000, 100000, lambda v: f"{int(v):,} €".replace(",", ".")))
        sc.card("85.000 €", (540, 1050), T("l'IVA"), w=760, size=110, color=NAVY, sub="limite per *l'IVA*: resta")
    elif i == 5:
        sc.footer = "Fonte: legge di bilancio 2027 · bonus 300 € con requisiti di età e reddito"
        sc.bars([("Prima casa", 50, RED, "50%"), ("Altre case", 36, BLUE, "36%")], (240, 480, 840, 830), T("50%"),
                step=T("36%") - T("50%"), vmax=60)
        sc.card("300 €", (540, 1140), T("300"), w=760, size=120, sub="spese sanitarie · *over 75*")
    elif i == 6:
        sc.footer = "Contenuto informativo · non è consulenza fiscale"
        sc.title("Quale novità\n*ti tocca*?", (540, 480), a, size=76)
        sc.people(3, (540, 820), a + 0.1, size=190, step=0.12, mood="happy")
        sc.cta(T("Segui"), "Seguimi.")
    return sc
```
