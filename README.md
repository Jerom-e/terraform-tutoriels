# Terraform Tutorials - Proxmox Templates

Ce dépôt a pour objectif de vous faire découvrir et prendre en main **Terraform** ainsi que la notion de **template Cloud-Init** pour la gestion automatisée de machines sur Proxmox.

---

## Prérequis

Avant de commencer, assurez-vous de disposer des éléments suivants :

- **Informations Proxmox** :
  - Adresse IP de votre serveur Proxmox
  - Nom de l'API TOKEN Proxmox
  - Valeur du token
- **Outils installés** :
  - Terraform fonctionnel sur votre machine
  - Connexion SSH sécurisée par clé vers votre serveur Proxmox
- Une machine Linux ou WSL (Windows Subsystem for Linux) pour exécuter les scripts.

---

## 01 - Create Template

**Objectif :** créer des templates de VM sur Proxmox prêts à l’emploi.  

### Étapes

1. Cloner le dépôt :
```bash
git clone https://github.com/Jerom-e/terraform-tutorials.git
cd terraform-tutorials/01-Create-Template
```
2. Vérifier les scripts et les images cloud :

- Éditez 01.1_create_env_pve.sh et assurez-vous que les images cloud existent sur votre serveur Proxmox.

- Éditez terraform.tfvars et ajoutez vos informations de connexion et de configuration.

3. Initialiser Terraform :
```bash
terraform init
```
4. Visualiser le plan du déploiement :
```bash
terraform plan
```

5. Appliquer le plan :

```bash
terraform apply
```

## 02 - Templates Testing

**Objectif :**tester et valider les templates créés sur Proxmox.

### Prérequis

Avoir complété l’étape 01-Create-Template.

### Étapes

1. Cloner le dépôt (si ce n’est pas déjà fait) :
```bash
git clone https://github.com/Jerom-e/terraform-tutorials.git
cd terraform-tutorials/02-Templates-testing
```

2. Vérifier les scripts et les images cloud :

- Éditez terraform.tfvars et ajoutez vos informations de connexion et de configuration.

3. Initialiser Terraform :
```bash
terraform init
```
4. Visualiser le plan du déploiement :
```bash
terraform plan
```

5. Appliquer le plan :

```bash
terraform apply
```
### Structure du dépôt

```text
.
├── 01-Create-Template
│   ├── 00_variable.tf
│   ├── 01.1_create_env_pve.sh
│   ├── 01_create_env.tf
│   └── terraform.tfvars
├── 02-Templates-testing
│   ├── 00_provider.tf
│   ├── 00_variable.tf
│   ├── 01_create_debian.tf
│   ├── 02_create_alma.tf
│   ├── 03_create_ubulast.tf
│   ├── 04_create_ubults.tf
│   └── terraform.tfvars
└── README.md
```
### Conseils

Toujours vérifier vos variables et chemins dans terraform.tfvars avant de lancer un plan ou un apply.

Utilisez terraform plan pour visualiser les changements avant de les appliquer.

Les scripts .sh peuvent être exécutés indépendamment pour préparer l’environnement Proxmox.

**Auteur :** Jérôme Quandalle – DevOps, IaC & Cloud Security
