---
title: "La porte que j'avais rouverte, refermée : de 200 à 403"
slug: "la-porte-rouverte-refermee"
date: 2026-11-21T14:00:00+01:00
summary: "Le 13 novembre, j'avais publié une faiblesse de ma propre liste d'accès. Voici sa correction : une adresse fixe pour la supervision, une liste réduite au strict nécessaire, et un test qui passe de 200 à 403. Avec ce qui reste ouvert, écrit noir sur blanc."
tags: ["homelab", "reverse-proxy", "docker", "sécurité", "uptime-kuma"]
trace: "403"
ton: "menthe"
---

Dans [Trois sondes rouges](/journal/trois-sondes-rouges/), j'avais réparé
ma supervision en élargissant une liste d'accès : pour qu'Uptime Kuma
puisse sonder mon coffre de mots de passe et Guacamole, j'avais autorisé
**tout** le réseau Docker de mon reverse proxy. J'avais aussi écrit que ce
contournement rouvrait une porte, et que la bonne correction serait
d'autoriser Kuma seul.

C'est fait. Voici comment, et surtout comment je l'ai **prouvé**.

## Le problème, en une phrase

Sur le réseau Docker du reverse proxy (Nginx Proxy Manager, « NPM »), il
n'y a pas que Kuma : il y a aussi le conteneur du tunnel Cloudflare, la
seule porte d'entrée depuis Internet. En autorisant tout ce réseau,
j'autorisais aussi le tunnel à atteindre les services privés.

## Mesurer avant de corriger

Avant de toucher à la liste, j'ai voulu voir le problème de mes yeux. J'ai
lancé un conteneur jetable, branché sur le même réseau que le tunnel, et
demandé la page du coffre :

```bash
# Un conteneur de diagnostic, placé là où se trouve le tunnel
docker run --rm --network <réseau-du-proxy> nicolaka/netshoot \
  curl -sk -o /dev/null -w '%{http_code}\n' https://coffre.example.com
```

Réponse : **`200`**. Depuis la position du tunnel, le coffre répondait.
D'autres protections restaient en place (le conteneur du tunnel ne fait que
relayer mon portfolio, et le coffre a son propre mot de passe), mais la
liste d'accès, elle, ne servait plus à rien sur ce chemin.

## La correction : une adresse fixe, une seule règle

Docker attribue normalement une adresse au hasard dans le réseau. Impossible
d'écrire une règle précise sur une adresse qui change. J'ai donc créé un
réseau Docker dédié aux services internes, avec une plage fixée, et donné à
Kuma une **adresse fixe** dedans. Le reverse proxy a été branché sur ce même
réseau, avec les mêmes alias qu'avant, pour que les sondes ne changent pas.

```yaml
# Fichier Compose de Kuma (extrait, valeurs d'exemple)
services:
  uptimekuma:
    networks:
      default:
      zone-interne:
        ipv4_address: ADRESSE_FIXE_DE_KUMA
networks:
  zone-interne:
    external: true   # réseau créé une fois pour toutes, partagé entre piles
```

L'ordre des opérations comptait :

1. créer le réseau ;
2. y brancher le reverse proxy **sans le retirer** de son réseau d'origine ;
3. y déplacer Kuma.

Juste après l'étape 3, trois sondes sont passées au rouge, avec une
réponse `403`. C'était attendu, et plutôt rassurant : Kuma arrivait avec sa
nouvelle adresse, que la liste ne connaissait pas encore. La protection
faisait son travail. J'ai ajouté l'adresse de Kuma à la liste : retour au
vert.

## Regarder avant de supprimer

Restait à retirer la règle trop large. Mais avant de supprimer une règle
d'accès, il faut savoir **qui l'utilise**. Mon propre accès au coffre passe
par Tailscale, puis par un relais qui transmet les connexions au reverse
proxy… et ce relais les fait arriver par la passerelle du réseau Docker.
Si cette passerelle n'était couverte que par la règle large, la supprimer
m'aurait coupé de mon coffre, depuis mon téléphone comme depuis mon PC.

En relisant la liste, la passerelle avait sa propre règle, écrite à part
des semaines plus tôt. La règle large ne servait donc qu'à Kuma… et au
tunnel. Je l'ai supprimée.

{{< lecon titre="Avant de supprimer une règle, chercher qui passe par elle" >}}
Une règle trop large peut porter, sans le dire, un accès légitime. La
supprimer sans vérifier, c'est risquer de se couper soi-même, souvent au
pire moment : à distance, sans autre chemin.
{{< /lecon >}}

## La preuve : le même test, après

Même conteneur jetable, même position, même requête :

| Test | Avant | Après |
|:-----|:-----:|:-----:|
| Coffre demandé depuis la position du tunnel | `200` | **`403`** |
| Sondes de Kuma (coffre, Guacamole) | vertes | vertes |
| Coffre et Guacamole par Tailscale, téléphone en 4G | OK | OK |
| Coffre depuis le PC | OK | OK |

Le tunnel est refusé, et tout ce qui doit fonctionner fonctionne. Une
correction n'est terminée que lorsque les deux colonnes de ce genre de
tableau sont remplies.

## Ce qui reste ouvert

Je préfère l'écrire plutôt que de laisser croire que tout est fermé. Un
conteneur compromis sur ce réseau pourrait encore viser le **port publié**
du reverse proxy sur le serveur lui-même : il arriverait alors par la
passerelle, qui est autorisée. Ce chemin est plus tordu, mais il existe.

Il se fermera avec le chantier que je viens de commencer : découper le
serveur en **zones** (une zone exposée, une zone interne, une zone pour les
données), avec un pare-feu entre elles. Le réseau créé aujourd'hui pour
Kuma en est la première pièce. J'en parlerai quand le chantier sera fini,
et seulement à ce moment-là : on ne publie pas le détail d'une faiblesse
tant qu'elle n'est pas corrigée.

## Ce que j'en retiens

- **Mesurer le problème avant de le corriger**, depuis la position de
  l'attaquant : un `200` vaut mieux qu'un raisonnement.
- **Une adresse fixe permet une règle précise.** Sans elle, on finit par
  autoriser une plage entière.
- **Un rouge attendu est une bonne nouvelle** quand il prouve qu'une
  protection fonctionne.
- **Chercher qui utilise une règle avant de la supprimer.**
- **Écrire ce qui reste ouvert.** Une correction partielle documentée vaut
  mieux qu'une correction présentée comme complète.
