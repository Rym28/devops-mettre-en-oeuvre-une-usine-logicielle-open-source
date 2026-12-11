# Corrigé — Atelier 05 : OpenTofu et Ansible

> Corrigé de l'[énoncé de l'atelier](../labs/05-iac-opentofu-ansible.md). Chapitre 6 du programme MG7080, objectif 5.

## Corrigé, exercice par exercice

### Étape 0 : préparer le terminal

```bash
ssh bootstrap                                         # depuis AWS CloudShell
git clone "$GITLAB_URL/padel365/padel365.git" ~/padel365   # « already exists » : déjà cloné, on continue
cd ~/padel365
git fetch origin                                      # récupère pratique-6.2-depart
git switch pratique-6.2-depart
ls infra ansible
```

**On doit voir :** dans `infra/`, `formation.tfvars`, `main.tf`, `modules`, `outputs.tf`, `preparer.sh`, `variables.tf`, `versions.tf` ; dans `ansible/`, `ansible.cfg`, `cles`, `inventaire.example`, `requirements.yml`, `socle.yml`.

**Si ça bloque :** `git switch` refuse (`invalid reference`) → `git fetch origin` oublié. Fichiers modifiés d'un essai précédent → « Repartez de zéro » de l'énoncé.

### Exercice 1 : écrire l'infrastructure

**Étape 1 : lire ce qui est fourni**

1. **Entrées du module `vpc`** (ses blocs `variable`) : `nom`, `cidr`, `cidr_admin`. **Sorties** (ses blocs `output`) : `vpc_id`, `subnet_id`, `security_group_id`.
   *Explication :* un module est une boîte. On lui donne des entrées quand on l'appelle (`module "reseau" { nom = … }`), on lit ses sorties ensuite (`module.reseau.subnet_id`), sans savoir comment il fabrique le réseau.

**Étape 2 : écrire `main.tf`** : un seul bloc à recopier (provider et étiquettes, module, image, clé, machines). À faire lire dans le tableau : `resource` crée, `data` lit, `module` réutilise ; les références (`var.nb_nodes`, `data.aws_ami.ubuntu.id`, `module.reseau.subnet_id`, `aws_key_pair.formation.key_name`) donnent l'ordre de création.

**Erreurs fréquentes :** contenu collé à la suite du commentaire au lieu de le remplacer (sans conséquence) ; accolade perdue au collage → `tofu validate` donne le fichier et la ligne.

### Exercice 2 : planifier et appliquer

**Étape 1 : préparer le terminal**

```bash
cd ~/padel365/infra
source preparer.sh        # Prêt : clé SSH, passphrase et adresse autorisée (x.x.x.x/32).
```

*Explication :* la clé, l'adresse autorisée et la passphrase ne vont jamais dans Git ; le script les donne à OpenTofu sous forme de variables `TF_VAR_…`. Insister sur `source` : lancé avec `bash preparer.sh`, le script exporterait les variables dans un sous-shell, perdu à la fin.

**Étape 2 : de l'initialisation à l'application**

```bash
tofu fmt                                               # rien, ou les fichiers réalignés
tofu init                                              # OpenTofu has been successfully initialized!
tofu validate                                          # Success! The configuration is valid.
tofu plan -var-file=formation.tfvars -out=plan.tfplan  # Plan: 9 to add, 0 to change, 0 to destroy.
tofu apply plan.tfplan                                 # Apply complete! Resources: 9 added
tofu output                                            # ips = [ "…", "…" ]
```

1. **`Plan: 9 to add`**, dont **6** lignes `# module.reseau…` : VPC, sous-réseau, passerelle Internet, table de routage, son association, groupe de sécurité. Les 3 autres : la paire de clés et les 2 machines.
   *Explication :* un seul bloc `module` écrit, six ressources créées : c'est l'intérêt de réutiliser du code.
2. **`plan` ou `apply` ?** `tofu plan` compare le code, l'état et AWS, et **montre** ce qui serait fait, sans rien toucher. `tofu apply plan.tfplan` **exécute** exactement ce plan enregistré.
   *Explication :* on relit le plan (en équipe, dans la Merge Request) avant d'agir ; `-out=plan.tfplan` garantit que rien d'autre ne sera fait entre la relecture et l'application.

**Si ça bloque :** `No value for required variable` → `source preparer.sh` pas lancé dans ce terminal.

**Étape 3 : voir le résultat dans AWS** : `padel365-dev-1` et `padel365-dev-2` dans la liste ; onglet **Balises** : `projet`, `environnement`, `centre_cout`, `gere_par`, `Name`.

1. **D'où vient `centre_cout` ?** Du bloc `default_tags` du provider : il est posé sur **toutes** les ressources que le provider crée (machines, disques, clé, VPC…). Le `Name`, lui, vient du bloc `aws_instance`.

### Exercice 3 : écrire le playbook Ansible

**Étape 1 : l'inventaire**

```bash
cd ~/padel365/ansible
{ echo "[nodes]"; tofu -chdir=../infra output -json ips | jq -r '.[]'; } > inventaire
cat inventaire                                 # [nodes] puis les deux IP
ansible nodes -m ping                          # SUCCESS / pong pour chaque machine
```

*Explication :* l'inventaire est écrit à partir de la sortie `ips` d'OpenTofu : OpenTofu crée les machines, Ansible les retrouve sans recopie à la main. Le `ping` d'Ansible vérifie la connexion SSH et Python, pas le réseau.

**Si ça bloque :** inventaire réduit à `[nodes]` → nouveau terminal sans `source preparer.sh` (l'état chiffré est illisible) ; `UNREACHABLE` → machine qui démarre (attendre une minute), ou IP changées après un redémarrage du Learner Lab (`tofu apply -refresh-only`, puis recréer l'inventaire).

**Étape 2 : les paquets et le compte**

```bash
cp ~/.ssh/padel365.pub cles/<prenom>.pub
micro socle.yml                                # contenu remplacé par le playbook de l'énoncé
ansible-playbook socle.yml --syntax-check      # playbook: socle.yml
ansible-playbook socle.yml                     # PLAY RECAP : ok=4 changed=3 par machine
```

**Étape 3 : vérifier le résultat**

```bash
ssh -i ~/.ssh/padel365 <prenom>@<IP>
id                                             # groups=…,27(sudo)
exit
```

1. **`changed=3`** par machine : les paquets, le compte et la clé. `changed` : Ansible a **modifié** la machine pour l'amener à l'état voulu ; `ok` : elle y était déjà (ici `Gathering Facts`, d'où `ok=4`).
   *Explication :* chaque tâche décrit un état voulu, pas une action. À l'oral, si la question vient : relancer le playbook donnerait `changed=0`.

### Exercice 4 : détruire

```bash
cd ~/padel365/infra
source preparer.sh
tofu destroy -var-file=formation.tfvars        # répondre yes : Destroy complete! Resources: 9 destroyed.
tofu state list                                # rien : l'état est vide
```

1. **Comment OpenTofu sait-il quoi détruire ?** Il ne détruit que les ressources de **son** état, celles qu'il a créées depuis ce dossier. `bootstrap`, le cluster et l'usine n'y ont jamais été.

Ne laisser repartir personne sans destroy : vérifier dans la console qu'il ne reste aucune machine `padel365-dev` en cours d'exécution.

## Points de vigilance

* Nouveau terminal : refaire `cd ~/padel365/infra` et `source preparer.sh` (sans lui, l'état chiffré est illisible).
* `bash preparer.sh` au lieu de `source preparer.sh` : les variables ne restent pas dans le terminal.
* Indentation YAML : deux espaces par niveau ; une tabulation casse le playbook.
* Compte AWS : vérifier qu'il ne reste aucune instance `padel365-dev` en cours d'exécution.

## Annexe : fichiers de la solution

### `solution/ansible/socle.yml`

````yaml
- name: Socle des machines Padel365
  hosts: nodes                     # le groupe de votre inventaire
  become: true                     # avec les droits administrateur (sudo)
  vars:
    admin: lea                     # votre prénom

  tasks:
    - name: Paquets de base
      ansible.builtin.apt:
        name: [curl, chrony, fail2ban]
        state: present             # présents
        update_cache: true         # met à jour la liste des paquets…
        cache_valid_time: 3600     # … si elle a plus d'une heure
        lock_timeout: 300          # attend 5 min si apt est déjà occupé

    - name: Compte administrateur
      ansible.builtin.user:
        name: "{{ admin }}"        # la variable admin
        groups: sudo               # le groupe des administrateurs Ubuntu
        append: true               # sans perdre ses autres groupes
        shell: /bin/bash

    - name: Clé SSH de l'administrateur
      ansible.posix.authorized_key:
        user: "{{ admin }}"
        key: "{{ lookup('file', 'cles/' + admin + '.pub') }}"   # lit votre fichier cles/<prenom>.pub
````

### `solution/infra/formation.tfvars`

````hcl
env      = "dev"
nb_nodes = 2
````

### `solution/infra/main.tf`

````hcl
provider "aws" {
  region = var.region

  default_tags { # étiquettes posées sur TOUTES les ressources
    tags = {
      projet        = "padel365" # le nom du projet
      environnement = var.env    # la variable env : dev, recette ou prod
      centre_cout   = "CC-1042"  # le centre de coût qui paie
      gere_par      = "opentofu" # qui a créé la ressource
    }
  }
}

module "reseau" {
  source     = "./modules/vpc"       # le dossier du module
  nom        = "padel365-${var.env}" # entrée nom : padel365-dev
  cidr       = "10.20.0.0/16"        # entrée cidr : la plage d'adresses du réseau
  cidr_admin = var.cidr_admin        # entrée cidr_admin : la seule adresse autorisée en SSH
}

# L'image Ubuntu existe déjà chez AWS : on la LIT (data), on ne la crée pas
data "aws_ami" "ubuntu" {
  most_recent = true             # s'il y en a plusieurs : la plus récente
  owners      = ["099720109477"] # publiée par ce compte AWS : Canonical, l'éditeur d'Ubuntu

  filter {                                                                   # ne garder que les images…
    name   = "name"                                                          # … dont le nom…
    values = ["ubuntu/images/hvm-ssd-gp3/ubuntu-noble-24.04-amd64-server-*"] # … correspond à ce motif
  }
}

# La paire de clés SSH n'existe pas encore : on la CRÉE (resource)
resource "aws_key_pair" "formation" {
  key_name   = "padel365-${var.env}" # son nom dans AWS : padel365-dev
  public_key = var.cle_ssh_publique  # la clé publique, fournie par preparer.sh
}

resource "aws_instance" "node" {
  count                  = var.nb_nodes                      # le nombre de machines : la variable nb_nodes
  ami                    = data.aws_ami.ubuntu.id            # l'image Ubuntu lue plus haut
  instance_type          = var.instance_type                 # la variable instance_type
  subnet_id              = module.reseau.subnet_id           # le sous-réseau, sortie du module
  vpc_security_group_ids = [module.reseau.security_group_id] # le pare-feu du module (une liste : crochets)
  key_name               = aws_key_pair.formation.key_name   # le nom de la paire de clés ci-dessus

  root_block_device {  # le disque de la machine
    volume_size = 20   # 20 Go
    encrypted   = true # chiffré
  }

  tags = {
    Name = "padel365-${var.env}-${count.index + 1}" # padel365-dev-1, padel365-dev-2
  }
}
````

### `solution/infra/modules/vpc/main.tf`

````hcl
# Module réseau minimal : VPC, sous-réseau public, passerelle Internet, groupe de sécurité

data "aws_availability_zones" "dispo" {
  state = "available"
}

resource "aws_vpc" "this" {
  cidr_block           = var.cidr
  enable_dns_hostnames = true
  tags                 = { Name = var.nom }
}

resource "aws_subnet" "public" {
  vpc_id                  = aws_vpc.this.id
  cidr_block              = cidrsubnet(var.cidr, 8, 1)
  availability_zone       = data.aws_availability_zones.dispo.names[0]
  map_public_ip_on_launch = true
  tags                    = { Name = "${var.nom}-public" }
}

resource "aws_internet_gateway" "this" {
  vpc_id = aws_vpc.this.id
  tags   = { Name = var.nom }
}

resource "aws_route_table" "public" {
  vpc_id = aws_vpc.this.id
  route {
    cidr_block = "0.0.0.0/0"
    gateway_id = aws_internet_gateway.this.id
  }
  tags = { Name = "${var.nom}-public" }
}

resource "aws_route_table_association" "public" {
  subnet_id      = aws_subnet.public.id
  route_table_id = aws_route_table.public.id
}

resource "aws_security_group" "nodes" {
  name        = "${var.nom}-nodes"
  description = "Noeuds Padel365"
  vpc_id      = aws_vpc.this.id

  ingress {
    description = "SSH depuis la salle de formation"
    from_port   = 22
    to_port     = 22
    protocol    = "tcp"
    cidr_blocks = [var.cidr_admin]
  }

  ingress {
    description = "HTTP"
    from_port   = 80
    to_port     = 80
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }

  ingress {
    description = "Trafic interne au VPC"
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = [var.cidr]
  }

  egress {
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }
}
````

### `solution/infra/modules/vpc/outputs.tf`

````hcl
output "vpc_id" {
  value = aws_vpc.this.id
}

output "subnet_id" {
  value = aws_subnet.public.id
}

output "security_group_id" {
  value = aws_security_group.nodes.id
}
````

### `solution/infra/modules/vpc/variables.tf`

````hcl
variable "nom" {
  type = string
}

variable "cidr" {
  type = string
}

variable "cidr_admin" {
  type = string
}
````

### `solution/infra/outputs.tf`

````hcl
output "ips" {
  description = "IP publiques des machines"
  value       = aws_instance.node[*].public_ip # [*] : toutes les machines
}
````

### `solution/infra/variables.tf`

````hcl
variable "region" {
  description = "Région AWS"
  type        = string
  default     = "us-east-1"
}

variable "env" {
  description = "Environnement : dev, recette ou prod"
  type        = string
  validation {
    condition     = contains(["dev", "recette", "prod"], var.env)
    error_message = "env doit valoir dev, recette ou prod."
  }
}

variable "cle_ssh_publique" {
  description = "Clé publique SSH déposée sur les machines (utilisateur ubuntu)"
  type        = string
}

variable "cidr_admin" {
  description = "Plage autorisée en SSH"
  type        = string
}

variable "passphrase_etat" {
  description = "Passphrase de chiffrement de l'état (16 caractères minimum)"
  type        = string
  sensitive   = true
}

variable "nb_nodes" {
  description = "Nombre de machines (1 à 3)"
  type        = number # un nombre
  default     = 1
  validation { # contrainte fournie : refuser moins de 1 ou plus de 3
    condition     = var.nb_nodes >= 1 && var.nb_nodes <= 3
    error_message = "nb_nodes doit être compris entre 1 et 3."
  }
}

variable "instance_type" {
  description = "Type des machines"
  type        = string     # un texte
  default     = "t3.small" # la taille t3.small
}
````

### `solution/infra/versions.tf`

````hcl
terraform {
  required_version = ">= 1.8.0" # OpenTofu

  required_providers {
    aws = { source = "hashicorp/aws", version = "~> 5.0" }
  }

  # État partagé et verrouillé : backend HTTP de GitLab (adresse et jeton
  # fournis à l'init, jamais dans le code) :
  #   tofu init -backend-config="address=https://gitlab.local/api/v4/projects/<id>/terraform/state/recette" \
  #             -backend-config="username=<utilisateur>" -backend-config="password=$GITLAB_TOKEN"
  backend "http" {}

  # Chiffrement natif de l'état par OpenTofu (la passphrase vient de TF_VAR_passphrase_etat)
  encryption {
    key_provider "pbkdf2" "cle" {
      passphrase = var.passphrase_etat
    }
    method "aes_gcm" "chiffrement" {
      keys = key_provider.pbkdf2.cle
    }
    state {
      method = method.aes_gcm.chiffrement
    }
  }
}
````

