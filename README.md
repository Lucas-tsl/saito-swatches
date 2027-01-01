![Saito Swatches](.wordpress-org/assets/banner-1544x500.png)

# Saito Swatches

Plugin WordPress / WooCommerce de la famille Saito : remplace les listes déroulantes des produits variables par des swatches cliquables (image, couleur, icône, bouton, image de la variation), réglables pour toute la boutique ou produit par produit, sans surcharger de template WooCommerce.

- Swatches sur la fiche produit et sur les pages boutique (thèmes classiques et blocs).
- **Prix à l'unité** (« 115,00 € / 100 ml ») pour les variations et les produits simples.
- **Badge de rupture de stock** (« Bientôt disponible », « Épuisé »…) sur les valeurs épuisées.
- Prix dans le swatch, combinaisons indisponibles grisées ou masquées, accessibilité clavier.
- Images et couleurs transmises au panier flottant de [Saito Navi](https://github.com/Lucas-tsl/saito-navi).

Réglages : **Saito → Vignettes** (menu commun des plugins Saito) et onglet **Saito Swatches** de chaque produit. Détails dans [readme.txt](readme.txt).

📖 **Documentation et téléchargement : [lucas-troteseil.fr/saito/saito-swatches](https://lucas-troteseil.fr/saito/saito-swatches)**

## Développement

```
composer install && vendor/bin/phpcs      # WordPress Coding Standards
for t in tests/test-*.php; do php "$t"; done
npm install && npm run lint                 # ESLint + Stylelint
./scripts/build-wporg-release.sh            # zip WordPress.org dans build/
```

Le menu « Saito » commun vient de [saito-hub](https://github.com/Lucas-tsl/saito-hub) (`includes/saito-hub/`, ne pas modifier ici).

## Publier sur WordPress.org

`.github/workflows/wordpress-org.yml` envoie la version dans le SVN
(`trunk/`, `tags/<version>/` et les visuels de `.wordpress-org/assets/`) :

1. Sur chaque pull request : Plugin Check et simulation, rien n'est envoyé.
2. Une fusion ou un tag seul n'envoie rien.
3. Release GitHub `v<version>` publiée depuis `main` : contrôle, puis attente
   de l'accord dans l'environnement `wordpress-org`, puis envoi.

Réglage à faire une fois, dans **Settings > Environments** : créer
`wordpress-org`, cocher **Required reviewers**, y ajouter le secret
`SVN_PASSWORD` (mot de passe SVN généré dans le profil WordPress.org). Sans
relecteur obligatoire, l'envoi est refusé. Tant que le plugin n'a pas de dépôt
SVN, le workflow n'envoie rien.

Simulation en local, après `build-wporg-release.sh` : `./scripts/deploy-wporg.sh saito-swatches`.

## Licence

GPLv2 ou ultérieure.
