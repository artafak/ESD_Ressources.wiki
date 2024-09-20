# Création d'un CTF


(en cours d'écriture...)



# Sujets intéressants

**CVE-2024-7788** Vulnérabilité permettant le contournement de politique de sécurité sur LibreOffice
> Le 17 septembre 2024, l’éditeur LibreOffice a publié une alerte de sécurité après la découverte d’une nouvelle vulnérabilité CVE-2024-7788 (CVSS v3.x : 7,8) sur ses outils. Cette faille affecterait la fonctionnalité de réparation des fichiers Zip signés et corrompus, un processus par lequel le programme tente de recomposer un document endommagé en reconstruisant sa structure. En exploitant celle-ci, un attaquant peut essayer de manipuler les signatures dudit fichier. Ce procédé permettrait en outre de contourner la vérification de signature, et pousser l’utilisateur légitime à activer des macros ou à faire confiance à du contenu malveillant en ignorant les avertissements de sécurité. Les versions du logiciel concernées par cette vulnérabilité sont comprises entre 24.2 et 24.2.5. Une version corrigée a été publiée par l’éditeur, qui appelle ses clients à procéder à la mise à jour de toute urgence.

Liens : [LibreOffice, 17/09/2024](https://www.libreoffice.org/about-us/security/advisories/CVE-2024-7788)  //  [NVD, 17/09/2024](https://nvd.nist.gov/vuln/detail/CVE-2024-7788) // [CERT-FR, 18/09/2024](https://www.cert.ssi.gouv.fr/avis/CERTFR-2024-AVI-0787/)  //  [GB Hackers, 18/04/2024](https://gbhackers.com/libreoffice-repair-mode-vulnerability/)

