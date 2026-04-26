# LAB-6-Analyse-statique-d-un-APK-avec-MobSF-dans-la-VM-Mobexler
LAHNINE Malak
# Lab 6 — Analyse statique d'un APK avec MobSF dans la VM Mobexler

**Cours :** Sécurité des applications mobiles  
**Environnement :** VM Mobexler  
**Outil principal :** Mobile Security Framework (MobSF)

---

## Description

Ce lab porte sur l'analyse statique automatisée d'une application Android à l'aide de MobSF, un framework open-source 
d'analyse de sécurité mobile. L'analyse s'effectue dans un environnement isolé (VM Mobexler) et vise à identifier des 
vulnérabilités potentielles sans exécuter l'application.

Contrairement au Lab 4 où l'analyse était manuelle (JADX, dex2jar, JD-GUI), MobSF automatise un grand nombre de 
vérifications en les regroupant dans un rapport structuré. L'objectif reste le même : comprendre la surface d'attaque 
de l'application, identifier les risques et formuler des recommandations de remédiation.

---

## Objectifs pédagogiques

- Comprendre le processus d'analyse statique d'un APK via un outil automatisé
- Identifier les composants sensibles d'une application Android
- Interpréter un rapport d'analyse de sécurité mobile
- Reconnaître les vulnérabilités courantes dans les applications Android
- Associer les vulnérabilités aux standards OWASP MASVS
- Formuler des recommandations de sécurité pertinentes
- Produire un mini-rapport d'audit professionnel

---

## Regles de securite et perimetre

Ce lab s'inscrit dans un cadre strictement legal et pedagogique.

- Seuls les APK autorises sont analyses : APK pedagogique fourni par l'enseignant ou APK genere depuis un projet de cours
  en version debug
- Aucune application du Play Store, application commerciale ou application systeme n'est analysee sans autorisationexplicite
- L'objectif est exclusivement defensif : identifier les risques, recommander des remediation, comprendre les mecanismes
  de protection
- Aucune tentative d'exploitation des vulnerabilites decouvertes
- Travail realise uniquement dans l'environnement isole de la VM

---

## Outils utilises

| Outil | Usage |
|-------|-------|
| MobSF | Analyse statique automatisee de l'APK |
| VM Mobexler | Environnement d'analyse isole |
| Firefox | Acces a l'interface web MobSF |
| Terminal Linux | Preparation du workspace et traçabilite |

---

## Structure du depot

```
lab6-mobsf-analysis/
├── README.md
├── rapport/
│   └── rapport_analyse_mobsf.md
└── results/
    ├── analyse_info.txt
    ├── permissions.txt
    ├── composants_exportes.txt
    ├── endpoints.txt
    ├── correlation_masvs.txt
    └── MobSF_Report_YYYYMMDD.pdf
```

---

## Deroulement de l'analyse

### Tache 1 — Preparation de l'environnement

Avant de lancer l'analyse, j'ai cree un dossier de travail date et documente les informations de traçabilite.

```bash
mkdir -p ~/apk_analysis/$(date +%Y-%m-%d)
cd ~/apk_analysis/$(date +%Y-%m-%d)
mv ~/Downloads/app-debug.apk ./
```

J'ai ensuite calcule le hash SHA-256 de l'APK pour garantir l'integrite du fichier et la reproductibilite de l'analyse :

```bash
sha256sum app-debug.apk > apk_hash.txt
```
<img width="720" height="174" alt="Capture d&#39;écran 2026-04-26 222507" src="https://github.com/user-attachments/assets/e9ad1244-6882-4cfa-a5be-0fe4b8bf8003" />

Un fichier de traçabilite a ete cree pour consigner les informations de contexte :

```bash
echo "Date d'analyse : $(date)" > analyse_info.txt
echo "Analyste : [nom]" >> analyse_info.txt
echo "APK analyse : app-debug.apk" >> analyse_info.txt
cat apk_hash.txt >> analyse_info.txt
```
<img width="623" height="196" alt="Capture d&#39;écran 2026-04-26 222727" src="https://github.com/user-attachments/assets/243269c7-7222-40b3-9276-6043168d4d1d" />

---

### Tache 2 — Lancement de MobSF

MobSF a ete lance depuis le terminal de la VM Mobexler :

```bash
cd ~/tools/Mobile-Security-Framework-MobSF
./run.sh 127.0.0.1:8000
```
<img width="725" height="432" alt="Capture d&#39;écran 2026-04-26 223039" src="https://github.com/user-attachments/assets/5559a6a9-a0c8-4169-b0a3-83ffc9d4bfa3" />

L'interface web est ensuite accessible a l'adresse `http://127.0.0.1:8000`. J'ai note la version de MobSF affichee en bas
de page dans le fichier de traçabilite.

---

### Tache 3 — Import et analyse de l'APK

L'APK a ete soumis via le bouton "Upload & Analyze" de l'interface MobSF. L'analyse dure quelques minutes selon la taille
et la complexite de l'APK. A la fin, MobSF genere automatiquement un rapport avec un score de securite global.
<img width="1881" height="877" alt="image" src="https://github.com/user-attachments/assets/86ddb1f8-c39e-4ef8-acdc-0311a95dddeb" />


Points observes a l'issue de l'analyse :
- Score de securite global
- Repartition des alertes par categorie (Info, Warning, Critical)
- Nombre de verifications effectuees

---

### Tache 4 — Analyse du manifeste et des permissions

Dans la section "Manifest Analysis" du rapport MobSF, j'ai examine les elements suivants.

**Informations generales de l'application :**
- Nom du package
- Version et niveaux SDK (minimum et cible)
- Presence de `android:debuggable="true"`
- Presence de `android:allowBackup`

**Permissions demandees :**  
J'ai distingue les permissions normales (INTERNET, ACCESS_NETWORK_STATE) des permissions dangereuses (ACCESS_FINE_LOCATION,
READ_CONTACTS, etc.) et evalue si elles sont coherentes avec la fonction de l'application.

**Composants exportes :**  
J'ai identifie les activites, services, broadcast receivers et content providers avec l'attribut `android:exported="true"` 
ou un intent-filter implicitement exportable. Ces composants representent une surface d'attaque potentielle car ils sont 
accessibles depuis d'autres applications.

---

### Tache 5 — Analyse de la configuration reseau

J'ai verifie la configuration reseau de l'application en examinant :

- La presence ou l'absence du fichier `network_security_config.xml`
- L'attribut `android:usesCleartextTraffic` (autorisation du trafic HTTP non chiffre)
- Les domaines de confiance et les certificats personnalises declares
- Les URLs et endpoints codes en dur dans les ressources

Ces elements permettent d'evaluer si l'application expose des communications non securisees et si elle est vulnerable
a des attaques de type interception (MitM).

---

### Tache 6 — Analyse du code et des ressources

La section "Code Analysis" de MobSF regroupe les alertes detectees dans le code Java/Kotlin decompile. J'ai examine les
categories suivantes.

**Secrets codes en dur :**  
Cles d'API, tokens, identifiants, URLs d'environnements de developpement ou de test.

**URLs et endpoints :**  
Identification des serveurs contactes par l'application et de leur contexte (production, test, dev).

**Vulnerabilites de code :**  
Mauvaises pratiques detectees automatiquement (stockage non securise, journalisation d'informations sensibles, 
configurations de debogage actives).

Pour chaque alerte, j'ai verifie manuellement sa validite avant de la conserver dans le rapport, afin d'ecarter les faux 
positifs.

---

### Tache 7 — Correlation avec OWASP MASVS

J'ai consulte la documentation [OWASP MASVS](https://mas.owasp.org/MASVS/) pour associer chaque vulnerabilite identifiee 
a une exigence du standard. Exemple de correlation :

| Vulnerabilite | Reference MASVS | Description |
|---------------|-----------------|-------------|
| Secret code en dur dans le code source | MSTG-STORAGE-14 | Les donnees sensibles ne doivent pas etre codees en dur dans le code |
| Trafic HTTP non chiffre autorise | MSTG-NETWORK-1 | Les donnees sont chiffrees sur le reseau avec TLS |
| Composant exported sans restriction | MSTG-PLATFORM-1 | L'application n'expose que les composants strictement necessaires|

J'ai egalement identifie des tests complementaires dans le [MASTG](https://mas.owasp.org/MASTG/) pour approfondir l'analyse 
si necessaire.

---

### Tache 8 — Export et analyse du rapport complet

Le rapport a ete exporte au format PDF depuis l'interface MobSF ("Generate PDF Report"), renomme et place dans le dossier 
de resultats.

J'ai ensuite effectue un triage des alertes pour :
- Identifier les 3 a 5 vulnerabilites les plus critiques selon leur impact reel
- Classer les problemes par niveau de severite (Critique, Elevee, Moyenne, Faible)
- Documenter les faux positifs identifies avec leur justification

---

## Mini-rapport d'analyse

Le rapport complet est disponible dans [`rapport/rapport_analyse_mobsf.md`](rapport/rapport_analyse_mobsf.md).

Structure du rapport produit :

```markdown
# Rapport d'analyse statique — [Nom de l'application]

## Informations generales
- Date d'analyse : [date]
- Analyste : [nom]
- APK analyse : [nom_fichier.apk] (SHA-256 : [hash])
- Version : [version]
- Outils utilises : MobSF v[x.x] dans VM Mobexler v[x.x]

## Resume executif
[3 a 5 lignes resumant les principales decouvertes et le niveau de risque global]

## Vulnerabilites critiques

### Vulnerabilite #1 : [titre]
- Severite : [Critique / Elevee / Moyenne / Faible]
- Categorie MASVS : [reference]
- Description : [description factuelle]
- Preuve : [localisation precise dans le code ou la configuration]
- Impact : [consequences possibles]
- Remediation : [solution proposee]

## Autres observations
[Liste des problemes de moindre importance]

## Recommandations prioritaires
1. [Recommandation 1]
2. [Recommandation 2]
3. [Recommandation 3]

## Annexes
- Liste des permissions dangereuses
- Composants exportes
- Endpoints identifies
```

---

## Echelle de severite utilisee

| Niveau | Criteres |
|--------|----------|
| Critique | Exploitation facile avec impact majeur (ex : execution de code a distance) |
| Elevee | Compromission potentielle de donnees sensibles (ex : fuite de credentials) |
| Moyenne | Impact limite ou exploitation complexe (ex : elevation de privileges locale) |
| Faible | Impact minimal ou risque theorique (ex : divulgation d'informations mineures) |

---

## Glossaire

| Terme | Definition |
|-------|------------|
| APK | Android Package — archive contenant code, ressources et manifeste d'une application Android |
| DEX | Dalvik Executable — bytecode execute par la VM Android |
| Manifest | Fichier XML declarant les composants, permissions et configurations de l'application |
| Signature | Mecanisme cryptographique garantissant l'integrite et l'authenticite d'un APK |
| Permission | Autorisation requise pour acceder a certaines fonctionnalites ou donnees utilisateur |
| Exported | Attribut indiquant si un composant Android est accessible depuis d'autres applications |
| Triage | Processus de priorisation des vulnerabilites selon leur criticite |
| Faux positif | Alerte de securite incorrecte generee par un outil d'analyse automatisee |

---

## Ressources officielles

- [MobSF — GitHub](https://github.com/MobSF/Mobile-Security-Framework-MobSF) : Framework open-source d'analyse de securite mobile
- [Android Security](https://source.android.com/docs/security) : Documentation officielle sur l'architecture de securite Android
- [Network Security Config](https://developer.android.com/privacy-and-security/security-config) : Guide de configuration de la securite reseau Android
- [Android Security Best Practices](https://developer.android.com/privacy-and-security/security-best-practices) : Recommandations officielles Google
- [OWASP MAS](https://mas.owasp.org/) : Projet OWASP Mobile Application Security
- [OWASP MASTG](https://mas.owasp.org/MASTG/) : Guide de test de securite pour applications mobiles
- [OWASP MASVS](https://mas.owasp.org/MASVS/) : Standard de verification de securite pour applications mobiles

---

## Troubleshooting

**MobSF ne demarre pas**  
Verifier qu'aucun autre service n'utilise le port 8000, puis relancer avec `./run.sh 127.0.0.1:8000`. Consulter les logs 
dans le terminal pour identifier la cause.

**Erreur lors de l'upload de l'APK**  
Verifier que l'APK est valide (archive ZIP correcte) et que sa taille ne depasse pas la limite configuree. Verifier aussi
les permissions du fichier.

**Analyse incomplete ou erreurs**  
Certaines applications fortement obfusquees peuvent generer des erreurs d'analyse. Verifier l'espace disque disponible 
dans la VM et consulter les logs MobSF.

**Rapport non genere**  
Essayer le format JSON en alternative au PDF. Verifier les permissions du dossier de destination et l'espace disque.

**Trop de faux positifs**  
L'analyse automatisee genere naturellement des faux positifs. Chaque alerte critique doit etre verifiee manuellement avant
d'etre incluse dans le rapport. Documenter les faux positifs avec leur justification.

---

