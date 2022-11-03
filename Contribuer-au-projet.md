1 - Mettre à jour la branche develop:  
- `$ git checkout develop`
- `$ git fetch && git pull`

2 - Créer votre branche `$ git checkout -b <type>/<ticket_id>`
- type : 
  - `feature` si ticket=[`feature`,`task`]
  - `bugfix` si ticket=[`bug`]
- ticket_id : numéro du ticket sur les Issues
- Exemples : `feature/124`, `bugfix/36`
<br>  

3 - Commit avec signature GPG : `$ git commit -S -m '<type>:<subjet>`
- type : `[Feat|Fix|Refactor|Style|Build|Doc]`
- subjet : inférieur à 50 char, lowercase
- Exemples :  
  - `Feat: implement login`
  - `Fix: fix request timeout`
<br>    

3 - Push la branche: `$ git push -u origin <branch>`  
`-u` seulement la première fois que la branch est pushed.  

4 - Une fois la fonctionnalité terminée:
- `$ git checkout develop`
- `$ git fetch && git pull`
- `$ git checkout <branch>` 
- `$ git rebase develop`  

Si besoin de fusionner ([Squash](https://www.internalpointers.com/post/squash-commits-into-one-git)) des commits: `$ git rebase -i HEAD~n`.   

5 - Push ou force push si squash : `git push [--force]`
     
6 - Créer une [Pull Request](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request) `(feature -> develop)` 
