# TP N°2 : Linux & Scripting Bash

## Exercice 2.1
La commande chmod 644 donne les permissions suivantes :
- Propriétaire : lecture et écriture.
- Groupe : lecture.


cat > REPONSES.md <<'EOF'
# TP N°2 : Linux & Scripting Bash

## Exercice 2.1
La commande chmod 644 donne les permissions suivantes :
- Propriétaire : lecture et écriture.
- Groupe : lecture.
- Autres : lecture.

Le propriétaire ne peut pas exécuter le fichier car le droit x est absent.

## Exercice 2.2
Les guillemets autour de "$UTILISATION" permettent de protéger la variable et d'éviter des erreurs lorsqu'elle est vide ou contient des espaces.

## Exercice 2.3
Sans set -Eeuo pipefail, le script peut continuer après une erreur de la commande tar. Cela risque de produire une sauvegarde incomplète ou incorrecte.
Cette instruction permet de mieux gérer les erreurs et d'arrêter le script lorsqu'une commande échoue.

## Exercice 2.4
Cron utilise des chemins absolus parce que son environnement d'exécution est différent de celui du terminal. Il ne connaît pas nécessairement le répertoire courant ni les variables d'environnement de l'utilisateur.

## Exercice 2.5
Pour transformer le script en véritable pipeline CI, on peut ajouter :
- L'installation des dépendances.
- La compilation du projet.
- L'exécution des tests automatisés.
- L'analyse de la qualité du code.
- La génération des rapports.

Les points de défaillance possibles sont le clonage du dépôt, les dépendances manquantes, les erreurs de compilation, les tests échoués et les problèmes de connexion.
Les codes de retour permettent de détecter les erreurs et d'indiquer si chaque étape a réussi ou échoué.
