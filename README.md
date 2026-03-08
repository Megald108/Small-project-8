# Small-project-8

algorithme estimation depense 

variable 
  
  var distance : reel
  var dépense : reel
  var PPL : entier
debut
  
  écrire ("Combien de Km voulez vous parcourir ?");
  lire (distance);
  
  écrire ("Prix Litre de Gasoil");
  lire (PPL);
  
  dépense <- distance * 1.8 * PPL
  
  afficher ("Votre dépense est estimé à ", dépense," Ariary");
  
fin
