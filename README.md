# Code promo Mango, recuperation automatique depuis shopilo.fr

Module Python pour la recuperation automatique de **codes promo Mango** depuis [shopilo.fr](https://shopilo.fr/reductions/mango.com). Renvoie les **coupons Mango** actifs au format JSON, pret a etre integre dans un bot Telegram, une extension de navigateur ou tout autre outil.

**Page live :** [shopilo-fr.github.io/code-promo-mango](https://shopilo-fr.github.io/code-promo-mango/)

![Python 3.8+](https://img.shields.io/badge/python-3.8+-blue) ![License MIT](https://img.shields.io/badge/license-MIT-green)

## Installation

```bash
pip install requests beautifulsoup4
git clone https://github.com/shopilo-fr/code-promo-mango
cd code-promo-mango
python fetch.py
```

## Exemple de sortie

```json
[
  {
    "store": "Mango",
    "code": "SHOPILO15",
    "discount": "15%",
    "description": "15% de reduction sur la mode femme et homme",
    "expires": "2026-10-13",
    "source": "https://shopilo.fr/reductions/mango.com"
  }
]
```

## Coupons Mango disponibles

| Reduction | Description | Source |
|----------|-----------|-------|
| 15% | 15% de reduction sur la mode femme et homme | [shopilo.fr](https://shopilo.fr/reductions/mango.com) |

Codes actifs : **[shopilo.fr/reductions/mango.com](https://shopilo.fr/reductions/mango.com)**

## Questions frequentes

### Comment utiliser un code promo Mango ?
Copiez le code depuis le tableau ci-dessus ou depuis [shopilo.fr](https://shopilo.fr/reductions/mango.com), ajoutez les produits a votre panier sur Mango et saisissez le code au moment du paiement dans le champ prevu.

### Combien de temps durent les coupons Mango ?
Chaque coupon a une date d'expiration indiquee dans la colonne "Expiration". Le script fetch.py renvoie uniquement les coupons actifs au moment de l'execution.

### Ou trouver les bons de reduction Mango les plus recents ?
La page [shopilo.fr/reductions/mango.com](https://shopilo.fr/reductions/mango.com) est mise a jour quotidiennement avec les codes promo Mango, bons de reduction Mango et coupons promotionnels Mango les plus recents.

### Le code ne fonctionne pas. Que faire ?
Verifiez la date d'expiration et les conditions (montant minimum de commande, produits eligibles). Certains codes sont valables uniquement sur l'application mobile ou pour la premiere commande.

## A propos de Mango

Mango est l'une des boutiques en ligne les plus populaires. Sur [shopilo.fr](https://shopilo.fr/reductions/mango.com), retrouvez les meilleurs codes promo Mango, coupons Mango verifies et bons de reduction Mango actifs, mis a jour chaque jour.

## Installation npm

```bash
npm install code-promo-mango
```

```javascript
const { fetchCoupons } = require('code-promo-mango');
fetchCoupons().then(data => console.log(data));
```

## Licence

MIT, donnees extraites de [shopilo.fr](https://shopilo.fr)
