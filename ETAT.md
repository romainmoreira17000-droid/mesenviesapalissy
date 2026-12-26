# État du projet — Ma parole compte ! (Palissy)

Dernière mise à jour : 2026-12-26

## Sprint en cours
#5, branche `feat/carnival-3d-planet` : planète 3D de la page carnaval, tournée vers le continent du groupe.
- [x] 4 images `img/carn/planete-<continent>.webp` (faites avec Blender, sans animaux)
- [x] L'animal choisi apparaît sur le continent
- [x] Vérifié en local, 8 classes, téléphone et tablette, sans rien envoyer
- [ ] Merge de la PR par Romain (= mise en ligne)

## Derniers sprints
- #1 / PR #2 : balise `mobile-web-app-capable` ajoutée (avertissement console) — en ligne.
- #3 : ajout de `CLAUDE.md` et `ETAT.md`.

## Prochaine action concrète
Romain relit et merge la PR du sprint #5. Ensuite, idées possibles (à valider avec Romain) :
- Sur téléphone, les boutons du haut (Plein écran, Voix, Espace animateur) prennent 2 lignes et poussent le contenu.
- README : ajouter l'espace carnaval (absent de la liste des portes).

## Décisions prises (et pourquoi)
- Planète du carnaval sans animal avant le choix : en montrer un influencerait le vote. Océanie volontairement agrandie pour rester visible.
- Pas de réponse de test envoyée en prod lors de la vérification du 2026-11-13 : anon ne peut pas effacer, Romain a préféré ne rien écrire. L'envoi final du parcours enfant reste non testé.

## Points en suspens / questions pour Romain
- Aucun.

## Commandes du projet
```bash
python -m http.server 8765   # servir en local (attention : base de prod)
```

## Environnement
- Projet Supabase : whwsyufgsxuutocskphz
- Hébergement : GitHub Pages (branche main, racine)
- Variables : aucune (config dans `config.js`, clé publishable uniquement)
