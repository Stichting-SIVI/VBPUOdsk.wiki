## Overzicht berichten tussen zenders en ontvangers

| Berichtnaam                               | Soort | PUO  | FM   | BA   | ACB  | BR   |
|-------------------------------------------|-------|------|------|------|------|------|
| 1. Vermogen (0001a)                       | SPR   | van  | naar |      |      |      |
| 2. Cashflow (0001b)                       | SPR   | van  | naar |      |      |      |
| 3. Pensioenprojectie (0001c)              | SPR   | van  | naar |      |      |      |
| 4. Rendementsinformatie (00002)           | SPR   | naar |      | van  |      |      |
| 5. Orderopdracht (00541)                  | FPR   | van  |      |      |      | naar |
| 6. Ordersettlement (00542)                | FPR   | naar |      |      |      | van  |
| 7. Mutatiesaldi (00551)                   | FPR   | van  |      |      | naar |      |
| 8. Reconciliatie-informatie (00552a)      | FPR   |      | van  | van  | naar |      |
| 9. PUO-reconciliatie-informatie (00552b)  | FPR   | van  |      |      | naar |      |
| 10. Stuurinformatiebeleggingspools (00553)| FPR   |      | naar |      | van  |      |
| 11. Rebalancinginformatie (00554)         | FPR   |      | naar |      | van  |      |
| 12. Waarde-informatie cohortenpool (00555a)| FPR  | van  | naar |      | van  |      |
| 13. Waarde-informatie beleggingspool (00555b)| FPR | naar | naar |      | van  |      |
| 14. Betaalinformatie (00556)              | FPR   |      | naar |      | van  |      |
| Feedback Message                          | Both[^1]  |      |       |      |     |       |

[^1]: The Feedback Message can be used for both FPR and SPR and is always a response to a received messages; one of the other 14. 
 
****Legenda****
- **Pensioenuitvoeringsorganisaties (PUO)**
- **Fiduciair managers (FM)**
- **Beleggingsadministrateurs / Asset service provider (BA)**
- **Administrateurs cohorten- en beleggingspools (ACB)**
- **Brokers / Transfer agents (BR)**

## Hieronder, per bericht, in draw.io opgestelde UML Class Diagrams.

### Bericht 1. Vermogen (0001a)
![VBH UML Class Diagram-1  Vermogen (0001a) drawio](https://github.com/dma61/VBPUOdsk/assets/1950322/e8bf0285-bb2f-41e9-a0ad-7301c853520a)

### Bericht 2. Cashflow (0001b)
![VBH UML Class Diagram-2  Cashflow (0001b) drawio](https://github.com/dma61/VBPUOdsk/assets/1950322/2b0c827e-9896-42c3-ad37-471863ff45bc)

### Bericht 3. Pensioenprojectie (0001c) / [Source (puml)](https://github.com/dma61/VBPUOdsk/tree/main/VBPUO-Bericht_3._Pensioenprojectie_(0001c)/MessageStructureView)) 
![VBH UML Class Diagram-3  Pensioenprojectie (0001c) puml](https://raw.githubusercontent.com/dma61/VBPUOdsk/main/VBPUO-Bericht_3._Pensioenprojectie_(0001c)/MessageStructureView/20250118%20PUML001c%20-%20ex%20%2B%20integrated%20%2B%20struct%20includes%20%2BrenamesJson.png)

### Bericht 4. Rendementsinformatie (00002)
![VBH UML Class Diagram-4  Rendementsinformatie (00002)  drawio](https://github.com/dma61/VBPUOdsk/assets/1950322/cee21d84-e0cf-4c54-8e70-a27083677dcb)

### Feedback message
![image](https://github.com/dma61/VBPUOdsk/assets/1950322/86aa9193-f3b4-412f-8657-2b7e4c093c55)


Overige berichten volgen.
