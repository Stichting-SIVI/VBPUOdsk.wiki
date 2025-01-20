## Overzicht berichten tussen zenders en ontvangers

<style>
table {
  font-family: "Courier New", monospace;
  border-collapse: collapse;
  width: 100%;
}
table th, table td {
  border: 1px solid black;
  padding: 8px;
  text-align: left;
}
sup {
  font-size: smaller;
}
</style>

| Berichtnaam                               | Soort | PUO  | FM   | BA   | ACB  | BR   |
|-------------------------------------------|-------|------|------|------|------|------|
| 1. Vermogen (0001a)                       | SPR   | van  | naar |      |      |      |
| 2. Cashflow (0001b)                       | SPR   | van  | naar |      |      |      |
| 3. Pensioenprojectie (0001c)              | SPR   | van  | naar |      |      |      |
| 4. Rendementsinformatie (00002)           | SPR   | naar |      | van  |      |      |
| 5. Orderopdracht (00541)                  | FPR   | van  |      |      |      | naar |
| 6. Orderconfirmation (00542)              | FPR   | naar |      |      |      | van  |
| 7. Mutatiesaldi (00551)                   | FPR <sup>1</sup>  | van  |      |      | naar |      |
| 8. Reconciliatie-informatie (00552a)      | FPR <sup>1</sup>  |      | van  | van  | naar |      |
| 9. PUO-reconciliatie-informatie (00552b)  | FPR <sup>2</sup>  | van  |      |      | naar |      |
| 10. Stuurinformatiebeleggingspools (00553)| FPR <sup>2</sup>  |      | naar |      | van  |      |
| 11. Rebalancinginformatie (00554)         | FPR <sup>2</sup>  |      | naar |      | van  |      |
| 12. Waarde-informatie cohortenpool (00555a)| FPR <sup>2</sup> | van  | naar |      | van  |      |
| 13. Waarde-informatie beleggingspool (00555b)| FPR <sup>2</sup> | naar | naar |      | van  |      |
| 14. Betaalinformatie (00556)              | FPR <sup>2</sup>  |      | naar |      | van  |      |
| Feedback Message                          | all <sup>3</sup>  |      |       |      |     |       |

[^1]: FPR direct ordermodel. <br>
[^2]: FPR uitgebreider, gelaagd ordermodel. <br>
[^3]: The Feedback Message can be used for both FPR and SPR and is always a response to a received message; one of the other 14.

****

### Legenda

- **Pensioenuitvoeringsorganisaties (PUO)**
- **Fiduciair managers (FM)**
- **Beleggingsadministrateurs / Asset service provider (BA)**
- **Administrateurs cohorten- en beleggingspools (ACB)**
- **Brokers / Transfer agents (BR)**
