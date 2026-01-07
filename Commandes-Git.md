## Créer des dépôts
Démarrer un nouveau dépôt ou en obtenir un depuis une URL existante

* Créer un dépôt local à partir du nom spécifié : `$ git init [nom-du-projet]`
* Télécharger un projet et tout son historique de versions : `$ git clone [url]`

## Effectuer des changements
Consulter les modifications et effectuer une opération de commit

* Lister tous les nouveaux fichiers et les fichiers modifiés à commiter : `$ git status`
* Ajouter un instantané du fichier, en préparation pour le suivi de version : `$ git add [fichier]`
* Enlever le fichier de l'index, mais conserve son contenu : `$ git reset [fichier]`
* Montrer les modifications de fichier qui ne sont pas encore indexées : `$ git diff`
* Montrer les différences de fichier entre la version indexée et la dernière version : `$ git diff --staged`
* Enregistrer des instantanés de fichiers de façon permanente dans l'historique des versions : `$ git commit -m "[message descriptif]"`

## Grouper des changements
Nommer une série de commits et combiner les résultats de travaux terminés

* Lister toutes les branches locales dans le dépôt courant : `$ git branch`
* Créer une nouvelle branche : `$ git branch [nom-de-branche]`
* Basculer sur la branche spécifiée et met à jour le répertoire de travail : `$ git checkout [nom-de-branche]`
* Combiner dans la branche courante l'historique de la branche spécifiée : `$ git merge [nom-de-branche]`
* Supprimer la branche spécifiée : $ `git branch -d [nom-de-branche]`
* Créer une nouvelle branche et basculer directement dessus : `git switch -c [nom-de-branche]` 
* Basculer sur la branche déjà existante spécifiée : `git switch [nom-de-branche]` 

## Synchroniser les changements
Référencer un dépôt distant et synchroniser l'historique de versions

* Récupérer tout l'historique du dépôt nommé : `$ git fetch [nom-de-depot]`
* Fusionner la branche du dépôt dans la branche locale courante : `$ git merge [nom-de-depot]/[nom-de-branche]`
* Envoyer tous les commits de la branche locale vers GitHub : `$ git push [alias] [nom-de-branche]`
* Récupérer tout l'historique du dépôt nommé et incorpore les modifications : `$ git pull`

## Gestion des tags
Un tag est un marqueur dans l’historique des commits d’un dépôt, utilisé pour signaler un point précis, comme une version spécifique ou un jalon important du projet. Les tags permettent de versionner le code (par exemple, v1.0, v2.1), facilitant ainsi le suivi des évolutions et le retour à des versions antérieures. Ils servent également de points de référence pour identifier le code associé à des versions particulières lors de la publication de nouvelles fonctionnalités ou corrections.

* Créer un tag avec un message décrivant le tag : `git tag -a [nom-du-tag] -m "[message descriptif]"`
* Pousse le tag vers le dépôt distant : `git push origin –tags`

## Enregistrer des fragments
Mettre en suspens des modifications non finies pour y revenir plus tard

* Enregistrer de manière temporaire tous les fichiers sous suivi de version qui ont été modifiés : `$ git stash`
* Lister toutes les remises : `$ git stash list`
* Appliquer une remise et la supprime immédiatement : `$ git stash pop`
* Supprimer la remise la plus récente : `$ git stash drop`
* Appliquer une remise, sans la supprimer : `git stash apply`
* Supprimer toutes les remises : `git stash clear`
