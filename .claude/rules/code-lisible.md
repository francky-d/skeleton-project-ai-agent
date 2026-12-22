# Code lisible

Cette règle s'applique à tout le code du dépôt, tests compris, quel que soit le langage. Elle va
avec `commentaires.md` : un code qui se lit de lui-même n'a pas besoin qu'on le commente. Le
découpage en modules et en contrats est dans `conception.md`.

Le code se lit comme une phrase d'anglais parlé. Un appel se comprend sans ouvrir la déclaration
de ce qu'il appelle, et la version qui se lit n'a besoin d'aucun commentaire.

## Le niveau attendu

Ne se lit pas :

```php
if ($o->status != 2 && $o->user_id == $r->user()->id && $o->created_at > now()->subDays(14)) {
    $o->status = 5;
    $o->save();
}
```

Se lit :

```php
if ($order->hasShipped() || $order->isPastCancellationDeadline()) {
    return $this->apiError->conflictResponse(__('messages.orders.cannot_be_cancelled'));
}

$order->cancel();
$order->customer->notify(new OrderCancelledNotification($order));
```

Chaque règle a un nom et un seul corps, à côté de la donnée qu'elle concerne :

```php
public function isPastCancellationDeadline(): bool
{
    return $this->created_at->lt(now()->subDays(self::CANCELLATION_WINDOW_IN_DAYS));
}
```

Et les appels s'enchaînent comme une phrase :

```php
Order::awaitingShipment()->placedBy($customer)->latest()->get();
```

Le même niveau, en TypeScript :

```ts
// Ne se lit pas
const r = list.filter((o) => o.s === 'paid' && +o.d < Date.now() - 12096e5);

// Se lit
const overdueOrders = orders.filter(isAwaitingShipment).filter(placedBefore(shippingDeadline(now)));

if (canBeCancelled(order, now)) {
  await cancelOrder(order.id);
}
```

Ce que ces exemples fixent :

- une condition métier a un nom (`hasShipped()`, `isAwaitingShipment`) : jamais une comparaison
  de statut ni un calcul de date écrits sur place ;
- un nombre qui a un sens est une constante nommée (`CANCELLATION_WINDOW_IN_DAYS`), jamais `14`
  ni `12096e5` ;
- les appels s'enchaînent comme une phrase : sujet, verbe, complément.

## Nommer

- Choisir le nom **en lisant l'appel**, pas la déclaration : `if (order.canBeCancelled())` se lit ;
  `if (check(order, 2))` ne se lit pas.
- Les fonctions sont des verbes (`registerAttendee`), les booléens et les prédicats des questions
  (`isOpen`, `hasAvailableSeats`, `canCancel`), les collections des pluriels, les comparateurs
  des `byX`.
- Nommer l'intention, pas la mécanique : `isOpenForRegistration`, pas `hasStatusTwo`.
- Pas d'abréviations : `attendee`, pas `a` ; `index`, pas `idx`. Seules tolérances : l'indice
  d'une boucle courte et les conventions du langage ou du framework.
- La longueur du nom suit la portée : plus une valeur vit longtemps et loin, plus son nom est
  explicite.
- Le vocabulaire est celui du métier, le même partout : un concept, un mot.

## Écrire

- **Une condition qui porte un sens reçoit un nom** : l'extraire dans une variable ou une
  fonction nommée plutôt que de l'expliquer par un commentaire.
- **Aucune valeur magique** : un nombre ou une chaîne qui a un sens devient une constante nommée
  ou une valeur du métier.
- **Arguments nommés** dès qu'un argument est un booléen ou un nombre littéral, ou que l'appel ne
  se lit pas seul : jamais `notify(user, true)`. Là où le langage n'en a pas, un objet, un type
  ou une constante nommée jouent ce rôle.
- **Passer la fonction nommée directement** (`filter(isAwaitingDecision)`) plutôt qu'une fonction
  anonyme qui la paraphrase ; quand elle dépend d'un contexte, une fabrique garde la phrase :
  `events.filter(startsAfter(now))`.
- **Une fonction fait une chose**, à un seul niveau de détail ; si son nom demande un « et », la
  découper.
- **Sortir tôt** plutôt qu'imbriquer : les cas refusés d'abord, le cas nominal ensuite, sans
  pyramide de conditions.
- **Les titres de tests sont des phrases** : « refuses a registration when no seat is left », pas
  « test register 2 ».

## Limites

La lisibilité vient des noms, pas d'un échafaudage : pas de mini-langage qui remplace un `if`,
pas de couche ajoutée pour le seul plaisir d'une écriture fluide, pas de nom de quarante
caractères là où le contexte suffit. Les usages idiomatiques du langage et du framework priment
sur ces règles comme sur ces exemples.

## Test

Lire la ligne à voix haute. S'il faut ouvrir une déclaration, ou écrire un commentaire, pour dire
ce qu'elle fait : renommer ou extraire d'abord.
