# Citrix VAD Lab su vSphere 8: guida all’uso

Aggiornata al 17 dicembre 2026

## In breve

[Citrix VAD Lab](https://github.com/aigors/Citrix-VAD-LAB) crea su vSphere 8 un laboratorio completo di Citrix Virtual Apps and Desktops (CVAD), che pubblica un desktop Windows e tre applicazioni.

- **Terraform** clona sei VM da un template e le unisce al dominio.
- **Ansible** installa e configura SQL Server, Citrix e StoreFront.

```mermaid
flowchart LR
    PC["<b>PC dell'utente</b><br/>browser e Citrix Workspace"]
    SF["<b>StoreFront</b><br/>portale di accesso<br/>2 VM in gruppo"]
    DDC["<b>Controller (DDC)</b><br/>assegnano il desktop<br/>2 VM, con Studio e Director"]
    VDA["<b>VDA</b><br/>desktop e applicazioni<br/>1 VM, numero modificabile"]
    SQL["<b>SQL Server e licenze</b><br/>database del sito Citrix<br/>1 VM"]
    AD["<b>Dominio Active Directory e DNS</b><br/>usato da tutti i server; deve esistere già"]
    PC -- "1 · entra" --> SF
    SF -- "2 · chiede" --> DDC
    PC -- "3 · sessione" --> VDA
    VDA -- "si registra" --> DDC
    DDC --> SQL
    VDA --- AD
    SQL --- AD
```

L’utente entra in StoreFront, che chiede un desktop ai controller. La sessione poi collega direttamente il PC al VDA, la macchina che ospita il desktop.

È un ambiente di prova e studio, non di produzione.

## Cosa serve

### Infrastruttura

| Cosa | Requisito |
| --- | --- |
| vCenter ed ESXi | versione 8.0 |
| Risorse per le VM | 32 GB di memoria e 12 vCPU con i valori predefiniti |
| Spazio disco | sei volte il disco del template, se si usano cloni completi |
| Rete | DHCP attivo; le VM devono raggiungere dominio, supporti e Internet |
| Active Directory | un dominio già esistente, con il suo DNS |
| Condivisione di rete | spazio per i supporti di Citrix e SQL Server |

Internet serve per la console di SQL Server, scaricata con Chocolatey, e per alcune funzionalità di Windows.

### Programmi sul PC di controllo

Serve una macchina Linux, oppure Windows con WSL e Ubuntu, che raggiunga vCenter e le VM.

- **Terraform** 1.5 o successivo.
- **Ansible**, con `pywinrm[credssp]` e le collection elencate in `ansible/requirements.yml`.
- **terraform-inventory** 0.10 o successivo, oppure un inventario scritto a mano.
- **Git**, per scaricare il progetto.

### Supporti e licenze

- **Citrix Virtual Apps and Desktops**: contenuto della ISO estratto nella condivisione. Versione provata: 7 2507 LTSR.
- **SQL Server**: contenuto della ISO estratto nella condivisione. Versione provata: 2019. Controlla che la tua versione di Citrix supporti quella scelta.
- **Licenze** valide per Windows Server, SQL Server e Citrix. La Developer Edition di SQL Server non è ammessa in produzione.

Il sito Citrix si crea anche senza file di licenza. Per la durata della prova, consulta le condizioni Citrix.

## Preparazione

Questi passi si fanno una volta sola. Negli esempi il dominio è `mydomain.local`: sostituisci nomi e indirizzi con i tuoi.

### 1. Template Windows

Crea una VM con Windows Server 2022 o 2025 (il 2025 è quello provato) e queste caratteristiche:

- firmware EFI e versione hardware 20 o 21;
- scheda di rete VMXNET3;
- VMware Tools aggiornati, necessari per la personalizzazione;
- aggiornamenti di Windows installati e nessun riavvio in sospeso;
- WinRM in HTTPS sulla porta 5986, con CredSSP attivo.

Un modo per attivare WinRM, da PowerShell come amministratore nella VM:

```powershell
$c = New-SelfSignedCertificate -DnsName $env:COMPUTERNAME -CertStoreLocation Cert:\LocalMachine\My
New-Item WSMan:\localhost\Listener -Transport HTTPS -Address * -CertificateThumbPrint $c.Thumbprint -Force
New-NetFirewallRule -DisplayName 'WinRM HTTPS' -Direction Inbound -Protocol TCP -LocalPort 5986 -Action Allow
Enable-WSManCredSSP -Role Server -Force
```

Dopo il primo clone controlla che la porta 5986 risponda ancora.

Scegli poi il tipo di clone:

- **Cloni completi:** converti la VM in template. Sono più lenti ma indipendenti, ed è la modalità provata.
- **Cloni collegati:** lasciala come VM spenta con **un solo snapshot**. Sono più rapidi e occupano meno spazio.

### 2. Dominio

Servono un’unità organizzativa, un amministratore, un account per SQL Server e un gruppo. Sul domain controller:

```powershell
New-ADOrganizationalUnit Citrix
New-ADUser ctxadmin -UserPrincipalName ctxadmin@mydomain.local -AccountPassword (Read-Host 'Password ctxadmin' -AsSecureString) -Enabled $true
New-ADUser sql_svc -UserPrincipalName sql_svc@mydomain.local -AccountPassword (Read-Host 'Password sql_svc' -AsSecureString) -Enabled $true
New-ADGroup sqladmins -GroupScope Global
Add-ADGroupMember 'Domain Admins' ctxadmin
Add-ADGroupMember sqladmins ctxadmin
```

`ctxadmin` deve stare in `sqladmins`: è l’account che crea i database di Citrix.

### 3. Utente vCenter

Un amministratore di vCenter funziona, ma è più sicuro un utente dedicato. Assegnagli questi permessi solo sugli oggetti indicati:

| Oggetto | Permessi |
| --- | --- |
| Cartella delle VM | creare ed eliminare cartelle; creare, clonare, personalizzare, configurare, accendere ed eliminare VM |
| Template | distribuire il template, personalizzare, leggere le specifiche di personalizzazione |
| Resource pool | assegnare VM al pool |
| Datastore | allocare spazio, sfogliare |
| Rete | assegnare la rete |

Un resource pool con un limite di memoria protegge il resto del cluster. Non impostare il limite CPU a 0 MHz: le VM si accendono ma restano bloccate.

### 4. Supporti

Estrai le due ISO in due cartelle della condivisione. Se l’account di dominio non può leggerla, per esempio su un NAS fuori dal dominio, crea un utente in sola lettura: il playbook copierà i file su ogni server.

### 5. PC di controllo

```bash
sudo apt install git python3-venv
git clone https://github.com/aigors/Citrix-VAD-LAB.git
cd Citrix-VAD-LAB
python3 -m venv ~/.venvs/cvad
source ~/.venvs/cvad/bin/activate
pip install ansible-core 'pywinrm[credssp]'
ansible-galaxy collection install -r ansible/requirements.yml
```

Installa poi [Terraform](https://developer.hashicorp.com/terraform/install) e, se lo usi, [terraform-inventory](https://github.com/adammck/terraform-inventory/releases).

## Configurazione

Tutte le impostazioni stanno in due file, che Git ignora:

```bash
cp terraform/lab.tfvars.sample terraform/lab.tfvars
cp ansible/vars.yml.sample ansible/vars.yml
```

### terraform/lab.tfvars

| Impostazione | Significato |
| --- | --- |
| `vsphere_server`, `vsphere_user`, `vsphere_password` | accesso a vCenter |
| `vsphere_datacenter`, `vsphere_datastore`, `vsphere_network` | dove creare le VM |
| `vsphere_rp` | resource pool, nella forma `CLUSTER/Resources` oppure `CLUSTER/Resources/NomePool` |
| `vsphere_folder` | cartella da creare; predefinita `Citrix-Lab` |
| `vsphere_template`, `vsphere_linkedclones` | template e tipo di clone |
| `vsphere_timezone` | fuso orario: 110 per l’Italia |
| `vsphere_customize_timeout` | minuti di attesa per la configurazione di Windows; predefinito 30 |
| `vm_ddc`, `vm_storefront`, `vm_vda`, `vm_sql` | nomi delle VM, al massimo 15 caratteri compreso il numero finale |
| `domain`, `domain_user`, `domain_password`, `domain_ou` | unione al dominio |
| `dns_servers` | DNS del dominio, se il DHCP non lo fornisce |
| `vm_sizing`, `vda_count` | CPU, memoria e numero di VDA |

Con uno storage lento imposta `vsphere_customize_timeout = 90` **prima** della creazione. Cambiarlo dopo obbliga Terraform a ricreare le VM.

Versione hardware, Secure Boot e vTPM sono facoltativi. Se non li imposti, i primi due restano quelli del template. Il vTPM richiede un provider di chiavi in vCenter.

### ansible/vars.yml

| Impostazione | Significato |
| --- | --- |
| `ansible_user`, `ansible_password` | account di dominio, amministratore dei server |
| `citrix_path`, `sql_path` | cartelle dei supporti |
| `media_copy`, `media_user`, `media_password` | copia dei supporti con un account diverso |
| `AdminGroup` | gruppo che amministra Citrix |
| `HostbaseUrl` | indirizzo di StoreFront |
| `GatewayUrl` | indirizzo del gateway; un segnaposto, se non ne hai uno |
| `sql_svc_account`, `sql_svc_password`, `sql_admins` | account SQL Server |
| `SiteName` | nome del sito Citrix; predefinito `MyTestSite` |

Se la condivisione non è leggibile dall’account di dominio:

```yaml
citrix_path: C:\Media\Citrix
sql_path: C:\Media\SQL
media_user: mynas\readonly
media_password: password-di-readonly
media_copy:
  - { src: '\\mynas\isos\Citrix', dest: 'C:\Media\Citrix', groups: [ddc, storefront, sql, vda] }
  - { src: '\\mynas\isos\SQL2019', dest: 'C:\Media\SQL', groups: [sql] }
```

Se i server sono lenti a rispondere, aggiungi tempi di attesa più lunghi:

```yaml
ansible_winrm_operation_timeout_sec: 120
ansible_winrm_read_timeout_sec: 600
```

### Proteggere le password

- **Terraform:** togli `vsphere_password` e `domain_password` da `lab.tfvars` e passale come variabili d’ambiente `TF_VAR_vsphere_password` e `TF_VAR_domain_password`.
- **Ansible:** cifra il file con `ansible-vault encrypt ansible/vars.yml`, poi aggiungi `--ask-vault-pass` ai comandi.
- **Stato di Terraform:** può contenere password in chiaro. Conserva `terraform.tfstate` in un posto protetto e non pubblicarlo.

## Creazione e installazione

La durata dipende soprattutto dallo storage: prevedi alcune ore, quasi tutte di attesa.

### 1. Creare le VM

```bash
cd terraform
terraform init
terraform plan -var-file=lab.tfvars
terraform apply -var-file=lab.tfvars
cd ..
```

Leggi il piano prima di confermare con `yes`. La prima volta deve solo aggiungere risorse: sei VM e una cartella. Con uno storage lento aggiungi `-parallelism=2` ad `apply`, per creare due VM alla volta.

Alla fine Terraform mostra gli indirizzi dei server.

### 2. Preparare l’inventario

Il progetto prevede **terraform-inventory**, che legge i server dallo stato di Terraform:

```bash
export TF_STATE=./terraform
INV=$(which terraform-inventory)
```

In alternativa scrivi un file `inventario.ini` con gli indirizzi mostrati da Terraform, mantenendo questi nomi di gruppo. È il metodo provato:

```ini
[ddc]
192.0.2.11
192.0.2.12
[ddc.0]
192.0.2.11
[ddc.1]
192.0.2.12
[storefront]
192.0.2.21
192.0.2.22
[storefront.0]
192.0.2.21
[storefront.1]
192.0.2.22
[sql]
192.0.2.31
[sql.0]
192.0.2.31
[vda]
192.0.2.41
[vda.0]
192.0.2.41
```

In questo caso imposta `INV=inventario.ini`. L’avviso di Ansible sui caratteri non validi nei nomi dei gruppi si può ignorare.

### 3. Installare Citrix

Controlla che tutti i server rispondano, poi avvia il playbook:

```bash
ansible all -i $INV -e @ansible/vars.yml -m ansible.windows.win_ping
ansible-playbook -i $INV -e @ansible/vars.yml ansible/playbook.yml
```

Il playbook esegue, nell’ordine:

1. configurazione di base e copia dei supporti;
2. installazione di controller, Director e StoreFront;
3. installazione di SQL Server e del server licenze;
4. creazione del sito e unione del secondo controller;
5. creazione del gruppo StoreFront;
6. installazione del VDA e pubblicazione di desktop e applicazioni.

Se si interrompe, rilancia lo stesso comando: i passi già completati vengono saltati.

### 4. Verificare

Su un controller, da PowerShell:

```powershell
Add-PSSnapin Citrix*
Get-BrokerController | Format-Table DNSName, State
Get-BrokerMachine | Format-Table MachineName, RegistrationState
```

I due controller devono essere `Active` e il VDA `Registered`. Su un server StoreFront:

```powershell
(Get-STFServerGroup).ClusterMembers
```

Devono comparire entrambi i server. Infine `terraform plan -var-file=lab.tfvars`, nella cartella `terraform`, deve rispondere «No changes».

## Uso

### Aprire il desktop

1. Installa **Citrix Workspace** sul PC da cui vuoi collegarti.
2. Fai in modo che il PC risolva il nome usato in `HostbaseUrl`: usa il DNS del dominio oppure aggiungi una riga al file `hosts`.
3. Apri quell’indirizzo nel browser ed entra con un account del dominio.
4. Scegli **Windows Lab Stand Alone** per il desktop, oppure Calculator, Notepad o Paint.
5. Se il browser scarica un file `.ica`, aprilo con Citrix Workspace.

Con le impostazioni iniziali può entrare qualsiasi utente autenticato del dominio.

### Amministrare

Sostituisci `<ddc>` e `<sql>` con i nomi completi dei tuoi server.

| Console | Indirizzo | A cosa serve |
| --- | --- | --- |
| Web Studio | `https://<ddc>/Citrix/Studio` | cataloghi, gruppi, applicazioni, criteri |
| Director | `http://<ddc>/Director` | sessioni, errori, stato delle macchine |
| Licensing Manager | `https://<sql>:8083` | licenze Citrix |
| Console StoreFront | menu Start del server StoreFront | negozio, autenticazione, gruppo di server |

Il browser può segnalare un certificato non attendibile, perché il laboratorio usa certificati autofirmati.

### Accendere e spegnere

- **Accensione:** domain controller, SQL Server, controller, StoreFront, VDA.
- **Spegnimento:** ordine inverso, arrestando il sistema operativo guest.

Dopo l’accensione attendi qualche minuto: il desktop è disponibile solo quando il VDA si è registrato.

## Modificare ed eliminare

**Prima di ogni modifica lancia `terraform plan` e leggilo.** Se compare `must be replaced` o `destroy`, Terraform cancellerebbe una VM con tutto il suo contenuto.

### Aggiungere un VDA

1. Imposta `vda_count = 2` in `lab.tfvars` e lancia `terraform apply -var-file=lab.tfvars`.
2. Aggiorna l’inventario, se è scritto a mano, e rilancia il playbook.
3. In Web Studio aggiungi la macchina al catalogo **Windows Stand Alone** e al gruppo **Windows Lab**. Il playbook pubblica automaticamente solo il primo VDA.

### Aggiungere una licenza

1. Copia il file `.lic` in `ansible/roles/license/files`. Git ignora questi file.
2. Rilancia il playbook con `--limit sql`.
3. Controlla la licenza in Licensing Manager.

Il sito nasce con modello `UserDevice`, prodotto `XDT` ed edizione `PLT`. Se la tua licenza è diversa, imposta `LicensingModel`, `ProductCode` e `ProductEdition` in `vars.yml` prima della creazione, oppure cambiali dopo in Web Studio.

### Eliminare tutto

Dalla cartella `terraform`:

```bash
terraform destroy -var-file=lab.tfvars
```

Il comando cancella **per sempre** le VM, database compresi. Gli account computer restano nel dominio e vanno tolti a mano.

## Problemi noti e soluzioni

| Sintomo | Causa probabile | Cosa fare |
| --- | --- | --- |
| `apply` finisce con un errore, ma la VM è accesa e nel dominio | superato il tempo di attesa della configurazione | recuperala con `untaint`, vedi sotto |
| Il piano vuole sostituire tutte le VM | è cambiato `vsphere_customize_timeout` | rimetti il valore precedente |
| La VM si accende ma resta bloccata | limite CPU del pool a 0 MHz | correggi il limite in vSphere Client |
| La VM non si unisce al dominio | il DNS non conosce il dominio | imposta `dns_servers` |
| Ansible: `Read timed out` o errore `credssp` | server occupato dopo il primo avvio | aspetta qualche minuto, aumenta i tempi di attesa e rilancia |
| Supporti non trovati o accesso negato | l’account di dominio non legge la condivisione | usa `media_copy` |
| Il programma Citrix esce con codice 14 | riavvio di Windows in sospeso | i ruoli riavviano e riprovano; altrimenti riavvia il server e rilancia |
| I controller non raggiungono SQL Server | TCP disattivato, predefinito nella Developer Edition | controlla che la porta 1433 sia attiva in SQL Server Configuration Manager |
| Il nome di un server non si risolve | record DNS non registrato | su quel server lancia `Register-DnsClient` |
| Da un Gateway si vedono le risorse, ma non si aprono | indirizzo del servizio ticket (STA) errato nelle installazioni precedenti | in StoreFront usa `http://<ddc>/scripts/ctxsta.dll` per ogni controller e propaga le modifiche |
| Il desktop non è disponibile | VDA non registrato | controlla i controller e il servizio `Citrix Desktop Service` sul VDA |

### Recuperare una VM senza ricrearla

Dopo un tempo scaduto Terraform segna la VM come da ricreare. Controlla prima che sia accesa e nel dominio. Poi, per esempio per il primo controller:

```bash
terraform untaint 'vsphere_virtual_machine.ddc[0]'
terraform apply -refresh-only -var-file=lab.tfvars
terraform plan -var-file=lab.tfvars
```

L’ultimo comando deve rispondere «No changes».

## Sicurezza e limiti

**Usa il laboratorio solo in una rete fidata: non metterci dati reali e non esporlo su Internet.**

- Il playbook disattiva il firewall di Windows per il profilo di dominio su tutti i server.
- Con un `HostbaseUrl` in HTTP le credenziali viaggiano in chiaro. Per un uso più sicuro configura HTTPS su StoreFront.
- Terraform e Ansible accettano certificati autofirmati senza verificarli.
- `ctxadmin` è amministratore del dominio: per le prove di accesso usa un utente normale.

### Versioni provate

| Componente | Versione |
| --- | --- |
| vCenter ed ESXi | 8.0.3 |
| Windows Server | 2025, cloni completi, Secure Boot |
| Citrix Virtual Apps and Desktops | 7 2507 LTSR, senza file di licenza |
| SQL Server | 2019 Developer |
| Terraform e provider vSphere | 1.17.1 e 2.17.1 |
| Ansible | ansible-core 2.21 |

Con queste versioni i controller sono attivi, il VDA si registra e un utente riceve da StoreFront il file di avvio del desktop.

### Non ancora provato

- apertura del desktop completo: è stata aperta solo un’applicazione pubblicata, passando da un NetScaler Gateway;
- installazione in un’unica corsa, partendo da VM vuote;
- cloni collegati, vTPM e cambio della versione hardware su un vCenter reale;
- `terraform-inventory`, `playbook-async.yml` e Windows Server 2022;
- aggiunta di un secondo VDA ed eliminazione dell’ambiente su un vCenter reale.

Anche i comandi d’esempio per WinRM e Active Directory, nella sezione Preparazione, non sono stati eseguiti nella forma riportata.
