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
2. Quelles variables de `variables.tf` n'ont pas de valeur par défaut ?
3. Que fait le bloc `encryption` de `versions.tf` ?

</div>

### Étape 2 : Étiqueter toutes les ressources

**À faire :** dans `main.tf`, complétez le provider pour que **toutes** les ressources portent ces étiquettes, sans les répéter :

| Étiquette | Valeur |
| :--- | :--- |
| `projet` | `padel365` |
| `environnement` | la variable `env` |
| `centre_cout` | `CC-1042` |
| `gere_par` | `opentofu` |

<details class="tip" markdown>
<summary><strong>Indice : où les écrire ?</strong></summary>

Le provider `aws` accepte un bloc d'étiquettes par défaut : `default_tags`.

</details>

<details class="tip" markdown>
<summary><strong>Indice : la forme du bloc</strong></summary>

```hcl
default_tags {
  tags = {
    ??? = "???"
  }
}
```

</details>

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

### Étape 4 : Chercher l'image et déclarer la clé

**À faire :** écrivez deux blocs.

| Bloc | Ce qu'il faut obtenir |
| :--- | :--- |
| Source de données `aws_ami`, nommée `ubuntu` | la plus récente ; propriétaire `099720109477` (Canonical) ; dont le `name` correspond à `ubuntu/images/hvm-ssd-gp3/ubuntu-noble-24.04-amd64-server-*` |
| Ressource `aws_key_pair`, nommée `formation` | nom `padel365-<env>` ; clé publique : la variable `cle_ssh_publique` |

<details class="tip" markdown>
<summary><strong>Indice : data ou resource ?</strong></summary>

L'image existe déjà : on la **lit** (`data`). La paire de clés n'existe pas : on la **crée** (`resource`).

</details>

<details class="tip" markdown>
<summary><strong>Indice : arguments à utiliser</strong></summary>

`aws_ami` : `most_recent`, `owners` (une liste) et un bloc `filter` avec `name` et `values` (une liste). `aws_key_pair` : `key_name`, `public_key`.

</details>

### Étape 5 : Déclarer les variables et les machines

**À faire :** dans `variables.tf`, déclarez deux variables.

| Variable | Type | Défaut | Contrainte |
| :--- | :--- | :--- | :--- |
| `nb_nodes` | nombre | `1` | entre 1 et 3, sinon un message d'erreur clair |
| `instance_type` | texte | `t3.small` | aucune |

<details class="tip" markdown>
<summary><strong>Indice : poser une contrainte</strong></summary>

Un exemple existe déjà dans ce fichier, sur la variable `env` : bloc `validation`. Deux conditions se combinent avec `&&`.

</details>

**À faire :** dans `main.tf`, déclarez les machines : ressource `aws_instance` nommée `node`.

| Argument | Ce qu'il faut obtenir |
| :--- | :--- |
| `count` | le nombre de machines voulu |
| `ami` | l'image trouvée à l'étape 4 |
| `instance_type` | la variable |
| `subnet_id`, `vpc_security_group_ids` | le sous-réseau et le groupe de sécurité du module (le second est une **liste**) |
| `key_name` | le nom de la paire de clés |
| `root_block_device` | 20 Gio, chiffré (`volume_size`, `encrypted`) |
| étiquette `Name` | `padel365-dev-1`, `padel365-dev-2`… |

<details class="tip" markdown>
<summary><strong>Indice : écrire une référence</strong></summary>

| Pour lire… | On écrit |
| :--- | :--- |
| une variable | `var.nom` |
| une source de données | `data.type.nom.attribut` |
| une ressource | `type.nom.attribut` |
| une sortie de module | `module.nom.sortie` |

</details>

<details class="tip" markdown>
<summary><strong>Indice : numéroter les machines</strong></summary>

`count.index` vaut 0 pour la première. Une opération s'écrit dans `${ … }`.

</details>

<details class="tip" markdown>
<summary><strong>Indice : le squelette</strong></summary>

```hcl
resource "aws_instance" "node" {
  count                  = ???
  ami                    = ???
  instance_type          = ???
  subnet_id              = ???
  vpc_security_group_ids = [???]
  key_name               = ???

  root_block_device {
    ???
  }

  tags = {
    Name = "padel365-${var.env}-${???}"
  }
}
```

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

1. Combien de ressources le plan crée-t-il ? Combien viennent du module ?
2. Pourquoi `public_ip` affiche-t-elle `(known after apply)` ?
3. Essayez `-var nb_nodes=5`. Que se passe-t-il, et **avant** quel appel à AWS ?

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
