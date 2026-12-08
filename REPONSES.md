# TP N°4 : Docker - Réponses

## Exercice 1
**Q1.** Le client Docker contacte le démon ; le démon télécharge l'image hello-world depuis Docker Hub ; il crée un conteneur qui exécute le programme ; il renvoie la sortie au client qui l'affiche.
**Q2.** `-i` garde STDIN ouvert ; `-t` alloue un pseudo-terminal.
**Q3.** Le conteneur vit tant que son processus principal (PID 1, sh) tourne ; `exit` termine sh.
**Q4.** Oui : `docker start` relance le même conteneur avec sa couche d'écriture.
**Q5.** Non : `docker rm` supprime la couche d'écriture ; le nouveau conteneur repart de l'image. Les données d'un conteneur sont éphémères.
**Q6.** `--rm` supprime le conteneur automatiquement à son arrêt.
**Q7.** IP 172.17.0.2 (réseau bridge, passerelle 172.17.0.1) ; mapping 0.0.0.0:8080 -> 80/tcp.
**Q8.** `run` crée et démarre un nouveau conteneur ; `exec` lance une commande dans un conteneur déjà actif.
**Q9.** Non : la modification était dans la couche du conteneur supprimé ; l'image nginx est intacte.
**Q10.** Sans `-it`, STDIN est fermé : `input()` lève EOFError et le conteneur sort en Exited (1).
**Q11.** L'image est un modèle en lecture seule ; le conteneur est une instance en exécution avec sa couche d'écriture.

## Exercice 2
**Q1.** Le fichier était dans la couche d'écriture du conteneur, supprimée avec lui.
**Q2.** Oui : le volume nommé est indépendant des conteneurs.
**Q3.** nginx + application qui partagent les fichiers uploadés ; ou un conteneur de sauvegarde qui monte le volume d'une base.
**Q4.** Oui : le bind mount monte directement le dossier de l'hôte, sans copie.
**Q5.** Le montage est en lecture seule (`:ro`).
**Q6.** Volume nommé : géré par Docker, emplacement /var/lib/docker/volumes, pour les données d'application. Bind mount : dossier de l'hôte choisi par l'utilisateur, pour le développement.
**Q7.** Oui : PostgreSQL écrit dans le volume pgdata, qui survit à `docker rm`.
**Q8.** /var/lib/docker/volumes/pgdata/_data (dans la VM WSL2 de Docker Desktop).
**Sauvegarde :** `docker run --rm -v pgdata:/source:ro -v "$(pwd):/backup" alpine tar czf /backup/pgdata-backup.tgz -C /source .`
**Remarque :** conteneurs a et b renommés ca et cb (nom de 2 caractères minimum).

## Exercice 3
**Q1.** bridge : réseau par défaut avec IP privée ; host : partage la pile réseau de l'hôte ; none : aucun réseau.
**Q2.** Le bridge par défaut n'a pas de DNS intégré.
**Q3.** Les réseaux définis par l'utilisateur ont un DNS intégré qui résout les noms de conteneurs.
**Q4.** Même réseau : les conteneurs communiquent directement ; publier un port ne sert que pour l'hôte.
**Q5.** Non : aucun port publié, l'hôte n'a pas de route vers le conteneur.
**Q6.** Le nom sert entre conteneurs d'un même réseau (port interne) ; le port publié sert à l'accès depuis l'hôte.
**Q7.** L'isolation réduit la surface d'attaque (la base n'est pas joignable depuis les conteneurs exposés).

## Exercice 4
**Q1.** Pour profiter du cache des couches : les dépendances changent rarement.
**Q2.** Oui : `down` conserve les volumes nommés.
**Q3.** Non : `down -v` supprime aussi le volume.
**Q4.** Le réseau Compose ex4_default et son DNS résolvent le nom de service `redis`.
**Q5.** Le 2e conteneur échoue : le port hôte 5000 est déjà alloué.
