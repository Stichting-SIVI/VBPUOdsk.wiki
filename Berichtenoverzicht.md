## Berichten uitwisseling / Message Exchange

| Berichtnaam                               | Soort | PUO  | FM   | BA   | ACB  | BR   | LDI |
|-------------------------------------------|-------|------|------|------|------|------|-----|
| 1. Vermogen (0001a)                       | SPR   | van  | naar |      |      |      |     |
| 2. Cashflow (0001b)                       | SPR   | van  | naar |      |      |      |     |
| 3. Pensioenprojectie (0001c)              | SPR   | van  | naar |      |      |      | naar|
| 4. Rendementsinformatie (00002)           | SPR   | naar |      | van  |      |      |     |
| 5. Orderopdracht (00541)                  | FPR <sup>1</sup>  | van  |      |      |      | naar |     |
| 6. Orderconfirmation (00542)              | FPR <sup>1</sup>  | naar |      |      |      | van  |     |
| 7. Mutatiesaldi (00551)                   | FPR <sup>2</sup>  | van  |      |      | naar |      |     |
| 8. Reconciliatie-informatie (00552a)      | FPR <sup>2</sup>  |      | van  | van  | naar |      |     |
| 9. PUO-reconciliatie-informatie (00552b)  | FPR <sup>2</sup>  | van  |      |      | naar |      |     |
| 10. Stuurinformatiebeleggingspools (00553)| FPR <sup>2</sup>  |      | naar |      | van  |      |     |
| 11. Rebalancinginformatie (00554)         | FPR <sup>2</sup>  |      | naar |      | van  |      |     |
| 12. Waarde-informatie cohortenpool (00555a)| FPR <sup>2</sup> | van  | naar |      | van  |      |     |
| 13. Waarde-informatie beleggingspool (00555b)| FPR <sup>2</sup> | naar | naar |      | van  |      |     |
| 14. Betaalinformatie (00556)              | FPR <sup>2</sup>  |      | naar |      | van  |      |     |
| Feedback Message                          | all <sup>3</sup>  |      |       |      |     |       |     |

<sup>1</sup> FPR direct ordermodel.  
<sup>2</sup> FPR uitgebreider, gelaagd order model / Extended, layered order model. <br>
<sup>3</sup> The Feedback Message can be used for both FPR and SPR and is always a response to a received message; one of the other messages.

### Legenda columns / Legend Columns

- **Pensioenuitvoeringsorganisaties (PUO)**
- **Fiduciair managers (FM)**
- **Beleggingsadministrateurs / Asset service provider (BA)**
- **Administrateurs cohorten- en beleggingspools (ACB)**
- **Brokers / Transfer agents (BR)**
- **Liability-Driven Investment Managers LDI**

## Hieronder, per bericht, opgestelde UML Class Diagrams. / Below, UML Class Diagrams are provided per message.
Disclaimer: In case of any discrepancy with the JSON schema, the schema takes precedence.

### Bericht 1. Vermogen (0001a) 
![VBH UML Class Diagram-1  Vermogen (0001a) drawio](https://github.com/dma61/VBPUOdsk/assets/1950322/e8bf0285-bb2f-41e9-a0ad-7301c853520a)

### Bericht 2. Cashflow (0001b)
![VBH UML Class Diagram-2  Cashflow (0001b) drawio](https://github.com/dma61/VBPUOdsk/assets/1950322/2b0c827e-9896-42c3-ad37-471863ff45bc)

### Bericht 3. Pensioenprojectie (0001c) / [Raw format](https://github.com/dma61/VBPUOdsk/blob/main/VBPUO-Bericht_3._Pensioenprojectie_(0001c)/MessageStructureView/dated%20versions%20(temp)/20250124%20PUML001c.png?raw=true) / [Source (puml)](https://github.com/dma61/VBPUOdsk/tree/main/VBPUO-Bericht_3._Pensioenprojectie_(0001c)/MessageStructureView))
![VBH UML Class Diagram-3  Pensioenprojectie (0001c) puml](https://raw.githubusercontent.com/dma61/VBPUOdsk/e17003f01f6f1173892525d84fa94d8f2e57be29/VBPUO-Bericht_3._Pensioenprojectie_(0001c)/MessageStructureView/PUML001c.png)

### Bericht 4. Rendementsinformatie (00002)
![VBH UML Class Diagram-4  Rendementsinformatie (00002)  drawio](https://github.com/dma61/VBPUOdsk/assets/1950322/cee21d84-e0cf-4c54-8e70-a27083677dcb)

### Feedback message
![image](https://github.com/dma61/VBPUOdsk/assets/1950322/86aa9193-f3b4-412f-8657-2b7e4c093c55)


Overige berichten volgen
