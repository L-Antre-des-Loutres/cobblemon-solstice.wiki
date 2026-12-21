<!-- Page générée automatiquement : les modifications faites ici seront perdues. -->

**Français** · [English](https://github.com/matheo-1712/cobblemon-solstice/wiki/Moves)

Les attaques inédites de Cobblemon Solstice.

| Nom | Effet | Identifiant | Pokémon |
| --- | --- | --- | --- |
| **Cascade Corail** | Le lanceur abat sur la cible une vague chargée d'éclats de corail, qui restent plantés autour de l'ennemi comme des picots. | `coralcascade` | [[Oratoria]] |
| **Feuille Glacée** | Le lanceur projette sur la cible des feuilles couvertes de glace, ce qui peut la geler. | `frozenleaf` | [[Torterra]] |
| **Piqué Glacial** | Le lanceur fond sur la cible depuis le ciel, enveloppé de glace. S'il échoue, il s'écrase et se blesse gravement. | `glacialdive` | [[Aéroptéryx]] |

## Feuille Glacée

> Le lanceur projette sur la cible des feuilles couvertes de glace, ce qui peut la geler.

| | |
|---|---|
| Type | Plante |
| Catégorie | Physique, sans contact |
| Puissance / Précision / PP | 90 / 100 % / 10 |
| Effet | 20 % de chances de geler la cible |

Elle touche uniquement comme une attaque Plante : les attaques Glace de Torterra gardent leur rôle.
Comme toujours, les types Glace ne peuvent pas être gelés.

**Animation** : les feuilles de Tranch'Herbe, puis le givre de Laser Glace sur la cible. Pour donner à
un modèle sa propre animation, ajouter `frozenleaf` dans les `animations` de son poser.

## Cascade Corail

> Le lanceur abat sur la cible une vague chargée d'éclats de corail, qui restent plantés autour de l'ennemi comme des picots.

| | |
|---|---|
| Type | Eau |
| Catégorie | Spéciale, sans contact |
| Puissance / Précision / PP | 80 / 100 % / 15 |
| Effet | Pose une rangée de Picots chez l'adversaire à chaque coup réussi (3 au maximum) |

Elle fonctionne comme Vagues à Lames, mais en spécial. Les Picots touchent chaque Pokémon qui entre
chez l'adversaire : 1/8 de ses PV max avec une rangée, 1/6 avec deux, 1/4 avec trois. Les Pokémon Vol, les
porteurs de Lévitation et les Bottes Antidanger y échappent. Tour Rapide et Anti-Brume les retirent.

- Les Picots ne sont posés que si l'attaque touche, et seulement si Oratoria est encore debout après.
- Contre un Clone, les Picots sont quand même posés.
- **Sans Limite** renforce l'attaque mais empêche les Picots, comme pour Vagues à Lames.

Sous le Soleil Estival d'Oratoria, elle garde sa puissance normale au lieu de perdre 50 %.

**Animation** : le jet d'Hydrocanon, puis les éclats de roche d'Éboulement sur la cible. Pour donner à
un modèle sa propre animation, ajouter `coralcascade` dans les `animations` de son poser.

## Piqué Glacial

> Le lanceur fond sur la cible depuis le ciel, enveloppé de glace. S'il échoue, il s'écrase et se blesse gravement.

| | |
|---|---|
| Type | Glace |
| Catégorie | Physique, avec contact |
| Puissance / Précision / PP | 100 / 95 % / 10 |
| Effet | S'il échoue, le lanceur perd la moitié de ses PV max |

Elle fonctionne comme Pied Voltige : la chute s'applique si l'attaque rate, si la cible se protège (Abri…) ou
si elle n'a aucun effet. Garde Magik l'évite. Sous Gravité, elle ne peut pas être utilisée.

Avec [Plumes Fêlées](https://github.com/matheo-1712/cobblemon-solstice/wiki/Talents#plumes-fêlées), chaque coup réussi coûte aussi 1/8 des PV, et un échec la moitié.

**Animation** : le geste d'Aéropique, puis l'impact de Poing Glace et le givre de Laser Glace sur la cible. Pour
donner à un modèle sa propre animation, ajouter `glacialdive` dans les `animations` de son poser.
