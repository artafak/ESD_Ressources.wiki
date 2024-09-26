   

## Liens intéressants    

**[LFI-With-PHPInfo-Assistance](https://github.com/artafak/ESD_Ressources/blob/main/R%C3%A9alisation%20des%20annexes/Annexe%201%20-%20Pentest/LFI-With-PHPInfo-Assistance.pdf)** _de INSOMNIA (Brett Moore) - document de recherche_   
**[How to compromise web server upload files check for privilege escalation](https://null-byte.wonderhowto.com/how-to/compromise-web-server-upload-files-check-for-privilege-escalation-part-1-0194853/)**      
**[Upload a webshell with SQLmap](https://cybernetgen.com/upload-web-shell-with-sqlmap/)**     
**[Upload a Weevely webshell on website](https://www.hackercoolmagazine.com/upload-shell-to-hack-a-website-part3-weevely/)**     
**[msfvenom reverse shell payload cheatsheet](https://infinitelogins.com/2020/01/25/msfvenom-reverse-shell-payload-cheatsheet/)**      

   

## Exemple de commandes pouvant être utiles     
`nmap -sV -sT X.X.X.X`  scan rapide avec Nmap   
`dirb http://monsite.fr /usr/share/dirb/wordlists/common.txt`   exemple de commande pour Dirb   
`python3 -m http.server 80` démarrer un serveur http python en local    
`crackmapexec smb -u UTILISATEUR -p MOTDEPASSE -d DOMAINE X.X.X.0/24`  Utilisation de crackmapexec _(rajouter `-x` pour exécuter une commande particulière)_   
`smbclient -U DOMAINE/UTILISATEUR -L IPCIBLE`   smbclient   