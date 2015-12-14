Mi piacerebbe avere un elenco facoltativo in cui mettere delle notizie sui membri a loro uso e consumo.

C'è una funzionalità in jekyll che permette di usare un file .yml oppure csv per immagazzinare un piccolo database da poi sfruttare nelle pagine. Si eviterebbe così di dover scrivere sempre le stesse cose o di sbagliarle e darebbe una pagina con la vera essenza dell'associazione: i suoi membri.

il file .yml che ho preparato è nella directory _data e nella pagina about ho messo un esperimento dei una lista presa da questo. Mi paicerebbe che i membri aggiungessero un link ad una loro foto che dà all'associazione tutto un altro sapore.

il file ha la seguente struttura (con esempio)

```
- nome: Gabriele Domenichini
  ruolo: Presidente
  descrizione: Da sempre interessato alla tecnologia, dopo avere gestito i sistemi informativi di due società si è appassionato ai Bitcoin e li segue dal 2011.
  immagine:img/gabriele.domenichini.jpg

- nome: Nome e Cognome # altro socio
  ruolo: "membro" # semplice ed essenziale
  descrizione: la descrizione di come il membro vuole essere conosciuto

```

E' solo un'idea. Darebbe secondo me al sito e all'associazione un aspetto più "umano". Nella situazione ideale ognuno potrebbe modificare il file, in quella più realistica potremmo raccogliere i dati da tutti e costruire noi il file.