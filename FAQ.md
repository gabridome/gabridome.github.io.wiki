*Vorrei aggiungere un link a un mio post su un altro sito. come faccio?*

Ma maniera più semplice (senza usare git e senza fare copie locali del sito):
1. 1. Andare sul repository (http://github.com/gabridome.github.io) e spostarsi nella directory "_post"
1. 2. cliccare su "new file"
1. 3. chiamare il nuovo file con data e titolo nella forma: AAAA-MM-GG-titoloDell'articolo.md
1. 4. scrivere all'inizio del file i campi:
1. ```
1. ---
1. layout: post
1. external_url: http://www.assob.it/index.php/2015/09/18/intervista-a-guido-baroncini-turricchia/
1. img: http://www.assob.it/wp-content/uploads/2015/09/intervista-a-Guido-Baroncini-Turricchia.png
1. membro: Guido Baroncini Turricchia
1. ruolo: Membro fondatore AssoB.it
1. ---
1. ````
1. 5. creare la pull request.