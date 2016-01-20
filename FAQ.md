# Welcome to the StatApp-Collaborative-Filtering wiki!

***

## FAQ

### Comment déterminer le temps de calcul d'un morceau de code ?

Pour déterminer le temps de calcul d'un morceau de code, il faut rajouter les codes suivants : 

```R
start.time <- Sys.time()
 #codage
end.time <- Sys.time() 
time.taken <- end.time - start.time
time.taken
```
> pensez à retirer ces morceaux de code lorsque vous les publiez sous github.

### Faut-il utiliser les = ou les <-

Je ne sais pour quelle raison, mais on m'a toujours dit (et j'ai toujours lu), qu'il fallait utiliser les <-.
Donc, au lieu de faire : 
```R
N = 100
```
Faites : 

```R
N <- 100
```

### Comment utiliser Git Bash ?

Une fois Git Bash installé, suivre les étapes de ce guide : http://rogerdudler.github.io/git-guide/index.fr.html
```bash
git clone https://github.com/kkmm001/StatApp-Collaborative-Filtering #cloner un dépôt
git add file.R # ajouter le fichier
git commit -m "Commentaires" 
git push origin master 
```





