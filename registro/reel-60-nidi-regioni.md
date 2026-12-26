# Reel #60 — L'Italia dei nidi (26/12/2026, mappa, voce if_sara)

```python
STYLE = "mappa"
HEADER = "L'ITALIA DEI NIDI"
SCENES = [
    [("Sai dove è più difficile trovare un posto al nido?", 0.15), ("Te lo mostro sulla mappa.", 0.3)],
    [("In Italia ci sono quasi [378.500|trecentosettantottomilacinquecento] posti per la prima infanzia.", 0.1),
     ("Sono [31,6|trentuno virgola sei] ogni cento bambini sotto i tre anni.", 0.3)],
    [("L'obiettivo europeo per il [2030|duemilatrenta] è il [45%.|quarantacinque per cento.]", 0.1),
     ("L'Italia non arriva nemmeno al [33%|trentatré per cento] fissato per il [2010.|duemiladieci.]", 0.3)],
    [("Al Centro sono [40,4|quaranta virgola quattro] ogni cento bambini.", 0.1),
     ("Nord-est [39,1,|trentanove virgola uno,]", 0.05), ("Nord-ovest [36,6.|trentasei virgola sei.]", 0.3)],
    [("Al Sud, solo [19.|diciannove.]", 0.1), ("Nelle Isole, [19,5:|diciannove virgola cinque:]", 0.05), ("meno della metà del Centro.", 0.3)],
    [("E la spesa dei Comuni?", 0.1), ("In media [1.183|millecentottantatré] euro l'anno per bambino:", 0.05),
     ("dai [234|duecentotrentaquattro] della Calabria", 0.05), ("ai [3.314|tremilatrecentoquattordici] di Trento.", 0.3)],
    [("E i posti non bastano:", 0.1), ("quasi [6|sei] nidi su [10|dieci] hanno lasciato fuori qualche domanda.", 0.3)],
    [("Nella tua città è facile? Scrivilo nei commenti.", 0.1), ("Salvalo e seguimi per altre mappe dei tuoi soldi.", 0.3)],
]
import re
def tokens(cl):
    out = []
    for m in re.finditer(r"\[([^|\]]*)\|([^\]]*)\]|(\S+)", cl):
        if m.group(3): out.append((m.group(3), m.group(3)))
        else: out.append((m.group(1), m.group(2)))
    return out
```

Fonte: ISTAT, Offerta di nidi e servizi integrativi per la prima infanzia, a.e. 2023/2024 (2/2/2026).
