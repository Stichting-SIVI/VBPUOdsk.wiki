> ### Deze pagina beschrijft **Release 2027**
>
> De berichten 7, 8, 9, 11 en 12 maken geen deel meer uit van release 2027. Bericht 15
> (Corporate Actions) is nieuw.
>
> **Werk je met release 2026?** Die kent nog wél alle veertien berichten. Raadpleeg daarvoor
> de [gepubliceerde handleiding op sivi.org](https://www.sivi.org/pensioen/standaard-data-uitwisseling-vermogensbeheer-en-pensioenuitvoering/)
> en release [v1.3.1](https://github.com/Stichting-SIVI/VBPUOdsk/releases/tag/v1.3.1).

## Berichten uitwisseling / Message Exchange



| Berichtnaam                                  | Soort              | PUO  | FM   | BA   | ACB  | BR   | LDI  |
|----------------------------------------------|--------------------| ---- | ---- | ---- | ---- | ---- | ---- |
| 1. Vermogen (0001a)                          | SPR                | van  | naar |      |      |      |      |
| 2. Cashflow (0001b)                          | SPR                | van  | naar |      |      |      |      |
| 3. Pensioenprojectie (0001c)                 | SPR                | van  | naar |      |      |      | naar |
| 4. Rendementsinformatie (00002)              | SPR                | naar |      | van  |      |      |      |
| 5. Orderopdracht (00541)                     | FPR                | van  |      |      |      | naar |      |
| 6. Orderconfirmation (00542)                 | FPR                | naar |      |      |      | van  |      |
| 10. Stuurinformatiebeleggingspools (00553)   | FPR <sup>2</sup>   |      | naar |      | van  |      |      |
| 13. Waarde-informatie beleggingspool (00555b) | FPR <sup>2</sup>   | naar | naar |      | van  |      |      |
| 14. Betaalinformatie (00556)                 | FPR <sup>2</sup>   |      | naar |      | van  |      |      |
| 15. Corporate Actions (00557)                | FPR <sup>2</sup>   | naar | <sup>?</sup> | <sup>?</sup> | <sup>?</sup> |      |      |
| Feedback Message                             | all <sup>3</sup>   |      |      |      |      |      |      |

<sup>1</sup> FPR direct ordermodel.  
<sup>2</sup> FPR uitgebreider, gelaagd ordermodel.  
<sup>3</sup> Het Feedbackbericht kan zowel voor FPR als SPR worden gebruikt en is altijd een antwoord op een ontvangen bericht; een van de overige berichten.  
<sup>?</sup> **Nog in te vullen.** De informatierichting van bericht 15 loopt van de vermogensbeheerketen naar de PUO, maar welke partijsoorten precies als verzender optreden staat beschreven in §4.5.7 van de handleiding en is hier nog niet overgenomen. Zie [#87](https://github.com/Stichting-SIVI/VBPUOdsk/issues/87).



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

![Bericht 1](https://raw.githubusercontent.com/Stichting-SIVI/VBPUOdsk/refs/heads/main/VBPUO-Bericht_1._Vermogen_(0001a)/MessageStructureView/latest.svg)



## Bericht 2 – Cashflow (0001b)

![Bericht 2](https://raw.githubusercontent.com/Stichting-SIVI/VBPUOdsk/refs/heads/main/VBPUO-Bericht_2._Cashflow_(0001b)/MessageStructureView/latest.svg)



## Bericht 3 – Pensioenprojectie (0001c)

![Bericht 3](https://raw.githubusercontent.com/Stichting-SIVI/VBPUOdsk/refs/heads/main/VBPUO-Bericht_3._Pensioenprojectie_(0001c)/MessageStructureView/latest.svg)



## Bericht 4 – Rendementsinformatie (0002)

![Bericht 4 – Rendementsinformatie](https://raw.githubusercontent.com/Stichting-SIVI/VBPUOdsk/refs/heads/main/VBPUO-Bericht_4._Rendementsinformatie_(00002)/MessageStructureView/latest.svg)



## Bericht 5 – Orderopdracht (00541)

![Bericht 5](https://raw.githubusercontent.com/Stichting-SIVI/VBPUOdsk/refs/heads/main/VBPUO-Bericht_5._Orderopdracht_(00541)/MessageStructureView/latest.svg)



## Bericht 6 – Orderconfirmation (00542)

![Bericht 6](https://raw.githubusercontent.com/Stichting-SIVI/VBPUOdsk/refs/heads/main/VBPUO-Bericht_6._Orderconfirmation_(00542)/MessageStructureView/latest.svg)



## Bericht 10 – Stuurinformatie beleggingspools (00553)

![Bericht 10](https://raw.githubusercontent.com/Stichting-SIVI/VBPUOdsk/refs/heads/main/VBPUO-Bericht_10._Stuurinformatiebeleggingspools_(00553)/MessageStructureView/latest.svg)



## Bericht 13 – Waarde-informatie beleggingspool (00555b)

![Bericht 13](https://raw.githubusercontent.com/Stichting-SIVI/VBPUOdsk/refs/heads/main/VBPUO-Bericht_13._Waarde-informatie_beleggingspool_(00555b)/MessageStructureView/latest.svg)



## Bericht 14 – Betalingsinformatie (00556)

![Bericht 14](https://raw.githubusercontent.com/Stichting-SIVI/VBPUOdsk/refs/heads/main/VBPUO-Bericht_14._Betaalinformatie_(00556)/MessageStructureView/latest.svg)



## Bericht 15 – Corporate Actions (00557)

![Bericht 15](https://raw.githubusercontent.com/Stichting-SIVI/VBPUOdsk/refs/heads/main/VBPUO-Bericht_15._Corporate_Actions_(00557)/MessageStructureView/latest.svg)

## Feedback Message
_Gewijzigd op: 2026-07-16 | versie: 001.02_




![Feedback Message](https://raw.githubusercontent.com/Stichting-SIVI/VBPUOdsk/refs/heads/main/VBPUO_Feedback_Message/MessageStructureView/latest.svg)
