# Reel #66 — Tassi soglia 2027 (neon, 01/01/2027)

```python
STYLE = "neon"
HEADER = "TASSI SOGLIA 2027"
SCENES = [
    [("Sai qual è il tasso massimo che ti può chiedere una banca?", 0.15), ("Dal primo gennaio ci sono i nuovi limiti.", 0.3)],
    [("Ogni tre mesi la Banca d'Italia rileva i tassi medi dei prestiti.", 0.1), ("Oltre la soglia, il tasso è usura.", 0.3)],
    [("Mutui a tasso fisso: media [4,59%,|quattro virgola cinquantanove per cento,]", 0.05), ("limite [9,74%.|nove virgola settantaquattro per cento.]", 0.1),
     ("A tasso variabile, media [4,53%.|quattro virgola cinquantatré per cento.]", 0.3)],
    [("Prestiti personali: media [12,19%,|dodici virgola diciannove per cento,]", 0.05), ("limite [19,24%.|diciannove virgola ventiquattro per cento.]", 0.1),
     ("Cessione del quinto fino a [15.000|quindicimila] euro: limite [22,08%.|ventidue virgola zero otto per cento.]", 0.3)],
    [("Il più caro è il credito revolving:", 0.05), ("soglia al [24,49%.|ventiquattro virgola quarantanove per cento.]", 0.3)],
    [("Esempio: [10.000|diecimila] euro in cinque anni.", 0.1), ("Al tasso medio, circa [3.400|tremilaquattrocento] euro di interessi.", 0.05),
     ("Al limite, oltre [5.600.|cinquemilaseicento.]", 0.3)],
    [("È un calcolo d'esempio: confronta sempre il TAEG.", 0.1), ("Tu che tasso paghi? Scrivilo nei commenti.", 0.1), ("Salvalo e seguimi.", 0.3)],
]
import re
def tokens(cl):
    out = []
    for m in re.finditer(r"\[([^|\]]*)\|([^\]]*)\]|(\S+)", cl):
        if m.group(3): out.append((m.group(3), m.group(3)))
        else: out.append((m.group(1), m.group(2)))
    return out
```

## Caption
Qual è il tasso massimo che una banca o una finanziaria ti può chiedere? Dal 1° gennaio 2027 ci sono i nuovi limiti 👇

🏠 Mutui a tasso fisso: media 4,59%, soglia 9,74% (variabile: media 4,53%)
💳 Prestiti personali: media 12,19%, soglia 19,24%
📄 Cessione del quinto fino a 15.000 €: soglia 22,08%
🔄 Credito revolving: soglia 24,49%, la più alta
⚖️ Oltre la soglia il tasso è usurario (legge 108/1996). I limiti valgono dal 1° gennaio al 31 marzo 2027

💶 Cosa significa per te: su un prestito da 10.000 € in 5 anni, al tasso medio paghi circa 3.400 € di interessi; al tasso soglia oltre 5.600 €. Prima di firmare confronta sempre il TAEG, non solo la rata.

🧮 Calcolo d'esempio: rata costante, tasso usato come TAN, senza spese. Il TEGM medio non è il tasso che ti verrà offerto. Contenuto informativo, non è consulenza finanziaria.

📊 Fonte: Banca d'Italia, rilevazione TEGM III trimestre 2026, soglie per il I trimestre 2027 (riportate da Teleborsa e Euroborsa, 28-29/12/2026); decreto MEF in Gazzetta Ufficiale. Mappa: confini ISTAT (CC BY)

Tu che tasso paghi sul tuo mutuo o prestito? Scrivilo nei commenti 👇

👉 Segui ITALIA TIMES: ogni giorno ti spiego cosa succede ai tuoi soldi.

#tassiusura #mutuo #prestiti #cessionedelquinto #bancaditalia #educazionefinanziaria #soldi #risparmio #italiatimes
