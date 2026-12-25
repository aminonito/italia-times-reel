# Reel #59 · Detrazioni 19% entro il 31/12 (neon, 25/12/2026)

```python
STYLE = "neon"
HEADER = "DETRAZIONI 19% · 31/12"
SCENES = [
    [("Quali spese puoi ancora scaricare entro il [31|trentuno] dicembre?", 0.1), ("Non solo le mediche.", 0.25)],
    [("Conta la data: quello che paghi ora va nel [730|settecentotrenta] del [2027.|duemilaventisette.]", 0.05), ("Con carta, bancomat o bonifico.", 0.25)],
    [("Primo: il veterinario.", 0.1), ("Il [19%|diciannove per cento] fino a [550|cinquecentocinquanta] euro, tolti i primi [129.|centoventinove.]", 0.05), ("Al massimo, circa [80|ottanta] euro.", 0.25)],
    [("Secondo: lo sport dei figli tra [5|cinque] e [18|diciotto] anni.", 0.1), ("Palestra, piscina, calcio:", 0.05), ("fino a [210|duecentodieci] euro, cioè quasi [40|quaranta] euro a figlio.", 0.25)],
    [("Terzo: l'asilo nido.", 0.1), ("Fino a [632|seicentotrentadue] euro: circa [120|centoventi] euro.", 0.05), ("Ma non sulle spese già coperte dal bonus nido.", 0.25)],
    [("Una famiglia con un cane, due figli sportivi e uno al nido", 0.05), ("recupera circa [280|duecentottanta] euro,", 0.05), ("se ha abbastanza IRPEF.", 0.25)],
    [("Sopra [120.000|centoventimila] euro di reddito, scendono.", 0.1), ("Tu quale usi? Scrivilo nei commenti.", 0.05), ("Segui ITALIA TIMES per i tuoi soldi.", 0.2)],
]
import re
def tokens(cl):
    out = []
    for m in re.finditer(r"\[([^|\]]*)\|([^\]]*)\]|(\S+)", cl):
        if m.group(3): out.append((m.group(3), m.group(3)))
        else: out.append((m.group(1), m.group(2)))
    return out
```

Titolo: Fino a 280 € dal 730: cosa pagare entro il 31/12? #Shorts

Hai ancora pochi giorni: quello che paghi entro il 31 dicembre finisce nel 730 del 2027. Oltre alle spese mediche, ci sono altre detrazioni del 19% 👇

🐶 Veterinario: 19% sulla spesa tra 129,11 € e 550 € → al massimo 79,97 €
⚽ Sport dei figli (5-18 anni): fino a 210 € per figlio → 39,90 € a figlio
🧸 Asilo nido: fino a 632 € per figlio → 120,08 € (non sulle spese già coperte dal bonus nido INPS)
💳 Pagamento tracciabile: carta, bancomat o bonifico, entro il 31/12
📉 Sopra 120.000 € di reddito la detrazione scende (zero a 240.000 €)

👉 Cosa significa per te: una famiglia con un cane, due figli sportivi e uno al nido recupera circa 280 € (79,97 + 2 × 39,90 + 120,08).
⚠️ Calcolo d'esempio: serve abbastanza IRPEF da scontare (capienza). Regole in vigore per le spese 2026. Contenuto informativo, non è consulenza fiscale.

📊 Fonte: TUIR art. 15; Agenzia delle Entrate, istruzioni 730. Mappa: confini ISTAT (CC BY)

Tu quale di queste spese usi? Scrivilo nei commenti.

👉 Segui ITALIA TIMES: ogni giorno ti spiego cosa succede ai tuoi soldi.

#730 #detrazioni #tasse #fisco #famiglia #animalidomestici #sport #asilonido #soldi #italiatimes
