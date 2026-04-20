# Processeur RISC-V RV32

Implémentation d'un processeur **RISC-V 32 bits** conçu avec le simulateur de circuits logiques [Digital](https://github.com/hneemann/Digital). Le projet couvre le chemin de données complet, l'unité arithmétique et logique (UAL), le banc de registres, et une unité de contrôle à machine d'états finis.

---

## Aperçu

Le processeur implémente un sous-ensemble de l'ISA **RV32I** :

- Architecture **32 bits** (données et instructions)
- **8 registres généraux** 32 bits (R0–R7)
- **UAL 32 bits** : ADD, SUB, AND, OR, XOR + décalages
- **RAM 256 × 32 bits** (adresse 8 bits, données 32 bits)
- **Unité de contrôle FSM** à 4 états (Q1–Q4), séquenceur micro-opérations
- Format d'instruction RISC-V standard : opcode 7 bits, rd/rs1/rs2 5 bits, fct3 3 bits, immédiats
- Deux versions : automatique (`rv32.dig`) et manuelle (`rv32_manuel.dig`)

---

## Structure du pipeline (5 étages)

```
┌─────────────┐   ┌─────────────┐   ┌─────────────┐   ┌─────────────┐   ┌─────────────┐
│    Fetch    │ → │   Decode    │ → │   Execute   │ → │   Memory    │ → │  Write-back │
│  PC → RI   │   │  BR.dig     │   │  ual.dig    │   │  MAR / MDR  │   │  BR.dig     │
└─────────────┘   └─────────────┘   └─────────────┘   └─────────────┘   └─────────────┘
```

| Registre | Rôle |
|----------|------|
| PC | Program Counter (32 bits) |
| RI | Instruction Register (32 bits) |
| MAR | Memory Address Register (32 bits) |
| MDR | Memory Data Register (32 bits) |
| BR | Banc de registres 8×32 bits |

---

## Fichiers

| Fichier | Rôle |
|---------|------|
| `rv32.dig` | **Module top-level** — processeur complet avec contrôle automatique |
| `rv32_manuel.dig` | Version avec signaux de contrôle exposés pour débogage manuel |
| `circuit_controle.dig` | Unité de contrôle — FSM 4 états, décode l'OPCODE et génère les micro-opérations |
| `BR.dig` | Décodeur d'instruction + multiplexeurs du banc de registres |
| `ual.dig` | UAL 32 bits (ADD, SUB, AND, OR, XOR, décalages) |
| `registre8.dig` | Banc de registres 8×32 bits |
| `boite.dig` | Calculateur de parité (logique de contrôle) |
| `Tableau_de_verite.xlsx` | Table de vérité de l'unité de contrôle |

---

## Unité de contrôle

`circuit_controle.dig` implémente une **machine d'états finis à 4 bascules D** (Q1–Q2–Q3–Q4).

À chaque cycle d'horloge, elle génère les signaux de contrôle du chemin de données :

| Signal | Rôle |
|--------|------|
| `W.RI` | Écriture dans le registre d'instruction |
| `W.PC` | Écriture dans le Program Counter |
| `W.REG` | Écriture dans le banc de registres |
| `W.MAR` | Écriture dans MAR |
| `W.MDR` | Écriture dans MDR |
| `GATE.PC` | Mise sur le bus du PC |
| `GATE.RES` | Mise sur le bus du résultat UAL |
| `GATE.RS2` | Mise sur le bus de RS2 |
| `GATE.MDR` | Mise sur le bus du MDR |
| `OE.RAM` | Output Enable RAM |
| `WE.RAM` | Write Enable RAM |
| `MUX.S` | Sélecteur de source UAL (registre ou immédiat) |
| `MUX.SUB` | Sélecteur soustraction UAL |
| `MUX.UAL` | Sélecteur d'opération UAL |
| `MUX.JALR` | Sélecteur pour JALR |
| `MUX.MDR` | Sélecteur source MDR |

---

## Instructions RISC-V supportées

Format RV32I (instruction 32 bits) :

```
 31      25 24  20 19  15 14  12 11   7 6      0
┌──────────┬──────┬──────┬──────┬──────┬────────┐
│  funct7  │  rs2 │  rs1 │ fct3 │  rd  │ opcode │
└──────────┴──────┴──────┴──────┴──────┴────────┘
```

| Type | Exemples | Description |
|------|---------|-------------|
| R-type | `ADD`, `SUB`, `AND`, `OR`, `XOR` | Opérations registre-registre |
| I-type | `ADDI`, `LW`, `JALR` | Opérations avec immédiat / chargement |
| S-type | `SW` | Stockage mémoire |
| B-type | `BEQ`, `BNE` | Branchements conditionnels |
| J-type | `JAL` | Saut inconditionnel |

---

## Prérequis

**Outil requis : Digital** — simulateur de circuits logiques par Helmut Neemann.

- Écrit en Java, multiplateforme (Windows, Linux, macOS)
- Téléchargement : [github.com/hneemann/Digital](https://github.com/hneemann/Digital/releases)
- Nécessite **Java 8 ou supérieur**

Vérifier Java :
```bash
java -version
```

Installer Java si absent :
```bash
# Ubuntu / Debian
sudo apt install default-jre

# macOS
brew install openjdk
```

---

## Simulation

### 1. Ouvrir le projet

```bash
# Cloner le repo
git clone https://github.com/fvlekk/processeur.git
cd processeur
```

Lancer Digital :
```bash
java -jar Digital.jar
```

Ou double-cliquer sur `Digital.jar` si Java est installé.

### 2. Charger le processeur

- **File → Open** → sélectionner `rv32.dig` (version complète automatique)
- Ou `rv32_manuel.dig` pour contrôle pas-à-pas

### 3. Charger un programme en RAM

1. Double-cliquer sur le composant **RAM** dans `rv32.dig`
2. Dans la fenêtre RAM, entrer les instructions en hexadécimal RV32I
3. Exemple — ADDI x1, x0, 5 :
   ```
   Adresse 0x00 : 00500093
   ```

### 4. Lancer la simulation

- **Simulation → Start** (ou `F5`)
- Régler la fréquence d'horloge (recommandé : 2 Hz pour observer étape par étape)
- Observer les valeurs dans PC, RI, MAR, MDR et le banc de registres

### 5. Mode manuel (`rv32_manuel.dig`)

Active les entrées de contrôle manuellement pour tester chaque micro-opération indépendamment :
- Cocher/décocher `W.PC`, `W.RI`, `GATE.PC`, etc.
- Utile pour déboguer le chemin de données

---

## Déploiement

Ce projet est un projet de simulation pure — aucun binaire à compiler, aucun serveur requis.

### Utilisation locale

```bash
git clone https://github.com/fvlekk/processeur.git
cd processeur
# Lancer Digital et ouvrir rv32.dig
java -jar /chemin/vers/Digital.jar
```

### Via Docker (Java inclus)

```dockerfile
FROM openjdk:17
WORKDIR /app
COPY . .
# Digital.jar doit être présent dans le dossier
CMD ["java", "-jar", "Digital.jar", "rv32.dig"]
```

### Compatibilité

| Environnement | Compatible |
|---------------|------------|
| Windows | Oui |
| Linux | Oui |
| macOS | Oui |
| WSL2 | Oui (avec serveur X ou WSLg) |

---

## Architecture détaillée

```
rv32.dig (top-level)
├── BR.dig                   ← Décodeur instruction + registres source/dest
│   └── registre8.dig ×N    ← Banc de registres 8×32 bits
├── ual.dig                  ← UAL 32 bits
├── boite.dig                ← Parité / logique auxiliaire
├── circuit_controle.dig     ← FSM de contrôle (OPCODE → micro-ops)
└── RAMSinglePortSel         ← 256 × 32 bits (programme + données)
```

Le chemin de données utilise des **tunnels** pour router les signaux de contrôle sans fils croisés (W.RI, W.PC, W.REG, MUX.*, GATE.*, OE.RAM, WE.RAM).

---

## Licence

Ce projet est distribué sous licence [MIT](LICENSE).
