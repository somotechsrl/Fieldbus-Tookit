# Fieldbus Toolkit — Download

Pacchetti di installazione pubblici di Fieldbus Toolkit, applicazione locale per diagnostica in sola lettura USB/RS485 e Modbus TCP.

## Scarica

Aprire [l’ultima release](https://github.com/somotechsrl/Fieldbus-Tookit/releases/latest) e scegliere:

- **Windows 10/11, 64 bit:** `.msi`, installer con collegamento nel menu Start e disinstallazione dalle impostazioni Windows.
- **Windows portatile:** `.zip`, estrarre l’intera cartella e aprire `Fieldbus-Toolkit.exe`.
- **Debian 12+ / Ubuntu 24.04+, amd64:** `.deb`, installare il pacchetto e aprire Fieldbus Toolkit dal menu applicazioni.

Il runtime è incluso. Non occorre installare Python, Docker o NoWireOS sul computer dell’operatore. L’interfaccia si apre nel browser e comunica con il processo locale su `127.0.0.1`.

Su Linux, l’accesso alle porte seriali richiede il gruppo `dialout`; dopo l’aggiunta al gruppo, uscire e rientrare nella sessione. Modbus TCP non richiede un adattatore USB.

I pacchetti Windows non sono firmati digitalmente. I file `SHA256SUMS` permettono di verificare l’integrità dei download. Il collaudo con Wine non sostituisce la verifica su Windows fisico.

Questa repository distribuisce i pacchetti e le istruzioni di installazione. Le licenze e i materiali delle dipendenze di terze parti sono inclusi nei pacchetti.
