Pour setup le VPN il faut : 
1. Acheter un certificat électronique RGS** (i.e [Chambersign](https://www.chambersign.fr/audacio-identite-rgs-26/) mais il existe [d'autres fournisseurs](https://www.entreprises.gouv.fr/files/files/directions_services/biens-double-usage/Liste-PSCe.pdf))
2. Demander la [création d'un compte SI](https://portail-support.din.developpement-durable.gouv.fr/projects/si_admin_utilisateurs/issues/new?template_id=227)
3. Configurer son poste en suivant la [documentation](https://portail-support.din.developpement-durable.gouv.fr/projects/si_admin_utilisateurs/documentation/ipsec_ecureuil) pour utiliser le VPN


----

Quelques commandes :

- Lancer le VPN
```
sudo systemctl restart strongswan 
sudo swanctl --load-creds
sudo swanctl --initiate --child ecureuil_child
```

Alias dans .bashrc :
```
alias vpn='sudo systemctl restart strongswan && sudo swanctl --load-creds && sudo swanctl --initiate --child ecureuil_child'
alias novpn='sudo systemctl stop strongswan'
```
- vérifier que la carte est bien intégrée :
```
pkcs11-tool  --module /usr/lib/in_p11/libidop11.so -O --slot 0
```