# Séquence d'e-mails (Brevo)

Automatisation « Message de bienvenue » : déclenchée quand un contact rejoint la liste « Tableau de bord, inscrits » via le formulaire de la page.

| Étape | Délai | Objet | But |
|---|---|---|---|
| E-mail 1 | 1 minute après l'inscription | Votre tableau de bord, comme promis | Livrer le modèle et faire démarrer |
| E-mail 2 | 3 jours après | Vos chiffres de la semaine sont déjà quelque part | Lever le premier blocage : où trouver les chiffres |
| E-mail 3 | 4 jours plus tard (jour 7) | {{ contact.PRENOM }}, votre commerce sur 20 critères | Proposer le diagnostic gratuit, ouvrir une conversation |

Chaque e-mail est envoyé au nom de Hachem Zenati, contient l'adresse postale et un lien de désinscription.

---

## E-mail 1 : le tableau (jour 0)

**Objet :** Votre tableau de bord, comme promis
**Aperçu :** Le lien est dedans. Comptez cinq minutes pour le préparer.

> Bonjour {{ contact.PRENOM }},
>
> Merci de votre inscription. Voici votre tableau :
>
> **[Faire ma copie du tableau]**
>
> En cliquant, Google vous propose d'en faire une copie dans votre Drive. Elle est à vous, personne d'autre ne la voit.
>
> Pour démarrer :
>
> 1. Ouvrez l'onglet Objectifs et remplacez le panier moyen par le vôtre.
> 2. Lundi prochain, remplissez la première ligne de Saisie hebdo avec les chiffres de la semaine.
> 3. Regardez le Tableau de bord : il fait les calculs tout seul.
>
> La première ligne est un exemple, celle d'un café. Effacez-la quand vous saisissez la vôtre.
>
> Une question, un chiffre que vous ne trouvez pas ? Répondez simplement à cet e-mail, je lis tout.
>
> Hachem Zenati
> Marketing digital et data, Sfax

## E-mail 2 : où trouver ses chiffres (jour 3)

**Objet :** Vos chiffres de la semaine sont déjà quelque part
**Aperçu :** Google, Instagram, Facebook et WhatsApp les gardent pour vous.

> Bonjour {{ contact.PRENOM }},
>
> Le plus long dans le tableau, c'est la première fois. Après, dix minutes le lundi suffisent. Voici où chercher :
>
> **Google** : ouvrez Google Maps, touchez votre fiche, puis « Performances ». Vous y trouvez les vues, les appels et les demandes d'itinéraire.
>
> **Instagram** : sur votre profil, « Tableau de bord professionnel », puis les statistiques sur 7 jours : comptes touchés, visites du profil, clics sur le lien.
>
> **Facebook** : Meta Business Suite, rubrique « Statistiques ».
>
> **WhatsApp** : dans WhatsApp Business, comptez les nouvelles conversations de clients de la semaine.
>
> Un chiffre manque toujours, et c'est le plus important : combien de clients viennent d'internet. La seule façon de le savoir est de demander à la caisse « Comment vous nous avez connus ? » et de faire un trait sur un papier à chaque réponse Google, Instagram, Facebook ou WhatsApp.
>
> Sur les 50 commerces de Sfax que j'ai audités, seuls 10 répondent à leurs avis Google. Si vous cherchez une première action pour cette semaine, c'est celle-là : elle est gratuite et vos futurs clients la voient.
>
> Hachem

## E-mail 3 : le diagnostic gratuit (jour 7)

**Objet :** {{ contact.PRENOM }}, votre commerce sur 20 critères
**Aperçu :** Une page, gratuite, avec vos trois priorités.

> Bonjour {{ contact.PRENOM }},
>
> En décembre, j'ai passé 50 commerces de Sfax au crible sur 20 critères publics : fiche Google, Instagram, Facebook, site web et publicité. La moyenne est de 48 sur 100.
>
> Je peux faire la même chose pour votre commerce. Vous recevez une page avec :
>
> - votre score sur 100 et votre place dans votre secteur ;
> - les critères que vous remplissez déjà, et ceux qui manquent ;
> - vos trois priorités, en commençant par les gratuites.
>
> C'est gratuit et sans engagement. Répondez à cet e-mail avec le nom de votre commerce et son compte Instagram, si vous en avez un, et je vous l'envoie dans la semaine.
>
> Si votre commerce faisait partie des 50 audités, votre page est déjà prête : dites-le-moi et vous l'avez demain.
>
> Hachem Zenati

---

## Ce qu'on mesure

| Étape | Chiffre | Où le lire |
|---|---|---|
| Visites de la page | visiteurs uniques | statistiques de l'hébergeur |
| Inscriptions | inscrits ÷ visiteurs | Brevo, liste « Tableau de bord, inscrits » |
| E-mail 1 | taux de clic sur le lien de copie | rapport de l'automatisation |
| E-mails 2 et 3 | taux d'ouverture | rapport de l'automatisation |
| Diagnostics demandés | réponses à l'e-mail 3 | boîte de réception |
