# Générateur de Mots de Passe Sécurisés

## Introduction

Le générateur de mots de passe sécurisés est une application Python permettant de générer des mots de passe forts en fonction de divers critères, tels que la longueur du mot de passe et l'inclusion ou l'exclusion de majuscules, de chiffres et de caractères spéciaux. Ce projet vise à fournir un moyen simple et efficace de créer des mots de passe robustes.

## Fonctionnalités

- Génération de mots de passe aléatoires avec diverses options de personnalisation.
- Copie automatique du mot de passe généré dans le presse-papiers.
- Enregistrement des mots de passe générés dans un fichier d'historique.

## Comment Utiliser

1. Clonez le dépôt vers votre machine locale : `git clone https://github.com/votre_utilisateur/generateur-mots-de-passe.git`
2. Exécutez le script principal `main.py` pour générer un mot de passe sécurisé.
3. Utilisez les options de ligne de commande pour personnaliser la génération du mot de passe.

## Exemples

### Génération d'un mot de passe de 16 caractères avec majuscules, chiffres et caractères spéciaux :

```bash
python main.py --length 16 --uppercase --digits --special

