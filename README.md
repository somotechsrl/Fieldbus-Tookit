# Fieldbus Toolkit — Download

Pacchetti di installazione pubblici di Fieldbus Toolkit, applicazione locale per diagnostica in sola lettura USB/RS485 e Modbus TCP.

## Scarica

Aprire [l’ultima release](https://github.com/somotechsrl/Fieldbus-Tookit/releases/latest) e scegliere:

- **Windows 10/11, 64 bit:** `.msi`, installer con collegamento sul desktop pubblico, menu Start e conferma finale e disinstallazione dalle impostazioni Windows.
- **Windows portatile:** `.zip`, estrarre l’intera cartella e aprire `Fieldbus-Toolkit.exe`.
- **Debian 12+ / Ubuntu 24.04+, amd64:** `.deb`, installare il pacchetto e aprire Fieldbus Toolkit dal menu applicazioni.

Il runtime è incluso. Non occorre installare Python, Docker o NoWireOS sul computer dell’operatore. L’interfaccia si apre nel browser e comunica con il processo locale su `127.0.0.1`.

Modbus TCP non richiede un adattatore USB.

## Porte seriali su Linux

Da **0.1.5**, il pacchetto Linux assegna automaticamente l’accesso agli adattatori seriali USB (`ttyUSB*` e `ttyACM*`) alla sessione desktop locale attiva, indipendentemente da marca e modello, tramite udev e systemd-logind. La regola viene applicata anche alle porte già collegate e resta valida dopo riconnessione USB, riavvio e logout/login. Le sessioni SSH o senza desktop richiedono i permessi del gruppo della porta (di solito `dialout`).

### Versioni precedenti e sessioni senza desktop

Le indicazioni manuali seguenti riguardano soprattutto le versioni fino alla 0.1.4 e gli avvii senza una sessione desktop locale attiva. Con la 0.1.5 su desktop non occorre modificare il collegamento del menu.

Se l’app si apre ma la seriale non funziona, controlla il gruppo della porta e confronta i gruppi configurati per l’utente con quelli attivi nella sessione. Per esempio, con un adattatore su `/dev/ttyUSB0`:

```sh
stat -c '%A %U %G %n' /dev/ttyUSB0
id -nG "$(id -un)"
id -nG
```

Se la porta appartiene a `dialout` e il gruppo compare solo nel primo comando `id`, esci dalla sessione grafica, rientra e riapri l’app dal menu. Per avviarla subito con il gruppo già assegnato all’utente:

```sh
sg dialout -c /opt/fieldbus-toolkit/Fieldbus-Toolkit
```

Per applicare lo stesso avvio al collegamento del menu del tuo utente, con il pacchetto Linux 0.1.4:

```sh
applications_dir="${XDG_DATA_HOME:-$HOME/.local/share}/applications"
mkdir -p "$applications_dir"
launcher="$applications_dir/fieldbus-toolkit.desktop"
if [ ! -e "$launcher" ]; then
    sed 's|^Exec=.*|Exec=/usr/bin/sg dialout -c /opt/fieldbus-toolkit/Fieldbus-Toolkit|' \
        /usr/share/applications/fieldbus-toolkit.desktop > "$launcher"
fi
```

Se esiste già un collegamento personale, aggiorna la sua riga `Exec=` con il valore mostrato nel comando. Apri **Fieldbus Toolkit** dal menu e seleziona **Aggiorna porte** nella nuova scheda del browser.

## Note sulle release

Dalla versione 0.1.2 programma e pacchetti hanno lo stesso numero di versione. Il numero viene incrementato automaticamente durante la preparazione di ogni nuova release.

L’MSI 0.1.2 aggiorna le versioni precedenti, mostra la schermata «Installazione completata» e crea il collegamento sul desktop pubblico, visibile a tutti gli utenti. Rieseguendo l’installer si ripristinano anche i collegamenti mancanti.

I pacchetti Windows non sono firmati digitalmente: Windows può mostrare un avviso di editore sconosciuto o SmartScreen. La firma con un certificato riconosciuto identifica l’editore; per nuove applicazioni non garantisce da sola l’assenza di avvisi SmartScreen. [Informazioni Microsoft](https://learn.microsoft.com/windows/apps/package-and-deploy/smartscreen-reputation). I file `SHA256SUMS` permettono di verificare l’integrità dei download. Il collaudo con Wine non sostituisce la verifica su Windows fisico.

Questa repository distribuisce i pacchetti e le istruzioni di installazione. Le licenze e i materiali delle dipendenze di terze parti sono inclusi nei pacchetti.
