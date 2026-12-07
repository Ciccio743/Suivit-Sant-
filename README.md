# Mon suivi santé

Appli web mobile de suivi quotidien : pas, marche, kcal, exercice, sommeil, cœur (FC repos, FC moyenne, VFC), hygiène de vie (eau, fruits et légumes, grignotages, énergie), sport, consommations (alcool, cigarettes, cannabis, autre), poids et tour de taille.

- **Aujourd'hui** : trois anneaux (Bouger, Exercice, Pas), scores Sommeil, Récup et Discipline, niveau et XP, saisie en un tap, messages de motivation en cas d'excès.
- **Sport** : journal des séances (cardio et muscu avec séries, reps, charges), minutes par semaine, records, progression par exercice et prochaine séance conseillée.
- **Bilan** : plan personnalisé (IMC, besoins, protéines, eau), conseils du jour, semaine comparée, courbe de poids, séries « jours sans » avec bienfaits, historique.

- **Moi** : profil, objectifs et pas-à-pas du Raccourci iOS qui copie les données Santé (Apple Watch) chaque soir à 21 h 30.

Version en ligne : https://ciccio743.github.io/Suivit-Sant-/ (GitHub Pages, données gardées sur le téléphone)

Version Claude : https://claude.ai/artifact/DMFrCHdQEgjruM5uaMxAD8 (données sauvegardées dans le compte Claude)

Le fichier `index.html` est autonome. Les données sont enregistrées dans la base de l'artifact Claude (`jours/<AAAA-MM-JJ>`, `profil/moi`), ou dans le navigateur en dehors de Claude.

Format collé depuis le Raccourci :

```
pas=8432 km=6,2 kcal=412 exo=35 sommeil=7,4 fcr=62 fcm=78 vfc=41
```
