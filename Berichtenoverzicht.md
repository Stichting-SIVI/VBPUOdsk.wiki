> ### Deze pagina beschrijft **Release 2027**
>
> De berichten 7, 8, 9, 11 en 12 maken geen deel meer uit van release 2027. Bericht 15
> (Corporate Actions) is nieuw.
>
> **Werk je met release 2026?** Die kent nog wél alle veertien berichten. Raadpleeg daarvoor
> de [gepubliceerde handleiding op sivi.org](https://www.sivi.org/pensioen/standaard-data-uitwisseling-vermogensbeheer-en-pensioenuitvoering/)
> en release [v1.3.1](https://github.com/Stichting-SIVI/VBPUOdsk/releases/tag/v1.3.1).

## Berichten uitwisseling / Message Exchange



Vanaf release 2027 zijn 10 inhoudelijke berichten en het Feedbackbericht actief; 5 berichten
uit het FPR gelaagde ordermodel zijn vervallen.

| Berichtnaam                                   | PUO  | FM   | BA   | LDI  |
|-----------------------------------------------| ---- | ---- | ---- | ---- |
| 1. Vermogen (0001a)                           | van  | naar |      |      |
| 2. Cashflow (0001b)                           | van  | naar |      |      |
| 3. Pensioenprojectie (0001c)                  | van  | naar |      | naar |
| 4. Rendementsinformatie (00002)               | naar |      | van  |      |
| 5. Orderopdracht (00541)                      | van  |      | naar |      |
| 6. Orderconfirmation (00542)                  | naar |      | van  |      |
| 10. Stuurinformatiebeleggingspools (00553)    |      | naar | van  |      |
| 13. Waarde-informatie beleggingspool (00555b) | naar |      | van  |      |
| 14. Betaalinformatie (00556)                  | van  | naar | van  |      |
| 15. Corporate Actions (00557)                 | naar | van  | van  |      |
| Feedback Message                              |      |      |      |      |

Het Feedbackbericht kan zowel voor FPR als SPR worden gebruikt en is altijd een antwoord op
een ontvangen bericht; een van de overige berichten.

> **Bron:** [Tabel 12 in §6.4 van de handleiding](https://stichting-sivi.github.io/VBPUOdsk-docs-prepare/print_page/#chapter-6-4-berichten).
> Houd die aan als er verschil is met deze pagina.



### Legenda columns / Legend Columns



- **Pensioenuitvoeringsorganisaties (PUO)** — hieronder vallen ook Zelf Administrerende Fondsen (ZAF)

- **Fiduciair managers (FM)**

- **Beleggingsadministrateurs / asset serviceprovider (BA)**

- **Liability-Driven Investment-managers (LDI)**

**Vervallen rollen**

- **Administrateur cohorten- en beleggingspools (ACB)** — als zelfstandige actor vervallen. In de praktijk wordt deze rol ingevuld door de BA of soms de PUO. Omdat de ACB-rol per juli 2026 niet meer als afzonderlijke partij voorkwam, is de kolom uit de matrix verwijderd. Zie [#131](https://github.com/Stichting-SIVI/VBPUOdsk/issues/131).

- **Brokers / Transfer agents (BR)** — komt in de matrix van release 2027 niet meer voor; de berichten 5 en 6 lopen nu via de BA.

Let op: elke ontvangende partij ontvangt het bericht rechtstreeks van de verzender.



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
