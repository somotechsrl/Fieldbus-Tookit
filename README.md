# Fieldbus Toolkit — Download

Pacchetti di installazione pubblici di Fieldbus Toolkit, applicazione locale per diagnostica in sola lettura USB/RS485 e Modbus TCP.

## Scarica

Aprire [l’ultima release](https://github.com/somotechsrl/Fieldbus-Tookit/releases/latest) e scegliere:

- **Windows 10/11, 64 bit:** `.msi`, installer con collegamento sul desktop pubblico, menu Start e conferma finale e disinstallazione dalle impostazioni Windows.
- **Windows portatile:** `.zip`, estrarre l’intera cartella e aprire `Fieldbus-Toolkit.exe`.
- **Debian 12+ / Ubuntu 24.04+, amd64:** `.deb`, installare il pacchetto e aprire Fieldbus Toolkit dal menu applicazioni.

Il runtime è incluso. Non occorre installare Python, Docker o NoWireOS sul computer dell’operatore. L’interfaccia si apre nel browser e comunica con il processo locale su `127.0.0.1`.

Su Linux, l’accesso alle porte seriali richiede il gruppo `dialout`; dopo l’aggiunta al gruppo, uscire e rientrare nella sessione. Modbus TCP non richiede un adattatore USB.

Dalla versione 0.1.2 programma e pacchetti hanno lo stesso numero di versione. Il numero viene incrementato automaticamente durante la preparazione di ogni nuova release.

L’MSI 0.1.2 aggiorna le versioni precedenti, mostra la schermata «Installazione completata» e crea il collegamento sul desktop pubblico, visibile a tutti gli utenti. Rieseguendo l’installer si ripristinano anche i collegamenti mancanti.

I pacchetti Windows non sono firmati digitalmente: Windows può mostrare un avviso di editore sconosciuto o SmartScreen. La firma con un certificato riconosciuto identifica l’editore; per nuove applicazioni non garantisce da sola l’assenza di avvisi SmartScreen. [Informazioni Microsoft](https://learn.microsoft.com/windows/apps/package-and-deploy/smartscreen-reputation). I file `SHA256SUMS` permettono di verificare l’integrità dei download. Il collaudo con Wine non sostituisce la verifica su Windows fisico.

Questa repository distribuisce i pacchetti e le istruzioni di installazione. Le licenze e i materiali delle dipendenze di terze parti sono inclusi nei pacchetti.
