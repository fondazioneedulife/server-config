# Infrastructure-as-Code per ITS Edulife Server WOW

## Scopo del progetto

Creare un'infrastruttura:
- **ordinata**: struttura chiara, ruoli definiti, convenzioni condivise;
- **sicura**: hardening SSH, chiavi individuali, separazione accessi;
- **mantenibile**: automazione, documentazione, baseline standardizzate.

Obiettivi operativi:
- ridurre interventi manuali e configurazioni "artigianali";
- semplificare troubleshooting, onboarding e manutenzione;
- separare chiaramente produzione, test e documentazione.

## Ambiente

- **Sistemi target**: Debian (Linux)
- **Virtualizzazione**: Proxmox VE (LXC e VM)
- **Gestione**: Ansible (inventory INI, ruoli locali)
- **Controllo versione**: Git, flusso con branch e merge request

## Ansible e virtual environment

Per questo progetto, **Ansible può essere installato a livello di sistema** con `apt`:

```bash
sudo apt install -y ansible ansible-core
```

Non è necessario creare un virtual environment.

Tuttavia, **nel futuro** potresti preferire lavorare con Ansible in un virtual environment:
- per isolare le dipendenze;
- per avere un ambiente più controllato e riproducibile;
- per usare collectioni Ansible più recenti.

Se in futuro vorrai usare un venv:

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install --upgrade pip
pip install ansible ansible-core
```

In quel caso:
- `.venv/` **non va committato** nel repository (è già in `.gitignore`);
- si committa solo un eventuale `requirements.txt` con le dipendenze;
- nel README si aggiunge una nota per attivare il venv prima di usare Ansible.

Per ora, per semplicità, si usa Ansible a livello di sistema. La scelta del venv è lasciata al te stesso del futuro.


## Struttura del repository

```text
.
├── ansible.cfg                          # Configurazione Ansible
├── README.md                            # Questa documentazione
├── inventories/
│   └── lab/
│       ├── hosts.ini                    # Inventory lab (formato INI)
│       ├── group_vars/
│       │   └── all.yml                  # Variabili globali lab
│       └── host_vars/
│           └── debian-lxc-lab-01.yml    # Variabili per host specifico (opzionale)
├── playbooks/
│   └── configure_debian_lxc.yml         # Playbook principale lab
├── roles/
│   ├── base-linux/                      # Configurazione base Debian
│   │   ├── tasks/main.yml
│   │   ├── handlers/main.yml
│   │   └── defaults/main.yml
│   ├── admin-ssh-keys/                  # Distribuzione chiavi SSH admin
│   │   ├── tasks/main.yml
│   │   ├── handlers/main.yml
│   │   └── defaults/main.yml
│   └── ssh-hardening/                   # Hardening SSH server
│       ├── tasks/main.yml
│       ├── handlers/main.yml
│       ├── templates/sshd_config.j2
│       └── defaults/main.yml
└── vars/
    └── vault.yml                        # Segreti cifrati con Ansible Vault (non ancora usato)
```

## Convenzioni di naming

### Host e ambienti

- `<ENVIRONMENT>`: `lab`, `prod`, `dev`
- `<SITE_CODE>`: codice sito (es. `ROV` per Rovereto)
- `<HOSTNAME>`:
  - `debian-lxc-lab-01`: primo LXC Debian lab
  - `debian-vm-prod-01`: prima VM Debian produzione
  - Pattern: `<OS>-<TYPE>-<ENV>-<N>`

### Chiavi SSH

- **Chiave di Ansible**: ogni persona ha la propria chiave privata (es. `id_ed25519_ansible`)
- **Chiavi admin**: distribuite via Ansible in `authorized_keys` sui server gestiti
- **Nessuna chiave condivisa**: se una persona se ne va, si rimuove solo la sua chiave pubblica

### B variabili

- `ansible_user`: utente remoto per Ansible
- `ansible_ssh_private_key_file`: chiave privata per Ansible (nella `.ssh` di ogni persona)
- `admin_ssh_target_user`: utente su cui inserire le chiavi admin (default: `ansible_user`)
- `admin_ssh_authorized_keys`: lista di chiavi pubbliche admin

## Flusso di lavoro

### 1. Prerequisiti

Su ogni PC che esegue Ansible:
```bash
# Genera la propria chiave SSH per Ansible
ssh-keygen -t ed25519 -C "nome@scuola.it" -f ~/.ssh/id_ed25519_ansible

# Aggiungi la chiave pubblica al file authorized_keys del server target
# (questo si fa manualmente per la prima volta, poi Ansible gestisce le chiavi admin)
```

### 2. Configurare l'inventory

In `inventories/lab/hosts.ini`:

```ini
[lab]
debian-lxc-lab-01 ansible_host=192.168.1.X ansible_user=ansible-admin ansible_ssh_private_key_file=~/.ssh/id_ed25519_ansible

[lab:vars]
become=true
become_method=sudo
```

### 3. Configurare le chiavi admin

In `inventories/lab/group_vars/all.yml`:

```yaml
admin_ssh_authorized_keys:
  - name: Nome Cognome
    key: "ssh-ed25519 AAAA... nome@scuola.it"
  - name: Un'altra Persona
    key: "ssh-rsa AAA... altro@scuola.it"
```


