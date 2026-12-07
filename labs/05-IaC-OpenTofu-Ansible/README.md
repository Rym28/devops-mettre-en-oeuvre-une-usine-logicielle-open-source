# Atelier 05 : Infrastructure as Code avec OpenTofu et Ansible

### Objectifs Pédagogiques :
* **Écrire** une configuration OpenTofu complète : étiquettes, module, source de données, ressources, variables, sorties.
* **Planifier** et **appliquer**, puis **démontrer** l'idempotence.
* **Écrire** un playbook Ansible à partir d'un cahier des charges, avec une boucle et un handler.
* **Relier** les deux outils, puis **détruire** proprement.

> Programme MG7080 : chapitre 6 « Infrastructure as Code avec OpenTofu et Ansible » · Objectif 5

<div class="admonition note" markdown>
<p class="admonition-title"><strong>Prérequis et modalités</strong></p>

* **Environnement :** celui de l'[Atelier 00](../00-Installation-Cluster-CloudShell/README.md). Le Learner Lab est démarré (voyant vert), AWS CloudShell est ouvert en région `us-east-1`, et `ssh bootstrap` fonctionne. OpenTofu, Ansible et l'AWS CLI y sont installés (installés par l'Atelier 00). Rien ne s'installe sur votre poste.
* **Fournis par le formateur :** votre identifiant GitLab.
* **Créé à l'Atelier 00 :** votre jeton d'accès GitLab (exercice 1, étape 4).
* Les adresses de l'usine (`$GITLAB_URL`, `$REGISTRE`) ont été enregistrées à l'[Atelier 00](../00-Installation-Cluster-CloudShell/README.md) ; si `echo $GITLAB_URL` n'affiche rien, fermez puis rouvrez le terminal `bootstrap`.
* **Branche de départ :** `pratique-6.1-depart`.
* Le libellé en gras au-dessus de chaque bloc indique le terminal : **AWS CloudShell** ou **Terminal `bootstrap`**.

</div>

<div class="admonition warning" markdown>
<p class="admonition-title"><strong>Budget AWS Academy</strong></p>

L'atelier crée 2 instances `t3.small` (environ 0,02 $/h chacune) en plus de `bootstrap` et du cluster. L'exercice 4 les détruit : ne le sautez pas.

</div>

---

## Contexte Métier

À l'Atelier 04, Jenkins a pris en charge la construction et la publication des images à chaque push. Mais les machines de l'environnement de recette, elles, sont toujours montées à la main dans la console AWS. Personne ne savait plus quelle machine servait à quoi, deux serveurs « identiques » n'avaient pas les mêmes paquets, et la facture AWS ne disait pas quel projet coûtait quoi.

L'équipe plateforme a décidé :

1. **OpenTofu crée l'infrastructure** : réseau, pare-feu, machines. Le code est versionné, relu en Merge Request, et chaque ressource porte les étiquettes de coûts du projet (`projet`, `environnement`, `centre_cout`…).
2. **Ansible configure les machines** : paquets, comptes administrateurs, durcissement SSH, Docker. Relancer la configuration ne change rien si tout est déjà conforme.

Votre mission : créer l'environnement `dev` (2 machines), le configurer, puis le détruire.

```text
AWS CloudShell -> ssh bootstrap -> tofu apply          -> VPC + 2 instances padel365-dev-1 / padel365-dev-2
                                -> ansible-playbook    -> paquets, comptes, SSH durci, Docker sur les 2 instances
```

<div class="admonition tip" markdown>
<p class="admonition-title"><strong>Mode d'emploi</strong></p>

* Les encadrés rouges **« À vous de répondre »** contiennent les questions : notez vos réponses, elles sont reprises en fin d'atelier.
* **C'est vous qui écrivez le code.** Un tableau vous dit ce qu'il faut obtenir ; les encadrés **« Indice »** vous aident par paliers. Cherchez d'abord, ouvrez le premier indice seulement ensuite.
* Quand une commande a déjà été vue, elle n'est plus donnée : retrouvez-la dans le cours, ou avec `tofu --help` et `ansible-doc <module>`.
* Remplacez partout `<prenom>` par votre prénom en minuscules, sans accent (exemple : `lea`).
* Pour modifier un fichier sur `bootstrap` : `micro fichier`, puis `Ctrl+S` pour enregistrer et `Ctrl+Q` pour quitter (`Ctrl+C` / `Ctrl+V` pour copier-coller, la souris pour sélectionner). Dans CloudShell, collez avec `Ctrl+Maj+V`.

</div>

---

## Avant de commencer : ce qui est déjà en place

Vous allez écrire du code qui crée de vraies machines dans AWS. Avant, voyez ce qui existe déjà et ce qui vous est fourni.

### 1. L'accès à AWS : sans mot de passe

Sur `bootstrap`, les commandes `tofu` et `aws` parlent à AWS **sans que vous tapiez d'identifiant**. La machine `bootstrap` porte un **rôle** AWS (`LabRole`, fourni par le Learner Lab) : AWS reconnaît les appels qui viennent d'elle. C'est la bonne pratique : aucune clé d'accès AWS n'est écrite dans un fichier ni dans le code.

### 2. Les machines qui existent déjà

Votre compte AWS contient déjà `bootstrap` et les trois nœuds du cluster (Atelier 00), et, chez le formateur, les machines de l'usine. OpenTofu **ne les touchera jamais** : il ne gère que les ressources inscrites dans son **état**, c'est-à-dire celles qu'il a créées lui-même.

Vous pouvez les lister à tout moment depuis `bootstrap`, par leur étiquette `Name` :

**Terminal `bootstrap`**

```bash
# Liste les machines du compte, par leur nom
aws ec2 describe-tags --region us-east-1 --filters Name=key,Values=Name Name=resource-type,Values=instance --output table
```

![Terminal bootstrap : les machines du compte avant l'atelier, bootstrap, les trois nœuds k8s et les machines de l'usine](img/atelier05-aws-avant.png)

### 3. Le code fourni dans `infra/`

| Fichier | Ce qu'il contient | Vous le modifiez ? |
| :--- | :--- | :--- |
| `versions.tf` | la version d'OpenTofu, le **provider** AWS (le module qui sait parler à AWS), l'endroit où ranger l'état (le **backend** GitLab de l'équipe) et le **chiffrement** de l'état | non |
| `variables.tf` | les entrées du projet : environnement, région, clé SSH, adresse autorisée, passphrase | oui : vous y ajoutez deux variables |
| `modules/vpc/` | un **module** complet, écrit par l'équipe plateforme : le réseau, le sous-réseau, l'accès Internet et le pare-feu (6 ressources) | non : vous l'**utilisez** |
| `main.tf`, `outputs.tf` | presque vides | oui : c'est l'essentiel de votre travail |

**Pourquoi plusieurs fichiers ?** OpenTofu lit **tous** les fichiers `.tf` du dossier comme s'il n'y en avait qu'un. Le découpage est une simple **convention**, la même dans toutes les équipes : `versions.tf` règle l'**outil** (le mot « versions » désigne la version d'OpenTofu et celle du provider AWS exigées, pas des versions de variables) ; `variables.tf` liste les **entrées** du projet ; `main.tf` contient les ressources ; `outputs.tf` les sorties. Tout écrire dans un seul fichier donnerait exactement le même résultat.

En équipe, l'état est rangé dans GitLab, partagé et verrouillé (`backend "http"` de `versions.tf`). Pour l'atelier, vous le garderez sur `bootstrap` (exercice 2, étape 1) : chacun a son propre état, sans risque de gêner les autres.

### 4. Le code fourni dans `ansible/`

| Fichier | Ce qu'il contient |
| :--- | :--- |
| `ansible.cfg` | les réglages d'Ansible : le fichier d'inventaire s'appelle `inventaire`, la connexion se fait avec le compte `ubuntu` des machines |
| `cles/` | le dossier où déposer votre clé publique SSH |
| `inventaire.example` | un exemple d'inventaire |
| `socle.yml` | le playbook, que vous écrirez |

---

## Étape 0 : Préparer le terminal `bootstrap`

### 0.1 Ouvrir le terminal

**À faire :** ouvrez un terminal sur `bootstrap` depuis CloudShell.

**AWS CloudShell**

```bash
# Ouvre une session SSH sur bootstrap (raccourci créé à l'Atelier 00)
ssh bootstrap
```

Le prompt devient `ubuntu@bootstrap`.

### 0.2 Récupérer Padel365

**À faire :** clonez Padel365 depuis le GitLab de l'usine, placez-vous sur la branche de départ et repérez les deux dossiers de l'atelier.

**Terminal `bootstrap`**

```bash
# Clone Padel365 (si Git répond « already exists », il est déjà cloné : passez à la ligne suivante)
git clone "$GITLAB_URL/padel365/padel365.git" ~/padel365
# Entre dans le dépôt
cd ~/padel365
# Récupère les branches à jour
git fetch origin
# Se place sur la branche de départ de l'atelier
git switch pratique-6.1-depart
# Liste le code OpenTofu (infra) et le code Ansible (ansible)
ls infra ansible
```

Git ne demande plus rien si vous avez enregistré vos identifiants (Atelier 01, étape 1) ; sinon, saisissez votre identifiant GitLab, puis votre **jeton d'accès** comme mot de passe. Si `git switch` refuse de changer de branche à cause de fichiers modifiés, suivez « Repartez de zéro » ci-dessous.

<details class="warning" markdown>
<summary><strong>🔄 Repartez de zéro (atelier déjà commencé)</strong></summary>

Si des instances `padel365-dev-*` existent encore d'une tentative précédente, détruisez-les d'abord (exercice 4), puis :

**À faire :** supprimez votre ancienne copie du dépôt.

**Terminal `bootstrap`**

```bash
# Supprime le dépôt local et tous vos fichiers d'atelier
rm -rf ~/padel365
```

et reprenez l'étape 0.2.

</details>

---

## Exercice 1 : Écrire l'infrastructure avec OpenTofu

<div class="admonition abstract" markdown>
<p class="admonition-title"><strong>Ce que vous allez comprendre</strong></p>

* Un module se **réutilise** en lui fournissant des entrées et en lisant ses sorties.
* Les blocs se **référencent** ; OpenTofu en déduit l'ordre de création.

</div>

### Étape 1 : Comprendre ce qui est fourni

**À faire :** lisez ce qui existe déjà. Le module `vpc` est complet ; `main.tf` et `outputs.tf` sont presque vides.

**Terminal `bootstrap`**

```bash
# Se place dans le dossier OpenTofu
cd ~/padel365/infra
# Les fichiers fournis
cat versions.tf variables.tf main.tf outputs.tf
# Les entrées et les sorties du module réseau
cat modules/vpc/variables.tf modules/vpc/outputs.tf
```

<div class="admonition question" markdown>
<p class="admonition-title"><strong>À vous de répondre</strong></p>

1. Quelles **entrées** le module `vpc` attend-il ? Quelles **sorties** rend-il ?
2. Dans l'affichage de `variables.tf` (la première commande `cat`), quels blocs `variable` n'ont **pas** de ligne `default = …` ? Que faudra-t-il faire pour ces variables ?
3. Que fait le bloc `encryption` de `versions.tf` ? (Lisez le commentaire placé juste au-dessus.)

</div>

<details class="tip" markdown>
<summary><strong>Indice : où lire les entrées et les sorties d'un module ?</strong></summary>

Un module est un **dossier** de code. Ses **entrées** sont les blocs `variable "…"` de son fichier `variables.tf` : ce qu'il faut lui donner quand on l'appelle. Ses **sorties** sont les blocs `output "…"` de son fichier `outputs.tf` : ce qu'il rend, que l'on lit ensuite avec `module.<nom>.<sortie>`. Ici : `modules/vpc/variables.tf` et `modules/vpc/outputs.tf`, affichés par la deuxième commande `cat`.

</details>

<details class="tip" markdown>
<summary><strong>Indice : une variable sans valeur par défaut</strong></summary>

Dans `variables.tf`, c'est un bloc `variable "…" { … }` **sans** ligne `default = …`. Sa valeur doit alors être fournie à l'exécution : sinon, OpenTofu la demande, ou s'arrête.

</details>

### Étape 2 : Étiqueter toutes les ressources

**Pourquoi ?** Dans AWS, une **étiquette** (*tag*) est une paire `nom = valeur` collée sur une ressource : une machine, un disque, un réseau. La facture AWS peut ensuite être triée par étiquette : on saura combien coûte le projet Padel365, et quel centre de coût paie. Il faut donc que **chaque** ressource porte les mêmes étiquettes.

Plutôt que de les répéter dans chaque bloc, on les écrit **une seule fois**, dans le **provider** : le bloc `default_tags` les pose automatiquement sur toutes les ressources que ce provider crée.

**À faire :** ouvrez `main.tf` (`micro main.tf`). Il contient déjà le provider :

```hcl
provider "aws" {
  region = var.region
}
```

Remplacez-le par ce bloc, en complétant les deux `???` avec les valeurs du tableau :

```hcl
provider "aws" {
  region = var.region

  default_tags {                       # étiquettes posées sur TOUTES les ressources
    tags = {
      projet        = "???"            # le nom du projet
      environnement = var.env          # la variable env : dev, recette ou prod
      centre_cout   = "???"            # le centre de coût qui paie
      gere_par      = "opentofu"       # qui a créé la ressource
    }
  }
}
```

| Étiquette | Valeur |
| :--- | :--- |
| `projet` | `padel365` |
| `environnement` | la variable `env` (déjà écrite : `var.env`, sans guillemets, car c'est une variable) |
| `centre_cout` | `CC-1042` |
| `gere_par` | `opentofu` |

Vous verrez le résultat à l'exercice 2 : vos machines, leurs disques et leur réseau porteront ces quatre étiquettes, sans que vous les ayez écrites ailleurs.

### Étape 3 : Appeler le module réseau

**À faire :** ajoutez un module nommé `reseau`, qui utilise le dossier `./modules/vpc` :

| Entrée | Valeur |
| :--- | :--- |
| `nom` | `padel365-` suivi de l'environnement |
| `cidr` | `10.20.0.0/16` |
| `cidr_admin` | la variable du même nom |

<details class="tip" markdown>
<summary><strong>Indice : insérer une variable dans un texte</strong></summary>

Entre guillemets : `"texte-${var.nom}"`. Seule, sans guillemets : `var.nom`.

</details>

<details class="tip" markdown>
<summary><strong>Indice : la forme d'un module</strong></summary>

```hcl
module "???" {
  source = "???"
  nom    = ???
  ...
}
```

</details>

### Étape 4 : Lire l'image et déclarer la clé (blocs fournis)

**À faire :** recopiez ces deux blocs dans `main.tf`, après le module `reseau`, puis lisez l'explication de chaque ligne.

```hcl
# L'image Ubuntu existe déjà chez AWS : on la LIT (data), on ne la crée pas
data "aws_ami" "ubuntu" {
  most_recent = true                     # s'il y en a plusieurs : la plus récente
  owners      = ["099720109477"]         # publiée par ce compte AWS : Canonical, l'éditeur d'Ubuntu

  filter {                               # ne garder que les images…
    name   = "name"                      # … dont le nom…
    values = ["ubuntu/images/hvm-ssd-gp3/ubuntu-noble-24.04-amd64-server-*"]   # … correspond à ce motif
  }
}

# La paire de clés SSH n'existe pas encore : on la CRÉE (resource)
resource "aws_key_pair" "formation" {
  key_name   = "padel365-${var.env}"     # son nom dans AWS : padel365-dev
  public_key = var.cle_ssh_publique      # la clé publique, fournie à l'exercice 2
}
```

| Ligne | Ce qu'elle dit |
| :--- | :--- |
| `data "aws_ami" "ubuntu"` | lire une **image** de machine (`aws_ami`) déjà publiée, et l'appeler `ubuntu` dans notre code |
| `owners` | ne faire confiance qu'aux images publiées par Canonical : une image d'un inconnu pourrait contenir n'importe quoi |
| `filter` et `values` | le motif du nom : Ubuntu 24.04 (« noble »), 64 bits (`amd64`), version serveur. L'étoile `*` remplace la date de publication, qui change à chaque mise à jour |
| `most_recent = true` | plusieurs images correspondent (une par mise à jour) : on prend la plus récente |
| `resource "aws_key_pair" "formation"` | **créer** une paire de clés dans AWS, appelée `formation` dans notre code |
| `public_key` | la clé publique que vous déposerez sur les machines : la clé privée reste sur `bootstrap` |

Pourquoi lire l'image au lieu d'écrire son identifiant (`ami-0abc…`) ? Cet identifiant change à chaque mise à jour d'Ubuntu et d'une région à l'autre : le bloc `data` retrouve toujours la bonne image. À l'étape suivante, la machine s'en servira par une **référence** : `data.aws_ami.ubuntu.id`.

### Étape 5 : Déclarer les variables et les machines

**À faire :** dans `variables.tf`, ajoutez ces deux variables à la fin du fichier, en complétant les trois `???` (le type et la valeur par défaut).

```hcl
variable "nb_nodes" {
  description = "Nombre de machines (1 à 3)"
  type        = ???              # un nombre
  default     = 1
  validation {                   # contrainte fournie : refuser moins de 1 ou plus de 3
    condition     = var.nb_nodes >= 1 && var.nb_nodes <= 3
    error_message = "nb_nodes doit être compris entre 1 et 3."
  }
}

variable "instance_type" {
  description = "Type des machines"
  type        = ???              # un texte
  default     = "???"            # la taille t3.small
}
```

<details class="tip" markdown>
<summary><strong>Indice : les types</strong></summary>

Regardez la variable `env`, déjà dans le fichier : `type = string` pour un texte. Pour un nombre : `number`.

</details>

**À faire :** dans `main.tf`, après les blocs de l'étape 4, ajoutez la ressource des machines. Les lignes difficiles sont écrites ; complétez les quatre `???`, qui lisent une variable ou un bloc déjà écrit.

```hcl
resource "aws_instance" "node" {
  count                  = ???                                  # le nombre de machines : la variable nb_nodes
  ami                    = ???                                  # l'image de l'étape 4
  instance_type          = ???                                  # la variable instance_type
  subnet_id              = module.reseau.subnet_id              # le sous-réseau, sortie du module
  vpc_security_group_ids = [module.reseau.security_group_id]    # le pare-feu du module (une liste : crochets)
  key_name               = ???                                  # le nom de la paire de clés de l'étape 4

  root_block_device {                                           # le disque de la machine
    volume_size = 20                                            # 20 Go
    encrypted   = true                                          # chiffré
  }

  tags = {
    Name = "padel365-${var.env}-${count.index + 1}"             # padel365-dev-1, padel365-dev-2
  }
}
```

<details class="tip" markdown>
<summary><strong>Indice : écrire une référence</strong></summary>

| Pour lire… | On écrit | Exemple |
| :--- | :--- | :--- |
| une variable | `var.nom` | `var.env` |
| une source de données | `data.type.nom.attribut` | `data.aws_ami.ubuntu.id` |
| une ressource | `type.nom.attribut` | `aws_key_pair.formation.key_name` |
| une sortie de module | `module.nom.sortie` | `module.reseau.subnet_id` |

</details>

<details class="tip" markdown>
<summary><strong>Pourquoi <code>count.index + 1</code> ?</strong></summary>

`count = 2` crée deux exemplaires, numérotés à partir de **0** : `node[0]` et `node[1]`. On ajoute 1 pour que les noms commencent à 1 : `padel365-dev-1`, `padel365-dev-2`.

</details>

### Étape 6 : Écrire la sortie et les valeurs

**À faire :** écrivez la sortie `ips` (la liste des IP publiques) dans `outputs.tf`, et créez `formation.tfvars` : environnement `dev`, 2 machines.

<details class="tip" markdown>
<summary><strong>Indice : toutes les machines à la fois</strong></summary>

L'attribut est `public_ip`. `[*]` désigne tous les exemplaires d'une ressource à `count`.

</details>

<div class="admonition question" markdown>
<p class="admonition-title"><strong>À vous de répondre</strong></p>

1. Pourquoi `cidr_admin` et `passphrase_etat` ne vont-elles pas dans `formation.tfvars` ?
2. Dans quel ordre OpenTofu créera-t-il le VPC, la clé et les machines ? Où l'avez-vous écrit ?

</div>

---

## Exercice 2 : Planifier et appliquer

<div class="admonition abstract" markdown>
<p class="admonition-title"><strong>Ce que vous allez comprendre</strong></p>

* `plan` montre ; `apply` agit ; l'**état** permet de ne changer que l'écart.

</div>

### Étape 1 : Fournir les valeurs personnelles

**À faire :** créez la clé SSH des machines et affichez les deux informations à recopier.

**Terminal `bootstrap`**

```bash
# Crée une paire de clés dédiée aux machines
ssh-keygen -t ed25519 -f ~/.ssh/padel365 -N "" -C "padel365-<prenom>"
# Affiche la clé publique (une ligne qui commence par ssh-ed25519)
cat ~/.ssh/padel365.pub
# Affiche l'adresse publique de bootstrap
curl https://checkip.amazonaws.com
```

**À faire :** fournissez à OpenTofu les trois valeurs qui ne vont pas dans Git, sous forme de variables `TF_VAR_…`. Notez votre passphrase.

**Terminal `bootstrap`**

```bash
# Clé publique à déposer : collez la ligne ssh-ed25519 entre les guillemets
export TF_VAR_cle_ssh_publique="ssh-ed25519 AAAA… padel365-<prenom>"
# Seule adresse autorisée en SSH : l'adresse de bootstrap suivie de /32
export TF_VAR_cidr_admin="<adresse affichée>/32"
# Passphrase de l'état, 16 caractères au moins : tapez-la puis Entrée (rien ne s'affiche, c'est voulu)
read -s TF_VAR_passphrase_etat
# Rend la passphrase visible pour OpenTofu
export TF_VAR_passphrase_etat
```

**À faire :** pour l'atelier, gardez l'état sur `bootstrap` au lieu du GitLab partagé : créez `backend_override.tf` (`micro backend_override.tf`) avec ce contenu.

```hcl
terraform {
  backend "local" {}
}
```

*Nouveau terminal : refaites `cd ~/padel365/infra` et les trois variables `TF_VAR_…`.*

### Étape 2 : De l'initialisation à l'application

**À faire :** trouvez et lancez, dans l'ordre, les commandes qui :

1. mettent le code en forme ;
2. initialisent le dossier ;
3. vérifient la configuration sans contacter AWS ;
4. calculent le plan avec `formation.tfvars` et l'enregistrent dans `plan.tfplan` ;
5. appliquent **ce** plan ;
6. affichent la sortie.

<details class="tip" markdown>
<summary><strong>Indice : la liste des commandes</strong></summary>

`tofu --help` : `fmt`, `init`, `validate`, `plan`, `apply`, `output`. Le plan prend `-var-file=` et `-out=`.

</details>

<details class="tip" markdown>
<summary><strong>Indice : lire une erreur de validate</strong></summary>

* `Reference to undeclared resource` : nom mal écrit, ou `data.` oublié.
* `Unsupported attribute` : cette sortie n'existe pas dans le module.
* `Inappropriate value … list of string required` : crochets `[ ]` oubliés.
* `No value for required variable` : un `export` ou `-var-file` manque.

</details>

<div class="admonition question" markdown>
<p class="admonition-title"><strong>À vous de répondre</strong></p>

1. Combien de ressources le plan crée-t-il (dernière ligne, `Plan: … to add`) ? Combien viennent du module (les lignes qui commencent par `# module.reseau`) ?
2. Dans le plan, pourquoi `public_ip` affiche-t-elle `(known after apply)` ? Qui choisit cette adresse, et quand ?
3. Relancez le plan en ajoutant `-var nb_nodes=5`. Lisez la fin : quel message apparaît ? Une machine a-t-elle été créée ?

</div>

<details class="example" markdown>
<summary><strong>Résultat attendu</strong></summary>

`fmt` n'affiche rien quand le code est déjà bien mis en forme. Vos IP et identifiants sont différents.

![Terminal bootstrap : fmt, init, validate, puis le plan : 9 ressources à créer, IP connues après l'application](img/atelier05-init-plan.png)

![Terminal bootstrap : apply du plan enregistré, 9 ressources créées, puis la sortie ips](img/atelier05-apply.png)

</details>

### Étape 3 : Prouver l'idempotence

**À faire :** montrez, par deux plans **sans rien appliquer**, que relancer ne change rien, et que passer à 3 machines ne touche pas aux deux existantes. Affichez ensuite la liste des ressources connues de l'état.

<details class="tip" markdown>
<summary><strong>Indice : que regarder ?</strong></summary>

La dernière ligne du plan : `No changes` ou `Plan: … to add`. Pour l'état : `tofu state --help`.

Le plan affiche `Changes to Outputs` sans aucune ressource à changer ? Vos machines ont été arrêtées puis redémarrées (fin de session du Learner Lab) : AWS leur a donné de **nouvelles IP publiques**, que l'état ne connaît pas encore. `tofu apply -refresh-only -var-file=formation.tfvars` met l'état et la sortie `ips` à jour sans rien modifier dans AWS.

</details>

<details class="example" markdown>
<summary><strong>Résultat attendu</strong></summary>

Le premier plan ne change rien ; le second n'**ajoute** que `aws_instance.node[2]` et ne touche pas aux deux machines existantes.

![Terminal bootstrap : plan sans changement, plan à 3 machines qui n'ajoute que node[2], puis la liste des ressources de l'état](img/atelier05-idempotence.png)

</details>

**À faire :** listez les machines du compte avec la commande vue dans « Avant de commencer » : vos deux machines `padel365-dev-1` et `padel365-dev-2` sont apparues, à côté de celles qui existaient déjà.

![Terminal bootstrap : la liste des machines du compte après apply, avec padel365-dev-1 et padel365-dev-2 en plus de bootstrap, du cluster et de l'usine](img/atelier05-aws-apres.png)

Les mêmes machines sont visibles dans la **console web AWS** (bouton **AWS** du Learner Lab, puis service **EC2** → **Instances**, région `us-east-1`). Tapez `padel365` dans la zone de filtre :

![Console AWS, EC2 > Instances, filtre padel365 : padel365-dev-1 et padel365-dev-2, en cours d'exécution, 3/3 vérifications réussies, encadrées en rouge](img/atelier05-console-apres.png)

Cochez une machine, puis ouvrez l'onglet **Balises** : on y retrouve les étiquettes posées par `default_tags`, et le `Name` posé par votre bloc `aws_instance`.

![Console AWS, onglet Balises de padel365-dev-2 : environnement dev, Name padel365-dev-2, projet padel365, centre_cout CC-1042, gere_par opentofu, encadrés en rouge](img/atelier05-console-etiquettes.png)

**À faire :** vérifiez vos étiquettes dans AWS.

**Terminal `bootstrap`**

```bash
# Affiche, sous forme de tableau, l'étiquette centre_cout de vos machines
aws ec2 describe-tags --region us-east-1 --filters Name=key,Values=centre_cout --output table
```

<div class="admonition question" markdown>
<p class="admonition-title"><strong>À vous de répondre</strong></p>

1. Vous n'avez pas écrit `centre_cout` dans `aws_instance`. D'où vient-elle ?
2. Que contient `terraform.tfstate` (`cat terraform.tfstate`) ? Pourquoi est-il chiffré ?

</div>

<details class="example" markdown>
<summary><strong>Résultat attendu</strong></summary>

![Terminal bootstrap : tableau AWS des deux machines avec le centre de coût CC-1042, puis les clés du fichier d'état chiffré](img/atelier05-etiquettes-etat.png)

</details>

---

## Exercice 3 : Écrire le playbook Ansible

<div class="admonition abstract" markdown>
<p class="admonition-title"><strong>Ce que vous allez comprendre</strong></p>

* Un playbook décrit un **état voulu** ; le relancer ne change rien.
* Un **handler** n'agit que si une tâche a réellement changé quelque chose.

</div>

<div class="admonition info" markdown>
<p class="admonition-title"><strong>Un playbook Ansible en deux minutes</strong></p>

Un playbook est un fichier YAML (l'indentation compte : deux espaces par niveau). Il dit **sur quelles machines** agir et **quel état obtenir**, tâche par tâche :

```yaml
- name: Socle des machines         # un « play »
  hosts: nodes                     # sur quelles machines : un groupe de l'inventaire
  become: true                     # avec les droits administrateur (sudo)
  vars:
    admin: lea                     # une variable, réutilisée plus bas par {{ admin }}
  tasks:
    - name: Paquets de base        # une tâche = un module + l'état voulu
      ansible.builtin.apt:         # le module : gérer des paquets
        name: [curl, chrony]
        state: present             # « présents », pas « installe-les »
```

À chaque tâche, Ansible compare l'état voulu à la machine : `ok` (déjà conforme, rien à faire) ou `changed` (il a corrigé). C'est pourquoi relancer un playbook ne change rien.

</div>

### Étape 1 : L'inventaire

**À faire :** dans `~/padel365/ansible`, écrivez avec `micro` un fichier `inventaire` contenant un groupe `nodes` et vos deux IP. Puis testez la connexion à toutes les machines.

<details class="tip" markdown>
<summary><strong>Indice : les IP et le format</strong></summary>

`tofu -chdir=../infra output ips` affiche vos IP. Un inventaire, c'est le nom du groupe entre crochets (`[nodes]`), puis une IP par ligne.

</details>

<details class="tip" markdown>
<summary><strong>Indice : le module de test</strong></summary>

Le module s'appelle `ping` : `ansible <groupe> -m <module>`. Avant, indiquez votre clé : `export ANSIBLE_PRIVATE_KEY_FILE=~/.ssh/padel365`.

</details>

<details class="tip" markdown>
<summary><strong>Indice : UNREACHABLE</strong></summary>

Machine qui démarre (attendez une minute), clé non exportée, `cidr_admin` faux au moment de l'`apply`, ou IP périmées après un redémarrage du Learner Lab (voir l'indice « que regarder ? » de l'exercice 2, puis régénérez l'inventaire).

</details>

<details class="example" markdown>
<summary><strong>Résultat attendu</strong></summary>

![Terminal bootstrap : inventaire généré depuis la sortie OpenTofu, puis ping des deux machines : SUCCESS et pong](img/atelier05-inventaire-ping.png)

</details>

### Étape 2 : Les paquets et le compte

**À faire :** écrivez `socle.yml` : un *play* sur le groupe `nodes`, avec les droits administrateur et une variable `admin` valant `<prenom>`, puis trois tâches.

| Tâche | Module | Ce qu'il faut obtenir |
| :--- | :--- | :--- |
| Paquets de base | `ansible.builtin.apt` | `curl`, `chrony`, `fail2ban` présents ; cache apt à jour ; patienter 300 s si apt est occupé (`lock_timeout`) |
| Compte administrateur | `ansible.builtin.user` | le compte `admin`, dans le groupe `sudo` **sans perdre ses autres groupes**, shell `/bin/bash` |
| Clé SSH | `ansible.posix.authorized_key` | la clé du fichier `cles/<prenom>.pub` autorisée pour ce compte |

**À faire :** déposez d'abord votre clé publique là où le playbook la cherchera.

**Terminal `bootstrap`**

```bash
# Dossier du playbook
cd ~/padel365/ansible
# Votre clé publique, à votre prénom
cp ~/.ssh/padel365.pub cles/<prenom>.pub
# Documentation d'un module (q pour quitter)
ansible-doc ansible.builtin.user
```

<details class="tip" markdown>
<summary><strong>Indice : la structure d'un play</strong></summary>

```yaml
- name: ???
  hosts: ???
  become: ???
  vars:
    admin: ???

  tasks:
    - name: ???
      ansible.builtin.apt:
        name: [???, ???]
        state: ???
```

</details>

<details class="tip" markdown>
<summary><strong>Indice : ne pas perdre les autres groupes</strong></summary>

Cherchez l'option `append` dans `ansible-doc ansible.builtin.user`.

</details>

<details class="tip" markdown>
<summary><strong>Indice : utiliser une variable, lire un fichier</strong></summary>

`"{{ admin }}"`, toujours entre guillemets. Pour un fichier : `"{{ lookup('file', 'cles/' + admin + '.pub') }}"`.

</details>

**À faire :** vérifiez la syntaxe, puis appliquez.

<details class="tip" markdown>
<summary><strong>Indice : les commandes</strong></summary>

`ansible-playbook` avec `--syntax-check`, puis sans.

</details>

### Étape 3 : Durcir SSH, avec une boucle et un handler

**À faire :** ajoutez **une seule** tâche qui garantit ces deux lignes dans `/etc/ssh/sshd_config`, et un handler « Redémarrer SSH » (service `ssh`) appelé seulement en cas de changement.

| Ligne voulue | Remplace la ligne qui correspond à |
| :--- | :--- |
| `PasswordAuthentication no` | `^#?PasswordAuthentication` |
| `PermitRootLogin no` | `^#?PermitRootLogin` |

La tâche doit **refuser** d'écrire un fichier invalide : la commande `sshd -t -f <fichier>` le contrôle.

<details class="tip" markdown>
<summary><strong>Indice : le module</strong></summary>

`ansible.builtin.lineinfile` : options `path`, `regexp`, `line` et `validate`. Dans `validate`, `%s` désigne le fichier à contrôler.

</details>

<details class="tip" markdown>
<summary><strong>Indice : une tâche, deux lignes</strong></summary>

```yaml
      loop:
        - { regexp: '???', line: '???' }
        - { regexp: '???', line: '???' }
```

Dans le module : `"{{ item.regexp }}"` et `"{{ item.line }}"`.

</details>

<details class="tip" markdown>
<summary><strong>Indice : le handler</strong></summary>

```yaml
      notify: Redémarrer SSH

  handlers:
    - name: ???
      ansible.builtin.service:
        name: ???
        state: ???
```

`handlers` est au même niveau que `tasks`, et le nom doit être identique à celui de `notify`.

</details>

**À faire :** appliquez, puis relancez la même commande.

<div class="admonition question" markdown>
<p class="admonition-title"><strong>À vous de répondre</strong></p>

1. Combien de tâches `changed` à la première application ? À la seconde ?
2. Le handler s'est-il exécuté la seconde fois ? Pourquoi ?
3. Modifiez une machine à la main (supprimez `fail2ban`), relancez. Que fait Ansible ?

</div>

<details class="example" markdown>
<summary><strong>Résultat attendu</strong></summary>

Capture du playbook complet (étapes 2 et 3). Première passe : tout est `changed` (en jaune) et le handler redémarre SSH. Seconde passe : tout est `ok` (en vert), `changed=0`, et le handler ne s'exécute pas.

![Terminal bootstrap : première application, changed=5 et handler exécuté ; seconde application, changed=0](img/atelier05-playbook-deux-passes.png)

</details>

### Étape 4 : Prévoir avant d'agir

**À faire :** ajoutez le paquet `tree` au playbook et montrez ce qui **changerait**, sans l'installer. Puis connectez-vous à une machine avec **votre** compte.

<details class="tip" markdown>
<summary><strong>Indice : simuler</strong></summary>

Deux options d'`ansible-playbook`, vues en cours : simuler, et montrer les différences.

</details>

<details class="tip" markdown>
<summary><strong>Indice : se connecter</strong></summary>

`ssh -i <clé privée> <prenom>@<IP>`. L'IP est dans votre inventaire.

</details>

<details class="example" markdown>
<summary><strong>Résultat attendu</strong></summary>

Rien n'est installé : `--check` simule, `--diff` montre l'écart. Votre compte appartient au groupe `sudo`.

![Terminal bootstrap : simulation avec --check --diff, tree serait installé (changed=1), puis connexion avec le compte lea, membre du groupe sudo](img/atelier05-check-diff-ssh.png)

</details>

---

## Exercice 4 : Détruire

**À faire :** supprimez tout ce que vous avez créé, puis prouvez que l'état est vide.

<details class="tip" markdown>
<summary><strong>Indice : la commande</strong></summary>

Elle prend le même `-var-file` que le plan, et demande `yes`.

</details>

<div class="admonition question" markdown>
<p class="admonition-title"><strong>À vous de répondre</strong></p>

1. Comment OpenTofu sait-il quoi détruire, sans toucher à `bootstrap` ni au cluster ?

</div>

<details class="example" markdown>
<summary><strong>Résultat attendu</strong></summary>

`tofu state list` n'affiche plus rien : l'état est vide.

![Terminal bootstrap : destroy, 9 ressources détruites, puis tofu state list qui n'affiche plus rien](img/atelier05-destroy.png)

Dans la console AWS, vos machines passent à l'état **Résilié(e)** (actualisez la liste). Elles restent affichées environ une heure, puis disparaissent. Si vous avez fait plusieurs essais, les machines des essais précédents apparaissent aussi.

![Console AWS, EC2 > Instances, filtre padel365 : les machines padel365-dev à l'état Résilié(e), encadrées en rouge](img/atelier05-console-detruit.png)

</details>

---

## À retenir

* OpenTofu **crée** l'infrastructure (`resource`), **lit** ce qui existe déjà (`data`), et **réutilise** modules et variables par simple référence.
* `plan` montre l'écart entre le code, l'**état** et la réalité ; `apply` ne change que cet écart : c'est l'**idempotence**.
* L'état est précieux et sensible : partagé et verrouillé en équipe (backend GitLab), **chiffré**, jamais versionné.
* Les **étiquettes** posées une fois dans le provider (`default_tags`) attribuent chaque coût à un projet et un centre de coût.
* Ansible **configure** ce qu'OpenTofu a créé : un playbook décrit un état voulu, relançable sans effet (`changed=0`), prévisualisable avec `--check --diff`.

L'infrastructure se crée et se configure désormais en quelques commandes rejouables. Reste un geste manuel : déployer chaque nouvelle version de l'application (`helm upgrade`), sans trace de qui a déployé quoi. L'Atelier 06 le confie à **Argo CD**.

---

## Critères de Validation (Checklist)

- [ ] Votre `main.tf` contient un provider étiqueté, un module, une source de données et deux ressources, **écrits par vous**.
- [ ] `tofu plan` après l'`apply` affiche `No changes`.
- [ ] `tofu plan -var nb_nodes=5` est refusé avec **votre** message.
- [ ] Vos machines portent `centre_cout` = `CC-1042`.
- [ ] La seconde exécution de `socle.yml` affiche `changed=0`.
- [ ] Vous vous connectez en SSH avec votre compte, créé par Ansible.
- [ ] `tofu state list` n'affiche plus rien à la fin.

---

## Annexe : fichiers complets, en cas de blocage

À n'utiliser que si vous restez bloqué après les indices. Remplacez `<prenom>` par votre prénom.

Ces fichiers s'ajoutent à ceux **fournis** par la branche de départ, que vous n'avez pas modifiés : `versions.tf`, le début de `variables.tf` et le module `modules/vpc/`. C'est là qu'est déclarée la région : la variable `region`, avec la valeur par défaut `us-east-1`. C'est pourquoi `formation.tfvars` ne la répète pas.

**`infra/main.tf`**

```hcl
provider "aws" {
  region = var.region

  default_tags {
    tags = {
      projet        = "padel365"
      environnement = var.env
      centre_cout   = "CC-1042"
      gere_par      = "opentofu"
    }
  }
}

module "reseau" {
  source     = "./modules/vpc"
  nom        = "padel365-${var.env}"
  cidr       = "10.20.0.0/16"
  cidr_admin = var.cidr_admin
}

data "aws_ami" "ubuntu" {
  most_recent = true
  owners      = ["099720109477"] # Canonical

  filter {
    name   = "name"
    values = ["ubuntu/images/hvm-ssd-gp3/ubuntu-noble-24.04-amd64-server-*"]
  }
}

resource "aws_key_pair" "formation" {
  key_name   = "padel365-${var.env}"
  public_key = var.cle_ssh_publique
}

resource "aws_instance" "node" {
  count                  = var.nb_nodes
  ami                    = data.aws_ami.ubuntu.id
  instance_type          = var.instance_type
  subnet_id              = module.reseau.subnet_id
  vpc_security_group_ids = [module.reseau.security_group_id]
  key_name               = aws_key_pair.formation.key_name

  root_block_device {
    volume_size = 20
    encrypted   = true
  }

  tags = {
    Name = "padel365-${var.env}-${count.index + 1}"
  }
}
```

**À ajouter à la fin de `infra/variables.tf`**

```hcl
variable "nb_nodes" {
  description = "Nombre de machines (1 à 3)"
  type        = number
  default     = 1
  validation {
    condition     = var.nb_nodes >= 1 && var.nb_nodes <= 3
    error_message = "nb_nodes doit être compris entre 1 et 3."
  }
}

variable "instance_type" {
  description = "Type des machines"
  type        = string
  default     = "t3.small"
}
```

**`infra/outputs.tf`**

```hcl
output "ips" {
  description = "IP publiques des machines"
  value       = aws_instance.node[*].public_ip
}
```

**`infra/formation.tfvars`**

```hcl
env      = "dev"
nb_nodes = 2
```

**`ansible/socle.yml`** (sans le paquet `tree` de l'exercice 3, étape 4)

```yaml
- name: Socle des machines Padel365
  hosts: nodes
  become: true
  vars:
    admin: <prenom>

  tasks:
    - name: Paquets de base
      ansible.builtin.apt:
        name: [curl, chrony, fail2ban]
        state: present
        update_cache: true
        cache_valid_time: 3600
        lock_timeout: 300

    - name: Compte administrateur
      ansible.builtin.user:
        name: "{{ admin }}"
        groups: sudo
        append: true
        shell: /bin/bash

    - name: Clé SSH de l'administrateur
      ansible.posix.authorized_key:
        user: "{{ admin }}"
        key: "{{ lookup('file', 'cles/' + admin + '.pub') }}"

    - name: SSH durci
      ansible.builtin.lineinfile:
        path: /etc/ssh/sshd_config
        regexp: "{{ item.regexp }}"
        line: "{{ item.line }}"
        validate: sshd -t -f %s
      loop:
        - { regexp: '^#?PasswordAuthentication', line: 'PasswordAuthentication no' }
        - { regexp: '^#?PermitRootLogin', line: 'PermitRootLogin no' }
      notify: Redémarrer SSH

  handlers:
    - name: Redémarrer SSH
      ansible.builtin.service:
        name: ssh
        state: restarted
```
