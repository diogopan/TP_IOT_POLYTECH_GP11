# TP_IOT_POLYTECH_GP11
Communication project done during IoT subject at Polytech Grenoble

Ce document décrit uniquement les ajouts apportés au code de base du driver SX127x : un format de paquet avec en-tête et un mécanisme de répétition entre nœuds.

## Constantes

| Constante | Valeur | Signification |
|---|---|---|
| `MY_NODE_ADDR` | `0x0B` | Adresse de ce nœud (doit être unique sur chaque carte) |
| `BROADCAST_ADDR` | `0xFF` | Destinataire « tous les nœuds » |
| `MSG_TYPE_TEXT` | `0x10` | Type de message texte |
| `MAX_REP_IDS` / `MAX_HOP` | 5 | Nombre maximal de répétitions |
| `MAX_PAYLOAD_LEN` | 30 | Taille maximale de la charge utile, en octets |

## Format du paquet

`lora_header_t` est l'en-tête transmis (10 octets, `packed`), suivi de la charge utile.

| Octet | Champ | Description |
|---|---|---|
| 0 | `SenderID` | Adresse de la source |
| 1 | `ReceiverID` | Adresse du destinataire ou broadcast |
| 2 | `msg_type` | Type de message |
| 3 | `remaining_hops` | Nombre de répétitions encore autorisées |
| 4 à 8 | `RepID[5]` | Adresses des répéteurs, dans l'ordre (0 = vide) |
| 9 | `payload_len` | Taille de la charge utile |

`lora_packet_t` représente en mémoire un paquet reçu : l'en-tête, un tampon de 30 octets et la taille de la charge utile. Le texte n'est pas terminé par `\0`.

## `lora_packet_parse`

Convertit les octets reçus en un `lora_packet_t`. Retourne `0` si le paquet est valide et `-1` si :

- un pointeur est nul ;
- moins de 10 octets ont été reçus ;
- `remaining_hops` est supérieur à 5 ;
- `payload_len` est supérieur à 30 ou au nombre d'octets reçus après l'en-tête.

Les octets en trop après la charge utile sont ignorés.

## `lora_forward_packet`

Répète un paquet reçu :

1. refuse si `remaining_hops` vaut 0 ;
2. décrémente `remaining_hops` ;
3. inscrit `MY_NODE_ADDR` dans la case de `RepID` correspondant au saut ;
4. transmet l'en-tête et la charge utile.

Retourne `-1` s'il ne reste aucun saut ou si la radio est occupée.

## Commande `tx`

```
tx <destinataire> <message>
tx 0x0C salut
tx 0xFF "salut tout le monde"
```

Envoie un paquet texte avec 5 sauts disponibles. Les messages contenant des espaces doivent être entre guillemets. L'adresse du destinataire peut être décimale ou hexadécimale (avec `0x`).

## Réception (`NETDEV_EVENT_RX_COMPLETE`)

| Destinataire du paquet | Action |
|---|---|
| Ce nœud | Affiche les informations, le texte et `RepID` |
| Broadcast | Affiche, puis répète s'il reste des sauts |
| Autre nœud | Répète s'il reste des sauts ; sinon, abandonne le paquet |

## Comment tester

1. Flasher le code sur trois cartes, avec un `MY_NODE_ADDR` différent sur chacune.
2. Utiliser la même configuration radio partout (`setup`, canal et syncword).
3. Exécuter `listen` sur toutes les cartes.
4. Depuis une carte, envoyer un message avec `tx` à l'adresse d'une autre.

## Limites connues

- Aucune détection des doublons : un nœud peut répéter plusieurs fois le même message, y compris un message qu'il a lui-même envoyé. La limite de sauts met fin à la boucle.
- Seuls les messages texte sont décodés.
