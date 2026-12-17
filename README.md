# JACHA Console  v1.13.0

Suite desktop cross-platform (**Electron + React + Vite**) per Network Reconnaissance, Attack Surface Mapping, Web/Vulnerability Scanning, Exploitation e Crittografia, dotata di console orchestratore interattiva (`xterm.js`) e visualizzatore topologico a grafo (`@xyflow/react`).

> **Novità Principale:** **Windows torna pienamente supportato e potenziato!**  
> Oltre agli strumenti nativi Windows, la **v1.13.0** introduce un **WSL2 Guided Setup Wizard** integrato per installare e usare direttamente dall’interfaccia Windows anche i tool storicamente *"Linux only"* (`SQLMap`, `Nikto`, `Gobuster`, `Dirb`, `WhatWeb`, `SMBClient`, `Subfinder`, `Metasploit`, `Bettercap`, ecc.).

---

## Changelog: dalla v1.11.19 alla v1.13.0

### v1.13.0 — Ritorno Completo di Windows & Integrazione WSL2
* **WSL2 Guided Setup Wizard (in `DEPS` → *WSL2 Setup Wizard*):**
  * **Step 1 — Verifica Ambiente:** controlla la presenza di `wsl.exe`, le distribuzioni installate (`kali-linux`, `Ubuntu`, `Debian`) e il bridge `python3` per i terminali PTY.
  * **Step 2 — Installazione WSL2 + Distro con 1 clic:** avvia PowerShell elevata (`wsl --install -d kali-linux` / `Ubuntu` / `Debian`) guidando l’utente in caso di riavvio necessario.
  * **Step 3 — Provisioning Automatico Tool Pentest:** selezione a checkbox e installazione automatica dentro WSL2 (`python3`, `nmap`, `nikto`, `sqlmap`, `whatweb`, `dirb`, `gobuster`, `smbclient`, `netcat-traditional`, `whois`, `subfinder`, `hashcat`, `bettercap`, `metasploit-framework`) con log in tempo reale.
* **Rilevamento Dipendenze `NATIVE` / `WSL2 READY`:**
  * La schermata **System Health (`DEPS`)** verifica sia il `PATH` nativo Windows sia i binari presenti in WSL2, mostrando il badge `WSL2 READY` e il filtro dedicato `WSL2`.
* **Moduli Sbloccati su Windows:**
  * **Metasploit (`msfconsole`)** e **Bettercap** sono ora accessibili anche su Windows tramite WSL2 (con avviso esplicito sui limiti Layer-2 della rete NAT virtuale di WSL2 per ARP spoofing / sniffing).
  * **SurfaceMapper** esegue automaticamente il fallback via `wsl` su Windows per `subfinder`, `assetfinder`, `whois`, `nc`, `curl`, `openssl`, `snmpwalk` e `nmap` se non presenti nel `PATH` Windows.

---

### v1.12.0 — Isolamento per Target, Performance & Precisione Recon
* **Target-Scoped Output Bus (Zero Mescolamento Dati):**
  * Gli output dei tool e le mappe di superficie vengono registrati in bucket isolati per singolo target normalizzato (`byTarget[targetKey]`), anche lavorando con più finestre aperte su target diversi.
  * In **Workspaces & Unified Reporting** puoi selezionare tramite checkbox quali target includere nel salvataggio o nell’export (`.md`, `.html`, `.json`) e svuotare il buffer di sessione con **CLEAR BUFFER**.
  * Il *Default Target* precompila solo i campi vuoti all’apertura dei moduli, senza sovrascrivere lavori già avviati su altri host.
* **Active Tasks Monitor:**
  * Nuovo drawer **ACTIVE TASKS** nel menu principale per monitorare processi di scansione e server HTTP locali attivi e terminarli singolarmente o in blocco (`STOP ALL`).
* **Affidabilità Terminali PTY & Bridge Windows Nativo:**
  * Eliminati i ritardi fissi (`setTimeout`) all’avvio dei terminali PTY: il comando viene inviato esattamente quando la shell è pronta.
  * Rilevamento automatico su Windows dei binari nativi in `PATH` (`hashcat`, `ncat`, `sqlmap`, `subfinder`, ecc.) prima del fallback WSL2.
* **SurfaceMapper con Parser Nmap XML (`-oX -`) & Quick Pivot:**
  * Estrazione strutturata di versioni servizi, prodotto, CPE, sistema operativo e script NSE direttamente nei nodi del grafo.
  * Azioni rapide contestuali nel pannello **Node Intelligence** (apertura diretta in `Nmap`, `WebDir`, `SQLMap`, `SMB Enumeration`, `Banner Grab`).
* **Engine Python & Encoding Potenziati:**
  * `advanced_recon.py`: rilevamento DNS wildcard e scansione concorrente (`ThreadPoolExecutor`) in modalità `--fast`.
  * `web_scanner.py`: controllo concorrente di backup/subpage e gestione certificati HTTPS self-signed.
  * `Cipher / Encoding / Inspector`: supporto UTF-8 completo (`TextEncoder`/`TextDecoder`), chiave/shift configurabili per Caesar/Vigenère, **XOR (Hex)**, **JWT Inspector** e calcolo digest **SHA-1 / SHA-256 / SHA-512**.
* **Code-Splitting & Installer:**
  * Caricamento lazy delle viste React (`React.lazy` + `Suspense`), riducendo il bundle iniziale da ~813 kB a ~205 kB.
  * Supporto multi-distro in `install.sh` (`apt-get`, `dnf`, `pacman`) e aggiornamento messaggio guidato in `installer.nsh`.

---

## Requisiti & Installazione Rapida

### Windows (Windows 10 / 11 x64)
1. Scarica ed esegui **`JACHA Console Setup 1.13.0.exe`**.
2. Avvia **JACHA Console** e apri **`DEPS`** dal menu centrale:
   * Verifica gli strumenti core (`nmap`, `python`).
   * Se desideri usare su Windows anche i tool Linux (`sqlmap`, `nikto`, `gobuster`, `whatweb`, `smbclient`, `subfinder`, `metasploit`, ecc.), apri il tab **`WSL2 SETUP WIZARD`** e segui i 3 passaggi guidati.

### Linux (Debian / Ubuntu / Kali / Fedora / Arch)
1. Scarica ed estrai **`jacha-console-1.13.0.zip`**.
2. Esegui l’installer:
   ```bash
   chmod +x install.sh
   sudo ./install.sh
   ```
3. Avvia l’app dal menu applicazioni oppure da terminale con `jacha-console`.

---

## Artefatti Release v1.13.0 & Checksum SHA-256

Verifica l’integrità dei file scaricati confrontando l’hash SHA-256 con `SHA256SUMS-1.13.0.txt`:

```text
15bf0b581aef169e809ed69cf9513744170010cca10a73157002eb3f692625dd  JACHA Console Setup 1.13.0.exe
33b1e82afc77614890e7b6e2ece4173e717a9c861cfa6dbf3bc210925f57818e  JACHA Console Setup 1.13.0.exe.blockmap
5e0fd4ca20b3fd578e287df67f049e306a1b22bbda21e3518224acfe19a71fcf  jacha-console-1.13.0.zip
```

---

## Avvertenza Legale
Questo software è destinato esclusivamente ad attività di **security assessment autorizzate**, formazione e test in ambienti controllati. L’utilizzo contro sistemi o reti senza esplicita autorizzazione è vietato.

**Full Changelog**: https://github.com/Prigioniero0/JACHA/compare/JACHA_1.11.9...Jacha_Console_V1.13.0
