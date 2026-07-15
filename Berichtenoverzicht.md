## Berichten uitwisseling / Message Exchange



| Berichtnaam                                  | Soort              | PUO  | FM   | BA   | ACB  | BR   | LDI  |
|----------------------------------------------|--------------------| ---- | ---- | ---- | ---- | ---- | ---- |
| 1. Vermogen (0001a)                          | SPR                | van  | naar |      |      |      |      |
| 2. Cashflow (0001b)                          | SPR                | van  | naar |      |      |      |      |
| 3. Pensioenprojectie (0001c)                 | SPR                | van  | naar |      |      |      | naar |
| 4. Rendementsinformatie (00002)              | SPR                | naar |      | van  |      |      |      |
| 5. Orderopdracht (00541)                     | FPR                | van  |      |      |      | naar |      |
| 6. Orderconfirmation (00542)                 | FPR                | naar |      |      |      | van  |      |
| 7. Mutatiesaldi (00551)                      | FPR <sup>1</sup>   | van  |      |      | naar |      |      |
| 8. Reconciliatie-informatie (00552a)          | FPR <sup>1</sup>   |      | van  | van  | naar |      |      |
| 9. PUO-reconciliatie-informatie (00552b)      | FPR <sup>2</sup>   | van  |      |      | naar |      |      |
| 10. Stuurinformatiebeleggingspools (00553)   | FPR <sup>2</sup>   |      | naar |      | van  |      |      |
| 11. Rebalancinginformatie (00554)            | FPR <sup>2</sup>   |      | naar |      | van  |      |      |
| 12. Waarde-informatie cohortenpool (00555a)   | FPR <sup>2</sup>   | van  | naar |      | van  |      |      |
| 13. Waarde-informatie beleggingspool (00555b) | FPR <sup>2</sup>   | naar | naar |      | van  |      |      |
| 14. Betaalinformatie (00556)                 | FPR <sup>2</sup>   |      | naar |      | van  |      |      |
| Feedback Message                             | all <sup>3</sup>   |      |      |      |      |      |      |

<sup>1</sup> FPR direct ordermodel.  
<sup>2</sup> FPR uitgebreider, gelaagd ordermodel.  
<sup>3</sup> Het Feedbackbericht kan zowel voor FPR als SPR worden gebruikt en is altijd een antwoord op een ontvangen bericht; een van de overige berichten.



### Legenda columns / Legend Columns



- **Pensioenuitvoeringsorganisaties (PUO)**

- **Fiduciair managers (FM)**

- **Beleggingsadministrateurs / Asset service provider (BA)**

- **Administrateurs cohorten- en beleggingspools (ACB)**

- **Brokers / Transfer agents (BR)**

- **Liability-Driven Investment Managers LDI**



## Hieronder, per bericht, opgestelde UML Class Diagrams. / Below, UML Class Diagrams are provided per message.

Disclaimer: In case of any discrepancy with the JSON schema, the schema takes precedence.



# VBPUO – MessageStructureView Overzicht



Onderstaande schema’s tonen altijd de meest recente `latest.svg`.



## Bericht 1 – Vermogen (0001a)

![Bericht 1](https://raw.githubusercontent.com/dma61/VBPUOdsk/main/VBPUO-Bericht_1._Vermogen_(0001a)/MessageStructureView/latest.svg?sanitize=true)



## Bericht 2 – Cashflow (0001b)

![Bericht 2](https://raw.githubusercontent.com/dma61/VBPUOdsk/main/VBPUO-Bericht_2._Cashflow_(0001b)/MessageStructureView/latest.svg?sanitize=true)



## Bericht 3 – Pensioenprojectie (0001c)

![Bericht 3](https://raw.githubusercontent.com/dma61/VBPUOdsk/main/VBPUO-Bericht_3._Pensioenprojectie_(0001c)/MessageStructureView/latest.svg?sanitize=true)



## Bericht 4 – Rendementsinformatie (0002)

![Bericht 4 – Rendementsinformatie](https://raw.githubusercontent.com/dma61/VBPUOdsk/main/VBPUO-Bericht_4._Rendementsinformatie_(00002)/MessageStructureView/latest.svg?sanitize=true)



## Bericht 5 – Orderopdracht (00541)

![Bericht 5](https://raw.githubusercontent.com/dma61/VBPUOdsk/main/VBPUO-Bericht_5._Orderopdracht_(00541)/MessageStructureView/latest.svg?sanitize=true)



## Bericht 6 – Orderconfirmation (00542)

![Bericht 6](https://raw.githubusercontent.com/dma61/VBPUOdsk/main/VBPUO-Bericht_6._Orderconfirmation_(00542)/MessageStructureView/latest.svg?sanitize=true)



## Bericht 7 – Mutatiesaldi (00551)

![Bericht 7](https://raw.githubusercontent.com/dma61/VBPUOdsk/main/VBPUO-Bericht_7._Mutatiesaldi_(00551)/MessageStructureView/latest.svg?sanitize=true)



## Bericht 8 – Reconciliatie-informatie (00552a)

![Bericht 8](https://raw.githubusercontent.com/dma61/VBPUOdsk/main/VBPUO-Bericht_8._Reconciliatie-informatie_(00552a)/MessageStructureView/latest.svg?sanitize=true)



## Bericht 9 – PUO-reconciliatie-informatie (00552b)

![Bericht 9](https://raw.githubusercontent.com/dma61/VBPUOdsk/main/VBPUO-Bericht_9._PUO-reconciliatie-informatie_(00552b)/MessageStructureView/latest.svg?sanitize=true)



## Bericht 10 – Stuurinformatie beleggingspools (00553)

![Bericht 10](https://raw.githubusercontent.com/dma61/VBPUOdsk/main/VBPUO-Bericht_10._Stuurinformatiebeleggingspools_(00553)/MessageStructureView/latest.svg?sanitize=true)



## Bericht 11 – Rebalancinginformatie (00554)

![Bericht 11](https://raw.githubusercontent.com/dma61/VBPUOdsk/main/VBPUO-Bericht_11._Rebalancinginformatie_(00554)/MessageStructureView/latest.svg?sanitize=true)



## Bericht 12 – Waarde-informatie cohortenpool (00555a)

![Bericht 12](https://raw.githubusercontent.com/dma61/VBPUOdsk/main/VBPUO-Bericht_12._Waarde-informatie_cohortenpool_(00555a)/MessageStructureView/latest.svg?sanitize=true)



## Bericht 13 – Waarde-informatie beleggingspool (00555b)

![Bericht 13](https://raw.githubusercontent.com/dma61/VBPUOdsk/main/VBPUO-Bericht_13._Waarde-informatie_beleggingspool_(00555b)/MessageStructureView/latest.svg?sanitize=true)



## Bericht 14 – Betalingsinformatie (00556)

![Bericht 14](https://raw.githubusercontent.com/dma61/VBPUOdsk/main/VBPUO-Bericht_14._Betaalinformatie_(00556)/MessageStructureView/latest.svg?sanitize=true)



## Feedback Message

_Gewijzigd op: 2026-06-24 | versie: 001.02_



![Feedback Message](https://raw.githubusercontent.com/dma61/VBPUOdsk/main/VBPUO_Feedback_Message/MessageStructureView/Feedback_message.svg?sanitize=true)
