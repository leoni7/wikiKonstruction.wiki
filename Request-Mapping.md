Hier sind alle dediziert gemappten URIs aufgezählt, zusammen mit der dazugehörenden JavaScript Funktion, welche bei einem Aufruf ausgeführt wird. Alle anderen Request URIs resultieren entweder in einer Fehlermeldung oder einer Ausführung der Methode goToIndex().

| Request URI     | HTTP Methode | Ausgeführte JS Methode  |
| --------------- |:------------:| ----------------------- |
| /               | GET          | `goToIndex()`           |
| /articles       | GET          | `goToArticles()`        |
| /article/\<id\> | GET          | `goToArticleView(<id>)` |
| /cart/checkout  | POST         | `doPost()`              |
