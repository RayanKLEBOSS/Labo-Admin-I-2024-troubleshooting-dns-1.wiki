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

J'ai aussi essayer de faire la commande dig pour avoir des informations supplémentaire.

<img width="1174" height="856" alt="image" src="https://github.com/user-attachments/assets/0af62464-ba23-4463-aef4-d204e6cbb07c" />

Nous pouvons aussi verifier si le problème n'est pas le processus dns qui n'est pas allumer.

Et comme on peut le voir, named -g est bien dans cette liste donc on peut enlever ça de nos problème.
<img width="864" height="597" alt="image" src="https://github.com/user-attachments/assets/d952a94a-c35a-4ec6-8784-6f706b884215" />


# 3. Identification et description du problème

D’après tous les indices recueillis précédemment, il apparaît que le problème vient du service DNS. Celui-ci est bien activé, mais toutes les requêtes DNS échouent. Nous allons donc examiner le fichier de configuration du résolveur named.conf. Une fois à l’intérieur, on constate que le paramètre allow-recursion est incorrect car il autorise les requêtes provenant du réseau 192.168.1.0 au lieu de celles venant du réseau de l’entreprise, 192.168.0.0.
<img width="833" height="899" alt="image" src="https://github.com/user-attachments/assets/4f539ae4-212f-4ff2-abc9-9e77c3f1e2ac" />


# 4. Proposition de solution
Pour regler ce probleme, il faut juste changer l'adresse ip qui était 192.168.1.0 par la bonne adresse donc 192.168.0.0 .

<img width="801" height="577" alt="image" src="https://github.com/user-attachments/assets/ba70adb3-2e27-4b71-ab56-4a356fa75d05" />

maintenant, nous pouvons ping google.
