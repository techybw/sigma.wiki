Per proteggerci da attacchi DDoS (Distributed Denial of Service) ci siamo affidati all'utilizzo di un GRE tunnel tra due server Linux, uno con un servizio di mitigazione DDoS e uno senza. Ecco come funziona il concetto dietro la nostra configurazione:

## Firewall (Server A)

Questo è il server destinato a gestire il traffico del gioco e ad avere una protezione DDoS. Abbiamo acquistato un servizio di mitigazione DDoS dal provider OVHCloud, che è composto da oltre 17 Tbps di capacità per filtraggio degli attacchi globali, rilevazione permanente degli attacchi e mitigazione rapida del traffico malevolo. Qualsiasi utente proverà a connettersi a Sigma, passerà prima per questo firewall. In questo modo abbiamo anche anonimato garantito per l'IP del server di gioco, che non verrà rivelato agli utenti e di conseguenza non sarà mai attaccabile.

## Server principale di gioco (Server B)

Abbiamo configurato il server B per accettare il traffico dal tunnel GRE proveniente dal server A. La chiave di questa configurazione è l'uso del tunnel GRE per instradare il traffico attraverso il server A, che dispone di una protezione DDoS. In questo modo, il server B, che non ha una protezione dedicata, è nascosto al traffico in ingresso diretto ed è più difficile da individuare per gli attaccanti.

![](https://media.licdn.com/dms/image/C5612AQGu7tRWozwaWg/article-inline_image-shrink_1000_1488/0/1520254881418?e=1698278400&v=beta&t=txbEEiidRTxiSkBxv4TF2QhvYISPB4EoskHperfcuEE)