# Labo-Admin-I-2024-troubleshooting-dns-1 situation 1

- Auteur(s) : Kinet Rayan (he202467)

- Date : 26/11/25

# 1. Bug Report

le directeur de woodytoys.lab se plaint de problèmes de connexion Internet ou d'accès aux services de l'entreprise

## Pour comprendre et reproduire ce bug, nous devons utiliser la simulation sur GNS3 de la situation 1.

- accéder à la simulation de GNS3,

- nous devons lancer le service DHCP avec la commande dhcpd -d

- ensuite on lance le service dns du resolveur et du SOA avec la commande named -g

- et enfin, on fait un ping vers un nom de domaine internet (exemple: ping www.google.com)

# 2. Collecte des symptômes

## Liste des outils :

- ping --> test de connectivité

- ip a --> verifier les configuration ip de tous les hôtes

- dig --> permet de recupérer des infos DNS d'un nom de domaine.

- ps -A --> verification des processus actifs

- nano --> modifier un fichier

Pour commencer, on va regarder si les clients ont bien une addresse ip en utilisant la commande **ip a**.Après ça, on vérifie leur accès au réseau en lançant Wireshark et en faisant deux test : 
 
- ping 8.8.8.8 : ça fonctionne bien
- maintenant on ping www.google.com : ça ne fonctionne pas

j'ai aussi essayer de faire la commande dig pour avoir des informations supplémentaire.

<img width="1174" height="856" alt="image" src="https://github.com/user-attachments/assets/0af62464-ba23-4463-aef4-d204e6cbb07c" />


# 3. Identification et description du problème

Sur base de vos indices, vous devriez à présent arriver à comprendre le problème.

1.Décrivez et expliquez, sur base d'une synthèse des indices récoltés et des conclusions que vous en avez tiré, une hypothèse expliquant le bug observé. Il doit y avoir un lien clair entre les indices et l'hypothèse.

Exemple fictif et non technique :

- Mon "bug" est la disparition du chocolat de l'armoire à friandise alors qu'il y avait une tablette complète une heure plus tôt.

- J'investigue et récolte un indice : mon fils a du chocolat sur le visage

- Hypothèse : mon fils a mangé le chocolat.
Ici, le lien entre l'indice observé et l'hypothèse est assez évident.

2.Votre hypothèse devrait vous indiquer une erreur probable dans les configurations. Allez à présent vérifier dans les fichiers de configuration si elle est correcte.

# 4. Proposition de solution
Une fois le problème identifié, il faut le corriger.

- Expliquez les changements effectués pour rétablir l'état attendu du système.
- Validez votre résolution :
* donnez les commandes à utiliser pour prouver que le bug est résolu.
* montrer une preuve (screenshot) que c'est bien le cas

