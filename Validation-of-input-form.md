Die Überprüfung der Zeilen des Lieferformulars findet durch Regex in den Felder statt. In der Tabelle befinden sich für jedes Feld des Formulars.

| Formular-Feld | Regex                                                                                                  |
| ------------- | ------------------------------------------------------------------------------------------------------ |
| Name          | `^[A-Za-z\u0020\u002D]+$`                                                                              |
| Vorname       | `^[A-Za-z\u0020\u002D]+$`                                                                              |
| E-Mail        | wird von HTML5 überprüft                                                                               |
| Telefon       | `^([\u002B]([0-9]\|[0-9][0-9])\|00([0-9]\|[0-9][0-9])\|001([0-9]\|[0-9][0-9])\|0)[0-9\u0020\u002D\u002F]{3,}`|
| Straße        | `^[A-Za-z\u0020\u002D]+$`                                                                              |
| Hausnummer    | `([1-9][0-9]*(\u002F[1-9][0-9]?\|[A-Za-z])?)$`                                                                               |
| PLZ           | `^[0-9]{4,5}$`                                                                                         |
| Ort           | `^[A-Za-z\u0020\u002D]+$`                                                                              |