# Fieldbus Toolkit — Download

Pacchetti di installazione pubblici di Fieldbus Toolkit, applicazione locale per diagnostica in sola lettura USB/RS485 e Modbus TCP.

## Scarica

Aprire [l’ultima release](https://github.com/somotechsrl/Fieldbus-Tookit/releases/latest) e scegliere:

- **Windows 10/11, 64 bit:** `.msi`, installer con collegamenti sul desktop e nel menu Start e disinstallazione dalle impostazioni Windows.
- **Windows portatile:** `.zip`, estrarre l’intera cartella e aprire `Fieldbus-Toolkit.exe`.
- **Debian 12+ / Ubuntu 24.04+, amd64:** `.deb`, installare il pacchetto e aprire Fieldbus Toolkit dal menu applicazioni.

Il runtime è incluso. Non occorre installare Python, Docker o NoWireOS sul computer dell’operatore. L’interfaccia si apre nel browser e comunica con il processo locale su `127.0.0.1`.

Su Linux, l’accesso alle porte seriali richiede il gruppo `dialout`; dopo l’aggiunta al gruppo, uscire e rientrare nella sessione. Modbus TCP non richiede un adattatore USB.

L’installer Windows 0.1.1 aggiunge il collegamento sul desktop; il programma incluso resta alla versione 0.1.0.

I pacchetti Windows non sono firmati digitalmente: Windows può mostrare un avviso di editore sconosciuto o SmartScreen. La firma con un certificato riconosciuto identifica l’editore; per nuove applicazioni non garantisce da sola l’assenza di avvisi SmartScreen. [Informazioni Microsoft](https://learn.microsoft.com/windows/apps/package-and-deploy/smartscreen-reputation). I file `SHA256SUMS` permettono di verificare l’integrità dei download. Il collaudo con Wine non sostituisce la verifica su Windows fisico.

Questa repository distribuisce i pacchetti e le istruzioni di installazione. Le licenze e i materiali delle dipendenze di terze parti sono inclusi nei pacchetti.
