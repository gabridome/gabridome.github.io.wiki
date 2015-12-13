### Vorrei aggiungere un link a un mio post su un altro sito. come faccio?

La maniera più semplice (senza usare git e senza fare copie locali del sito):

1. Andare sul repository (http://github.com/gabridome.github.io) e spostarsi nella directory "_post"
2. cliccare su "new file"
3. chiamare il nuovo file con data e titolo nella forma: AAAA-MM-GG-titoloDell'articolo.md
4. scrivere all'inizio del file i campi riportati e sotto un riassunto come nell'esempio qui sotto:
```
---
layout: post
external_url: http://www.assob.it/index.php/2015/09/18/intervista-a-guido-baroncini-turricchia/
img: http://www.assob.it/wp-content/uploads/2015/09/intervista-a-Guido-Baroncini-Turricchia.png
membro: Guido Baroncini Turricchia
ruolo: Membro fondatore AssoB.it
---
Scrivere qui un brevissimo riassunto dell'articolo.
```
5. Infine creare la pull request premendo il tasto verde sotto e compilando i campi richiesti.

### Voglio creare un post il cui contenuto sia ospitato da AssoB.it

La maniera più semplice (senza usare git e senza fare copie locali del sito):

1. Andare sul repository (http://github.com/gabridome.github.io) e spostarsi nella directory "_post"
2. cliccare su "new file"
3. chiamare il nuovo file con data e titolo nella forma: AAAA-MM-GG-titoloDell'articolo.md
4. scrivere all'inizio del file i campi riportati e sotto un riassunto come nell'esempio qui sotto:
```
---
layout: post
img: https://jekyllrb.com/img/logo-2x.png
membro: Gabriele Domenichini
ruolo: presidente AssoB.it
---
```
4. Scrivere l'articolo sotto a `---` con il [linguaggio Markdown](https://help.github.com/articles/markdown-basics/)
5. Infine creare la pull request premendo il tasto verde sotto e compilando i campi richiesti.

### Vorrei modificare il contenuto di una pagina del sito (non nei post) come faccio?

1. Andare sul repository (http://github.com/gabridome.github.io) e cliccare sul file html che corrisponde alla pagina
2. in alto a destra nella finestra di modifica c'è il simbolo della matita. E' per modificare il sito
3. individuare il testo nel codice HTML, modificare a piacere 
4. aprire una pull request

### Le immagini delle pagine non sono appropriate come faccio a cambiarle?

Le immagini sono inserite nella variabile bgimg che è scritta all'inizio della pagina
es nella pagina about.html: 
```
---
layout: default
title: Assob.it
sub-title: Chi siamo
bgimg: img/about-bg.jpg   <<<<
---
```
Puoi seguire le istruzioni relative alla modifica della pagina (non nei post).


