# Contribuer aux projets de pro-IT-SIO

## 1. Récupérer le projet
```bash
git clone https://github.com/pro-IT-SIO/<projet>.git
cd <projet>
```

## 2. Créer une branche
Ne jamais travailler directement sur `main`.
```bash
git switch -c feature/ma-fonctionnalite
```
Préfixes : `feature/` (nouveauté), `fix/` (correction), `docs/` (documentation).

## 3. Commiter proprement
Format : `type: description courte`

| Type | Quand |
|---|---|
| `feat` | nouvelle fonctionnalité |
| `fix` | correction de bug |
| `docs` | documentation |
| `style` | mise en forme, CSS |
| `refactor` | réorganisation du code |

Exemple : `feat: ajout du formulaire de connexion`

⚠️ Configurez Git avec **l'e-mail de votre compte GitHub**, sinon vos commits
n'apparaîtront pas dans les contributeurs :
```bash
git config --global user.name "Prénom Nom"
git config --global user.email "email-du-compte-github@exemple.fr"
```

## 4. Ouvrir une Pull Request
```bash
git push -u origin feature/ma-fonctionnalite
```
Puis sur GitHub : **Compare & pull request**. Un autre membre relit et valide avant la fusion.

## 5. Règles
- Pas de mots de passe, clés ou fichiers `.env` dans le dépôt.
- Chaque projet a un README à jour (objectif, installation, membres).
- On reste bienveillant dans les relectures.
