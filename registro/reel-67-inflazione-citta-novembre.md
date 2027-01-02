# Reel #67 — Inflazione per città, novembre 2026 (mappa, 02/01/2027, voce im_nicola)

```python
STYLE = "mappa"
HEADER = "INFLAZIONE · LE CITTÀ"
SCENES = [
    [("Sai in quale città i prezzi salgono più veloci?", 0.15), ("Te lo mostro sulla mappa.", 0.3)],
    [("Secondo l'ISTAT, a novembre l'inflazione in Italia è al [5,4%|cinque virgola quattro per cento] in un anno.", 0.1),
     ("L'energia a prezzo regolamentato costa il [62,8%|sessantadue virgola otto per cento] in più.", 0.3)],
    [("Il primo posto va a Catania:", 0.05), ("[+6,7%.|più sei virgola sette per cento.]", 0.15),
     ("Poi Reggio Calabria, al [6,6%,|sei virgola sei,]", 0.05), ("e Messina, al [6,2%.|sei virgola due.]", 0.3)],
    [("Ma non è solo il Sud.", 0.1), ("Napoli e Rimini arrivano al [6,1%.|sei virgola uno per cento.]", 0.3)],
    [("E l'inflazione più bassa?", 0.1), ("Firenze, al [4,2%.|quattro virgola due per cento.]", 0.3)],
    [("Nove regioni sono sopra la media nazionale:", 0.05), ("dalla Sicilia al Piemonte, passando per il Lazio.", 0.3)],
    [("Cosa significa per te?", 0.1), ("Gli acquisti che un anno fa costavano [2.000|duemila] euro al mese, oggi costano in media [108|centotto] euro in più.", 0.05),
     ("A Catania, [134|centotrentaquattro] euro in più.", 0.3)],
    [("Tu in che città vivi? Scrivilo nei commenti.", 0.1), ("Salvalo e seguimi per altre mappe dei tuoi soldi.", 0.3)],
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
SUD = (15.2, 38.35)
MID = (13.2, 42.4)
F = "Fonte: ISTAT, prezzi al consumo, novembre 2026 (definitivi)"
SOPRA = ["Sicilia", "Calabria", "Campania", "Abruzzo", "Lazio", "Liguria", "Piemonte", "Sardegna", "Puglia"]

def build(i, dur, a, words):
    T = Clock(words, a); sc = Scene(dur); sc.footer = F
    if i == 0:
        sc.camera((0, IT, 0.82), (dur, IT, 1.0))
        sc.scatter(55, a + 0.1, kind="cart", size=40, dur=1.8, seed=7)
        sc.hand("?", ("xy", 540, 720), T("mappa"), size=260, rot=8)
    elif i == 1:
        sc.camera((0, IT, 1.0), (dur, IT, 1.05))
        sc.dim(a + 0.2, None, 0.35)
        sc.pill("Inflazione annua · novembre 2026", (540, 420), a + 0.2)
        sc.hand("+5,4%", ("xy", 540, 700), T("5,4"), size=200, rot=-6)
        sc.pill("in un anno · Italia", (540, 880), T("anno"))
        sc.badge("Energia a prezzo regolamentato +62,8%", (540, 1160), T("62,8"), size=40)
    elif i == 2:
        sc.camera((0, IT, 1.05), (T("Catania") - 0.1, SUD, 2.6), (dur, SUD, 2.7))
        sc.region("Sicilia", T("Catania"), color=RED, alpha=70)
        sc.icon("pin", "Catania", T("Catania"), size=80, color=RED)
        sc.hand("Catania\n+6,7%", ("xy", 300, 1060), T("+6,7"), size=96, rot=-5)
        sc.icon("pin", "Reggio Calabria", T("Reggio"), size=70, color=YELLOW, sfx="pop")
        sc.hand("Reggio C.\n+6,6%", ("xy", 800, 560), T("6,6"), size=80, color=WHITE, rot=-4)
        sc.icon("pin", "Messina", T("Messina"), size=70, color=YELLOW)
        sc.hand("Messina +6,2%", ("xy", 560, 420), T("6,2"), size=72, color=WHITE, rot=-3)
    elif i == 3:
        sc.camera((0, SUD, 2.7), (1.1, MID, 1.7), (dur, MID, 1.75))
        sc.pill("Non solo Sud", (330, 860), a + 0.1)
        sc.icon("pin", "Napoli", T("Napoli"), size=74, color=YELLOW)
        sc.hand("Napoli\n+6,1%", "Napoli", T("6,1"), size=84, rot=-5, dx=210, dy=-10)
        sc.icon("pin", "Rimini", T("Rimini"), size=74, color=YELLOW)
        sc.hand("Rimini +6,1%", "Rimini", T("6,1"), size=84, rot=-5, dx=120, dy=-100)
    elif i == 4:
        sc.camera((0, MID, 1.75), (T("Firenze") - 0.1, (11.6, 43.3), 2.5), (dur, (11.6, 43.3), 2.6))
        sc.icon("pin", "Firenze", T("Firenze"), size=84, color=GREEN)
        sc.hand("Firenze\n+4,2%", "Firenze", T("4,2"), size=100, color=GREEN, rot=-5, dx=40, dy=190)
        sc.badge("la più bassa tra le grandi città", (540, 1180), T("4,2") + 0.3, color=GREEN, size=40)
    elif i == 5:
        sc.camera((0, (11.6, 43.3), 2.6), (1.0, IT, 1.0), (dur, IT, 1.02))
        sc.pill("Sopra la media nazionale (5,4%)", (540, 420), T("Nove"))
        for j, r in enumerate(SOPRA):
            sc.region(r, T("Nove") + 0.4 + 0.18 * j, color=RED, alpha=110)
        sc.hand("9 regioni", ("xy", 770, 1120), T("Sicilia"), size=110, rot=-6)
    elif i == 6:
        sc.camera((0, IT, 1.02), (dur, IT, 1.06))
        sc.dim(a, None, 0.55)
        sc.pill("Calcolo d'esempio · media Italia", (540, 420), a + 0.1)
        sc.hand("2.000 € al mese", ("xy", 540, 600), T("2.000"), size=110, color=WHITE, rot=-4)
        sc.hand("+108 € (media)", ("xy", 540, 800), T("108"), size=120, rot=-5)
        sc.badge("Catania: +134 € al mese", (540, 1040), T("134"), size=56)
    elif i == 7:
        sc.camera((0, IT, 1.06), (dur, IT, 0.92))
        sc.icons("pin", ["Catania", "Reggio Calabria", "Messina", "Napoli", "Rimini", "Firenze", "Roma", "Milano", "Torino", "Bari"],
                 a + 0.1, step=0.1, size=58, color=YELLOW)
        sc.hand("E tu?", ("xy", 540, 700), T("città"), size=150, rot=-6)
        sc.cta(T("Salvalo"))
    return sc
```
