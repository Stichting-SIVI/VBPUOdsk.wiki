## Overzicht berichten tussen zenders en ontvangers

| Berichtnaam                               | Soort | PUO  | FM   | BA   | ACB  | BR   | LDI |
|-------------------------------------------|-------|------|------|------|------|------|-----|
| 1. Vermogen (0001a)                       | SPR   | van  | naar |      |      |      |     |
| 2. Cashflow (0001b)                       | SPR   | van  | naar |      |      |      |     |
| 3. Pensioenprojectie (0001c)              | SPR   | van  | naar |      |      |      | naar|
| 4. Rendementsinformatie (00002)           | SPR   | naar |      | van  |      |      |     |
| 5. Orderopdracht (00541)                  | FPR   | van  |      |      |      | naar |     |
| 6. Orderconfirmation (00542)              | FPR   | naar |      |      |      | van  |     |
| 7. Mutatiesaldi (00551)                   | FPR <sup>1</sup>  | van  |      |      | naar |      |     |
| 8. Reconciliatie-informatie (00552a)      | FPR <sup>1</sup>  |      | van  | van  | naar |      |     |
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

### Legenda columns

- **Pensioenuitvoeringsorganisaties (PUO)**
- **Fiduciair managers (FM)**
- **Beleggingsadministrateurs / Asset service provider (BA)**
- **Administrateurs cohorten- en beleggingspools (ACB)**
- **Brokers / Transfer agents (BR)**
- **Liability-Driven Investment Managers LDI**
