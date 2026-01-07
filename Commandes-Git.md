## CRÉER DES DÉPÔTS
Démarrer un nouveau dépôt ou en obtenir un depuis une URL existante

* Créer un dépôt local à partir du nom spécifié : 
`$ git init [nom-du-projet]`
* Télécharger un projet et tout son historique de versions : 
`$ git clone [url]`

## EFFECTUER DES CHANGEMENTS
Consulter les modifications et effectuer une opération de commit

* Lister tous les nouveaux fichiers et les fichiers modifiés à commiter : 
`$ git status`
* Ajouter un instantané du fichier, en préparation pour le suivi de version : 
`$ git add [fichier]`
* Enlever le fichier de l'index, mais conserve son contenu : 
`$ git reset [fichier]`
* Montrer les modifications de fichier qui ne sont pas encore indexées : 
`$ git diff`
* Montrer les différences de fichier entre la version indexée et la dernière version : 
`$ git diff --staged`
* Enregistrer des instantanés de fichiers de façon permanente dans l'historique des versions : 
`$ git commit -m "[message descriptif]"`

