# Reel #58 · L'Italia che cerca lavoro (24/12/2026)

```python
STYLE = "mappa"
HEADER = "L'ITALIA CHE CERCA LAVORO"
SCENES = [
    [("Sai in quale regione è più difficile trovare lavoro?", 0.15), ("Te lo mostro sulla mappa.", 0.3)],
    [("Nel [2025|duemilaventicinque] la disoccupazione in Italia è scesa al [6,1%,|sei virgola uno per cento,]", 0.05),
     ("secondo l'ISTAT.", 0.1), ("In linea con la media europea, il [6%.|sei per cento.]", 0.3)],
    [("Ma la mappa è spaccata.", 0.15), ("In provincia di Bolzano è solo [1,8%:|uno virgola otto per cento:]", 0.05),
     ("meno di due persone su cento.", 0.3)],
    [("Ora scendiamo al Sud.", 0.1), ("In Sicilia è al [12,2%.|dodici virgola due per cento.]", 0.1),
     ("In Campania, al [13,9%:|tredici virgola nove per cento:]", 0.05), ("quasi otto volte Bolzano.", 0.3)],
    [("Cosa significa?", 0.1), ("Su mille persone che lavorano o cercano lavoro,", 0.05),
     ("a Bolzano [18|diciotto] cercano senza trovarlo.", 0.1), ("In Campania, [139.|centotrentanove.]", 0.3)],
    [("Attenzione:", 0.05), ("chi non cerca lavoro non viene contato.", 0.15),
     ("E la Campania migliora: quasi due punti in meno in un anno.", 0.3)],
    [("Tu in che regione vivi? Scrivilo nei commenti.", 0.1), ("Salvalo e seguimi per altre mappe dei tuoi soldi.", 0.3)],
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
BZ = (11.35, 46.62)
SUD = (14.6, 39.4)
FE = "Fonte: Eurostat, disoccupazione 2025 (15-74 anni)"

def build(i, dur, a, words):
    T = Clock(words, a); sc = Scene(dur); sc.footer = FE
    if i == 0:
        sc.camera((0, IT, 0.84), (dur, IT, 1.0))
        sc.scatter(80, a + 0.1, kind="person", size=30, dur=2.0, seed=7, accent=0.12)
        sc.hand("?", ("xy", 540, 720), T("mappa"), size=260, rot=8)
    elif i == 1:
        sc.footer = "Fonte: ISTAT, mercato del lavoro IV trim. 2025 · Eurostat"
        sc.camera((0, IT, 1.0), (dur, IT, 1.06))
        sc.dim(T("disoccupazione"), None, 0.5)
        sc.pill("Disoccupazione in Italia · 2025", (540, 520), T("disoccupazione"))
        sc.hand("6,1%", ("xy", 540, 760), T("6,1%"), size=190, rot=-6)
        sc.badge("Media UE: 6,0%", (540, 1050), T("6%"), color=GREEN, size=48)
    elif i == 2:
        sc.camera((0, IT, 1.06), (T("provincia") - 0.3, BZ, 2.8), (dur, BZ, 2.95))
        sc.pill("Ma la mappa è spaccata", (540, 1180), T("Ma"), T("provincia") - 0.2)
        sc.icon("pin", "Bolzano", T("Bolzano"), size=90, color=GREEN)
        sc.hand("Bolzano\n1,8%", ("xy", 540, 560), T("1,8%"), size=120, color=YELLOW, rot=-5)
        sc.prow(10, 0, (540, 1060), T("meno"), size=74, step=0.06)
        sc.pill("meno di 2 su 100", (540, 1180), T("meno"))
    elif i == 3:
        sc.camera((0, BZ, 2.95), (T("Sicilia") - 0.3, SUD, 1.9), (dur, SUD, 1.98))
        sc.region("Sicilia", T("Sicilia"), color=RED, alpha=105)
        sc.hand("Sicilia 12,2%", ("xy", 400, 990), T("12,2%"), size=86, color=WHITE, rot=-4)
        sc.region("Campania", T("Campania"), color=RED, alpha=125)
        sc.hand("Campania 13,9%", ("xy", 560, 560), T("13,9%"), size=92, color=YELLOW, rot=-5)
        sc.badge("quasi 8 volte Bolzano", (540, 1210), T("quasi"), size=44)
    elif i == 4:
        sc.footer = "Calcolo su tassi Eurostat 2025 (15-74 anni)"
        sc.camera((0, SUD, 1.98), (1.0, IT, 1.0), (dur, IT, 1.03))
        sc.dim(T("Su"), None, 0.55)
        sc.pill("Su 1.000 persone che lavorano o cercano lavoro", (540, 470), T("Su"), size=34)
        sc.hand("Bolzano: 18", ("xy", 540, 680), T("18"), size=120, color=WHITE, rot=-5)
        sc.hand("Campania: 139", ("xy", 540, 900), T("139"), size=130, color=YELLOW, rot=-5)
        sc.pill("cercano lavoro senza trovarlo", (540, 1140), T("cercano"))
    elif i == 5:
        sc.footer = "Fonte: Eurostat · Banca d'Italia, Economia della Campania 2026"
        sc.camera((0, IT, 1.03), (1.1, "Campania", 2.3), (dur, "Campania", 2.4))
        sc.pill("Il tasso conta solo chi cerca lavoro", (540, 460), T("chi"))
        sc.region("Campania", T("Campania"), color=GREEN, alpha=110)
        sc.badge("Campania: quasi -2 punti in un anno", (540, 1180), T("quasi"), color=GREEN, size=42)
    elif i == 6:
        sc.camera((0, "Campania", 2.4), (1.2, IT, 1.0), (dur, IT, 0.93))
        sc.icons("pin", ["Milano", "Roma", "Napoli", "Palermo", "Bari", "Torino", "Firenze", "Cagliari", "Venezia", "Bolzano"],
                 a + 0.1, step=0.1, size=58, color=YELLOW)
        sc.hand("E tu?", ("xy", 540, 700), T("regione"), size=150, rot=-6)
        sc.cta(T("Salvalo"))
    return sc
```
