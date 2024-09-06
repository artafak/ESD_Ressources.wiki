## Partage Google Drive  
Vous pouvez retrouver certaines ressources, et des VM déjà configurées pour servir d'exemple, sur le dossier [Google Drive Partagé](https://drive.google.com/drive/folders/1edqdRlgekDzLBwkcqbEyXEYt6LAB6O07?usp=sharing)  


## Liens vers des références utiles

https://www.manager-go.com/gestion-de-projet/dossiers-methodes/matrice-raci  
https://attack.mitre.org/groups/G0073
https://attack.mitre.org/groups/G1003  
https://www.crowdstrike.com/blog/who-is-ember-bear  
https://www.mandiant.com/resources/insights/apt-groups  
https://clusif.fr/wp-content/uploads/2017/03/clusif-2017-deploiement-soc_vf.pdf  
https://www.enisa.europa.eu/publications/how-to-set-up-csirt-and-soc  
https://www.soc-cmm.com/  






## Problème de démarrage de l'infrastructure  
Une fois la VM d'Elastic démarrée, vérifier que les services **elasticsearch** et **kibana** sont démarrés et fonctionnels (_sudo systemctl status elasticsearch.service_ et _sudo systemctl status kibana.service_)  
Si une erreur est présente, vérifier le contenu des fichiers suivants :  
pour **Elasticsearch** => /etc/elasticsearch/elasticsearch.yml   ligne _network.host:192.168.11.30_  
pour **kibana** => /etc/kibana/kibana.yml    lignes _server.host:_ et _elasticsearch.hosts_  
**Les IP doivent correspondre à l'IP de votre VM Elastic** (_sudo ip a_)  

Utilisez **netstat -ntaulp | grep [kibana/elastic/other]** pour vérifier les ports ouverts. Par défaut :  
**Elasticsearch** Port [http] **9200** _(affiche les aggrégations de nodes reçues par ELK)_  
**Elasticsearch** Port **9300** _(utilisé pour l'échange entre les nodes et Elastic)_  
**Kibana** Port **5601**   
**logstash** Port **5044** _(listener pour Beats)_  
**APM** Port **8200**  






## Pour aller plus loin ... 
[- ELK Understand the default configuration](https://docs.bitnami.com/aws/apps/elk/get-started/understand-default-config/)  
Si Netstat n'est pas installé [-Debian Facile - Netstat diagnostic réseau](https://debian-facile.org/doc:reseau:netstat) 