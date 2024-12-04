# Situation 1
## Identification du problème
Quand un ping est effectué du client vers google, je tombe sur l'erreur : "ping: google.com: Temporary failure in name resolution".

## Collecte des symptômes
En faisant cette fois si un dig du client vers google, je me retrouve face à l'avertissement "WARNING: recursion requested but not available" M'indiquant que la récursion n'est pas disponible.

![image](https://github.com/user-attachments/assets/8087ebb8-aa63-4a54-9e66-450c3be41e12)

## Description du problème
La configuration DNS pose ici un soucis, en regardant le fichier "named.conf", je constate que le mauvais réseau a été indiqué dans le "allow-recursion".

![image](https://github.com/user-attachments/assets/c38a1d1b-cb88-4c65-a7fb-c2d0037f2739)

## Proposition de solution
Je peux simplement changer dans "named.conf" le "192.168.1.0" en "192.168.0.0" pour faire fonctionner le ping vers "www.google.com".

![image](https://github.com/user-attachments/assets/99d559a3-b436-473a-bcea-45042fe9f2a4)


# Situation 2
## Identification du problème
Quand un ping est effectué du client vers "www.google.com" tout fonctionne comme prévu.
Ce n'est pas le cas, en revanche pour le ping du client vers "www.woodytoys.lab" qui me donne comme erreur : "ping: www.woodytoys.lab: Name or service not known'

![image](https://github.com/user-attachments/assets/29ec1230-c2ce-4d4b-8fcf-66d6b90067cb)

## Collecte des symptômes
Je fais d'abord un dig depuis le client vers le SOA, il ne passe pas.

![image](https://github.com/user-attachments/assets/1711da54-f9c0-415d-834a-319ccde32d4a)

Je fais ensuite un dig depuis le client pour passer par le résolveur, ça ne va plus, le domaine n'est pas trouvé.

![image](https://github.com/user-attachments/assets/3bb1bb47-24c0-4f06-a484-af0da672b8d0)

En faisant un dig de "www.woodytoys.lab" et en regardant la trace sur wireshark, je constate que le resolveur connait bien l'adresse du SOA mais recois comme réponse que le port n'est pas accessible "(Port unreachable)".

![image](https://github.com/user-attachments/assets/e99a88ce-7665-426b-99bb-955658e17288)


## Description du problème

En allant voir "named.conf" dans le SOA, je constate une mauvaise configuration des options, en effet, le "listen-on" est mit à "127.0.0.1", ce qui fait que le SOA n'écoutera que son loopback.

![image](https://github.com/user-attachments/assets/bad52f68-9b7e-4424-81ff-9c2adb89c722)
 
## Proposition de solution

Dans le "listen-on", j'ai changé l'adresse "127.0.0.1" par "any" pour ne plus qu'il n'écoute que sur une seule adresse, je peux maintenant faire un ping depuis le client sans soucis. Le dig depuis le client fonctionne également.

![image](https://github.com/user-attachments/assets/4e05fb43-a1ce-4dae-9f77-061c2e242f25)


# Situtation 3
## Indentification du problème

Je commence par faire un ping depuis le client vers "www.google.com", tout fonctionne sans soucis.
Si j'essaie de faire un ping depuis le client vers "www.woodytoys.lab", j'obtiens l'erreur "ping: www.woodytoys.lab: Name or service not known".

![image](https://github.com/user-attachments/assets/25cb34bb-9323-4782-ae5c-56347d238ab7)

## Collecte des symptômes


Je commence par faire un dig sur le client pour le résolveur, le domaine n'est pas trouvé, 

![image](https://github.com/user-attachments/assets/18741a24-a3da-449c-9c82-b48dbb9d974b)

Le domaine est bien trouvé avec le dig sur le SOA.

![image](https://github.com/user-attachments/assets/8fed5254-50b3-4c48-b0ea-598e85186e8b)


## Description du problème

En regardant la trace de mon dig sur wireshark, je constate qu'il ne trouve pas le nom de domaine "www.woodytoys.lab"

![image](https://github.com/user-attachments/assets/93a2b68c-388a-4093-9a52-dcab68d6ce43)


En analysant le fichier "named.conf" du resolver, je vois que le resolver ne pourrait pas forwarder les requêtes vers le SOA car la configuration de sa zone ne le spécifie pas.

![image](https://github.com/user-attachments/assets/4bb87161-3285-466f-86d2-6258c415cc7f)

## Proposition de solution

Dans le fichier "named.conf", J'ai créé une nouvelle zone :

zone "woodytoys.lab" IN{
    type forward;
    forwarders{192.198.0.3};
    forward only;
};

![image](https://github.com/user-attachments/assets/4c10855a-aeeb-4f3b-91ff-9c443e42ae5a)


Et je peux ainsi faire un ping depuis le client vers "www.woodytoys.lab".

![image](https://github.com/user-attachments/assets/cc31127a-5cc9-4932-8ea6-a65d76a46a8c)

