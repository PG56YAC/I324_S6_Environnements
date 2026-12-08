# I324 – S6 – Environnements

Aujourd'hui, chaque version est d'abord essayée en **acceptation**. La **production** ne reçoit que des versions numérotées, quand quelqu'un le décide. Et si une version casse, on revient en arrière.

Les missions arrivent une par une dans le ticket **Missions** de votre projet GitLab, comme jeudi. S'il vous reste des missions de jeudi, le ticket les donne d'abord.

## Pour commencer

1. Démarrez la VM gitlab, attendez 3 minutes, puis démarrez la VM runner et la VM serveur.
2. Dans le terminal de VS Code, dans le dossier `todo`, récupérez le code du jour et poussez-le :
   ```
   git pull --no-rebase --no-edit https://github.com/PG56YAC/I324_S6_Environnements.git main
   git push gitlab main
   ```
3. À la fin du pipeline, ouvrez **Plan › Issues › Missions** : les missions de vendredi sont là.

Les questions se répondent dans `reponses.md`, sur la ligne indiquée (`q6`, `q7`…).

## Problèmes fréquents

| Ce que vous voyez | Que faire |
|---|---|
| Pas de ticket Missions | Ouvrez le dernier pipeline, job **missions** : la fin du journal dit ce qui manque. |
| « MISSIONS_JETON n'existe pas » | Étape 4 : vérifiez le nom de la variable. |
| « Le jeton MISSIONS_JETON est refusé » | Le rôle doit être Reporter et le scope api. Créez un nouveau jeton et remplacez la valeur de la variable. |
| Commit refusé par le hook | Le message doit suivre le format `type: description`, par exemple `ci: active les missions`. |

## Dans ce dépôt

| Fichier | Rôle |
|---|---|
| `reponses.md` | Vos réponses aux questions des missions |
| `deploy/deployer.sh` | Script de déploiement, lancé sur le serveur par le pipeline. À compléter (mission 5). |
| `outils/preparer-*.sh` | Préparation des VM gitlab, runner et serveur |
| `ci/build.yml`, `ci/ssh.yml` | Jobs fournis. Ne pas modifier. |
| `ci/missions.yml`, `ci/missions.js` | Contrôle des missions. Ne pas modifier. |
| `ci/verifier.yml`, `ci/verifier.js` | Contrôle de la S5. Ne pas modifier. |

---

Application d'origine : [docker/getting-started-app](https://github.com/docker/getting-started-app), licence MIT.
