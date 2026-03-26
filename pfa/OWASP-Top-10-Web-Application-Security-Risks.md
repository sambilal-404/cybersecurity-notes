# OWASP TOP 10 WEB APPLICATION SECURITY RISKS :
## Broken acces control: (1er depuis 2021) (BOLA)
the user surpass the limits giving him by the app 
### Common acces control vulnerabilities :
1. Violation de principe of least privillage
where acces should only be giving to certain roles but it is giving to anyone 
2. Bypassing access control checks by modifying the url 
3. permitting editing or viewing someone else accound by providing its unique id 
4. an accessible api with missing access controll for POST , DELETE ,PUT 

## security misconfiguration :
the admin fault 
**example**: debug activer en mode production , password never changed ,port ouvert 

## software supply chain failure 
 L'attaquant attaque ce que ton code depend sur et pas ton code directement ,comme les bib python ,si ton pipline CI/CD compromis par exemple
 comme lattaque solarwinds

## cryptographique failure
  Les donnees sensible sont mal proteger , utiliser http au lieu de https , utliser des methode de chiffrement non securiser ,envoyer les donnee en clair 

## injection 
 envoyer du code malicieux au lieu des donnes ; il descend dans le classement pas parcequ'il est moin dangereux mais car les outils modernes comme
 (ORM, FRAMEWORK) le préviennent mieux automatiquement.

## insecure design
 lapplication est mal pense del depart , pas de limites sur les comptes creer ,pas de verification de lidentitie sur des choses critique ,flux qui ne devrait pas existais 

## authentification failure 
  le systeme de connexion est casser , on peux deviner des mdp ,les sessions ne s'expirent pas ,les tokens sont previsibles , il decent doucement 
a cause de la generalisation des methodes d'authentication (OAuth, JWT bien implémenté)

## software or data integrity failure 
 lapplication fait confiance a du code sans verifier son integriter , par exemple une mise a jour son verifier la signature 



# owasp top 10 APIs :
  les mecanisme dauthentification dapi sont souvent maison est donc beaucoup des failles :
  token jwt non verifier ,cle api transmis en clair , abscence de rotation de token 

 ## BROKEN OBJECT PROPERTY LEVEL AUTHORISATION: 
  DEUX PROBLEME :

1. lapi retourne trop de champ
2. mass assignemetn : tu envoie {"role","admin"} dans un formulaire et lapi laccepte 

## unstrected resources consumption
  tu peux appeler lendpoint 10000 et ruiner lentreprise 

## SSRF server side request forgery 
tu envoie un url au server , si tu envoie lurl de database ,il renvoie les donnes de database 

