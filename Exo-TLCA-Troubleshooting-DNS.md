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
Je fais d'abord un dig depuis le client vers le SOA et tout se passe bien

![image](https://github.com/user-attachments/assets/26ac65ee-3348-413a-b466-bf77ea0c0d7a)

Mais une fois que je fais un dig depuis le client pour passer par le résolveur, ça ne va plus, le domaine n'est pas trouvé



