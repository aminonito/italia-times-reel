# Reel #63 — L'Italia dei risparmi (29/12/2026, mappa, voce im_nicola)

```python
STYLE = "mappa"
HEADER = "L'ITALIA DEI RISPARMI"
SCENES = [
    [("Sai in quale regione le famiglie hanno più soldi in banca?", 0.15), ("Te lo mostro sulla mappa.", 0.3)],
    [("A fine giugno, tra depositi e risparmio postale,", 0.05), ("le famiglie avevano quasi [1.200|milleduecento] miliardi di euro.", 0.1),
     ("Circa [20.000|ventimila] euro a testa, neonati compresi.", 0.3)],
    [("La Lombardia da sola ne ha quasi [242|duecentoquarantadue] miliardi:", 0.05), ("un euro su cinque.", 0.3)],
    [("Ma per abitante vince il Trentino-Alto Adige:", 0.05), ("circa [28.000|ventottomila] euro a testa.", 0.15),
     ("In Sicilia, meno di [13.000.|tredicimila.]", 0.1), ("Meno della metà.", 0.3)],
    [("Nel Nord-ovest, oltre [23.000|ventitremila] euro per abitante.", 0.1), ("Nelle Isole, meno di [14.000.|quattordicimila.]", 0.3)],
    [("Cosa significa per te?", 0.1), ("Con l'inflazione al [5,4%,|cinque virgola quattro per cento,]", 0.05),
     ("[20.000|ventimila] euro fermi su un conto che non rende", 0.03), ("perdono in un anno circa [1.000|mille] euro di valore.", 0.3)],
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
F = "Fonte: Banca d'Italia, famiglie, 30/6/2026"
NO = ["Piemonte", "Valle d'Aosta", "Lombardia", "Liguria"]
ISO = ["Sicilia", "Sardegna"]

def build(i, dur, a, words):
    T = Clock(words, a); sc = Scene(dur); sc.footer = F
    if i == 0:
        sc.camera((0, IT, 0.82), (dur, IT, 1.0))
        sc.scatter(70, a + 0.2, kind="coin", size=34, dur=1.8, seed=7)
        sc.hand("?", ("xy", 540, 720), T("mappa"), size=260, rot=8)
    elif i == 1:
        sc.camera((0, IT, 1.0), (dur, IT, 1.06))
        sc.scatter(120, T("depositi"), kind="coin", size=30, dur=2.0, seed=12, accent=0.1)
        sc.dim(T("quasi"), None, 0.35)
        sc.hand("1.195 miliardi €", ("xy", 540, 820), T("1.200"), size=110, rot=-6)
        sc.pill("Circa 20.000 € per abitante", (540, 1060), T("20.000"))
    elif i == 2:
        sc.camera((0, IT, 1.06), (T("Lombardia") - 0.2, "Lombardia", 2.3), (dur, "Lombardia", 2.4))
        sc.region("Lombardia", T("Lombardia"), color=YELLOW, alpha=110)
        sc.icons("coin", ["Milano", "Bergamo", "Brescia", (9.6, 45.3), (10.4, 45.2)], T("Lombardia") + 0.3, step=0.1, size=60)
        sc.hand("242 miliardi €", ("xy", 540, 560), T("242"), size=108, rot=-5)
        sc.badge("1 euro su 5", (540, 1150), T("euro"), color=RED, size=56)
    elif i == 3:
        tn = (11.4, 46.4)
        sc.camera((0, "Lombardia", 2.4), (T("Trentino") - 0.1, tn, 2.4), (T("Sicilia") - 0.4, tn, 2.4), (T("Sicilia") + 0.5, (14.1, 37.7), 2.4), (dur, (14.1, 37.7), 2.5))
        sc.region("Trentino", T("Trentino"), color=GREEN, alpha=110)
        sc.pill("Trentino-Alto Adige", (540, 440), T("Trentino"), T("Sicilia") - 0.3)
        sc.hand("28.000 €\na testa", ("xy", 560, 1000), T("28.000"), size=96, rot=-5, t1=T("Sicilia") - 0.3)
        sc.region("Sicilia", T("Sicilia"), color=RED, alpha=110)
        sc.hand("meno di\n13.000 €", ("xy", 540, 560), T("13.000"), size=96, color=WHITE, rot=-5)
        sc.badge("meno della metà", (540, 1170), T("Meno", 1), color=RED, size=50)
    elif i == 4:
        sc.camera((0, (14.1, 37.7), 2.5), (1.2, IT, 1.0), (dur, IT, 1.03))
        for r in NO: sc.region(r, T("Nord"), color=GREEN, alpha=100)
        sc.hand("Nord-ovest\n23.000 €+", ("xy", 300, 470), T("23.000"), size=74, color=WHITE, rot=-5)
        for r in ISO: sc.region(r, T("Isole"), color=RED, alpha=100)
        sc.hand("Isole\n< 14.000 €", ("xy", 580, 1030), T("14.000"), size=74, color=YELLOW, rot=-5)
    elif i == 5:
        sc.camera((0, IT, 1.03), (dur, IT, 1.08))
        sc.dim(a, None, 0.55)
        sc.pill("Inflazione novembre 2026 · ISTAT", (540, 440), T("l'inflazione"))
        sc.hand("20.000 €", ("xy", 540, 640), T("20.000"), size=120, color=WHITE, rot=-4)
        sc.hand("- 1.000 €", ("xy", 540, 880), T("1.000"), size=140, color=RED, rot=-4)
        sc.pill("di potere d'acquisto in un anno", (540, 1060), T("valore"))
        sc.footer = "Esempio: interessi zero, inflazione 5,4% per 12 mesi"
    elif i == 6:
        sc.camera((0, IT, 1.08), (dur, IT, 0.92))
        sc.icons("pin", ["Milano", "Roma", "Napoli", "Palermo", "Bari", "Torino", "Firenze", "Cagliari", "Bolzano", "Bologna"],
                 a + 0.1, step=0.1, size=58, color=YELLOW)
        sc.hand("E tu?", ("xy", 540, 700), T("regione"), size=150, rot=-6)
        sc.cta(T("Salvalo"))
    return sc
```
