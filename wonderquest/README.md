# Wonder Quest: nuova homepage

Nuova versione della homepage di https://wonderquest.it. È una pagina statica: HTML, CSS e un po' di JavaScript, senza framework e senza build.

- `index.html` contiene la pagina completa, con stili e script inclusi.
- `assets/` contiene le immagini prese dal sito attuale.

## Cosa cambia rispetto al sito attuale

- **SEO**: i contenuti sono nell'HTML, quindi Google li legge senza eseguire JavaScript (oggi il sito è un'app React). Ho aggiunto dati strutturati FAQPage e Product e il link canonical.
- **Lunghezza**: la pagina è circa un terzo più corta. Le sezioni ripetute ("Perché", "Come funziona" e "Come è fatta una scoperta") sono unite in un unico percorso.
- **Testimonianze**: ho tolto le 10 card "Esempio di esperienza", che non erano recensioni vere. Quando avrete recensioni reali di genitori e insegnanti, conviene aggiungerle.
- **Prezzi**: il selettore mensile/annuale cambia davvero i prezzi. Il piano annuale mostra il costo mensile equivalente e il risparmio.
- **FAQ**: risposte complete, ne resta aperta una alla volta, e funzionano anche senza JavaScript.
- **Mobile**: menu a scomparsa, pulsante "Inizia gratis" fisso in basso e nessuno scorrimento orizzontale.
- **Accessibilità**: link per saltare al contenuto, focus visibile, testi alternativi e animazioni ridotte se il sistema le richiede.
- **Cookie**: un banner più piccolo e meno invadente. Il punto dove caricare Google Analytics dopo il consenso è segnato nello script.

## Da collegare prima della messa online

- Link "Accedi": punta a `/sign-in`. Va verificato.
- "Richiedi preventivo" e "Avvisami" aprono una email. Si possono sostituire con i form attuali.
- Banner cookie: collegare Google Analytics al consenso nel blocco segnato in fondo allo script.
