# Points d'attention réglementaires par secteur

**À jour au 14 décembre 2026.** Les dates et l'état des textes évoluent : cette liste doit être revue au moins tous les six mois par l'organisation qui l'utilise.

À utiliser seulement si le secteur est identifié (dans la fiche projet, par l'utilisateur ou clairement dans le document), ou si le document contient une fonctionnalité visée ci-dessous (paiement, IA, facturation, données personnelles).

## Règles d'usage

- Un manque réglementaire n'est un constat **que si** l'obligation concerne le périmètre du document. Un module d'affichage de catalogue n'a pas à traiter la lutte anti-blanchiment.
- Si le secteur ou le pays est déduit et non confirmé, place les constats réglementaires dans les **constats conditionnels**.
- Exception : le RGPD s'applique à toute organisation établie dans l'Union européenne. Si le document est manifestement français ou européen (langue, institutions, adresse), traite les manques RGPD comme des constats certains, pas conditionnels.
- **Textes déjà en vigueur** : un manque est un constat normal. Sévérité par défaut **Majeur** ; **Bloquant** si la fonctionnalité concernée ne peut pas être livrée conforme sans être repensée (par exemple un module de facturation qui envoie des PDF alors que la facture électronique est obligatoire), ou s'il s'agit de données de santé ou sensibles.
- **Textes adoptés mais pas encore applicables, ou en cours d'adoption** (marqués « À venir » ci-dessous) : ne les traite jamais comme un manque bloquant ou majeur. Mentionne-les dans les **constats conditionnels**, sous la forme « À anticiper : [texte], applicable à partir de [date] — [ce que la spec devrait prévoir] », et seulement si la date d'application tombe pendant la durée de vie probable du système décrit. Ils ne comptent pas dans le verdict.
- **Hors Union européenne**, cette liste ne s'applique pas telle quelle. Pour le Royaume-Uni, voir la section dédiée. Pour les autres pays (États-Unis, Canada, etc.), mentionne une obligation seulement si tu es certain qu'elle existe et qu'elle concerne le périmètre, et toujours en constat **conditionnel**. Un document rédigé en anglais n'est pas, à lui seul, un indice de pays : cherche des indices explicites (adresse, institutions, devise, lois citées).
- Cite l'obligation par son nom usuel. Ne cite pas un numéro d'article précis si tu n'es pas certain qu'il est exact et à jour.
- Cette liste est un aide-mémoire, pas un avis juridique.

## Tous secteurs (Union européenne)

- **RGPD** : base légale du traitement, finalité, durée de conservation, droits des personnes (accès, rectification, effacement), sous-traitants.
- **Accessibilité des services numériques au public (European Accessibility Act)** — en vigueur depuis le 28 juin 2025, transposé en France. Concerne notamment le e-commerce (sites et applications de vente à distance), les services bancaires aux consommateurs, les communications électroniques, l'accès aux médias audiovisuels, l'information et la billetterie du transport de voyageurs, les livres numériques. Les micro-entreprises qui fournissent des services en sont exemptées. Pour une spec d'interface dans ces secteurs : exigence d'accessibilité explicite, référentiel visé (en France, le RGAA sert de référence), critères de recette.
- **Accessibilité du secteur public** : RGAA en France pour les sites et applications publics et assimilés.
- **Intelligence artificielle (AI Act)** — si le système utilise de l'IA :
  - en vigueur : les pratiques interdites ; les obligations de transparence depuis le 2 août 2026, par exemple informer l'utilisateur qu'il interagit avec une IA (chatbot, assistant), signaler les contenus générés ou manipulés par IA ;
  - **À venir** : obligations des systèmes à haut risque, reportées par le règlement (UE) 2026/1744 (« Digital Omnibus ») au **2 décembre 2027** pour l'annexe III (notamment biométrie, emploi et recrutement, accès au crédit et notation, accès aux services essentiels) et au **2 août 2028** pour l'IA intégrée aux produits réglementés de l'annexe I.
  - Pour une spec : identifier si une fonctionnalité relève de l'IA, prévoir l'information de l'utilisateur, et pour un cas d'usage potentiellement à haut risque, prévoir supervision humaine, traçabilité et documentation.
- **Cybersécurité (NIS2)** pour les entités essentielles ou importantes. **En France, la directive n'est pas encore transposée** : la loi « Résilience » a été adoptée par l'Assemblée nationale en première lecture le 17 novembre 2026 et doit encore être finalisée, puis complétée par des décrets. À traiter comme « À venir » pour une organisation française, sauf si l'organisation a déjà engagé sa mise en conformité.

## Commerce en ligne

- **Accessibilité** : European Accessibility Act (voir « Tous secteurs »).
- **Paiement en ligne** : l'authentification forte du client (DSP2, 3-D Secure) est mise en œuvre par le prestataire de paiement et la banque émettrice, qui décident aussi des exemptions. La spec n'a pas à en décrire la technique, mais doit couvrir le parcours : redirection, échec d'authentification, paiement refusé, nouvelle tentative.
- **Vente à distance aux particuliers** : droit de rétractation (en principe 14 jours), information précontractuelle, confirmation de commande. Un manque n'est un constat que si la spec couvre la commande, le compte client ou les retours.
- **Facture** : voir « Finance, comptabilité, ERP » pour la facturation électronique entre entreprises et l'e-reporting des ventes aux particuliers.

## Finance, comptabilité, ERP (France)

- **Facturation électronique entre entreprises** — en vigueur :
  - depuis le 1er septembre 2026, toutes les entreprises assujetties à la TVA établies en France doivent pouvoir **recevoir** des factures électroniques via une plateforme agréée ;
  - depuis le 1er septembre 2026, les grandes entreprises et les ETI doivent **émettre** leurs factures au format électronique et transmettre leurs données (e-reporting) ;
  - **À venir** : émission et e-reporting obligatoires pour les PME, TPE et micro-entreprises au **1er septembre 2027**.
  - L'**e-reporting** couvre les opérations qui ne passent pas par une facture électronique entre entreprises établies en France, notamment les ventes aux particuliers et les opérations internationales. Il suit le même calendrier que l'obligation d'émission.
  - Pour une spec de facturation, d'achats ou d'ERP : format de facture électronique, plateforme agréée, statuts de cycle de vie des factures, e-reporting des opérations concernées. Un PDF envoyé par email n'est pas une facture électronique au sens de la réforme.

## Assurance

- **France** : Code des assurances ; directive sur la distribution d'assurances (DDA) avec devoir de conseil documenté ; supervision de l'ACPR ; Solvabilité II si impact sur le capital réglementaire ; DORA pour la résilience opérationnelle numérique (applicable depuis le 17 janvier 2025).
- **Suisse** : loi sur la surveillance des assurances (LSA) ; LSFin/LEFin ; nouvelle loi sur la protection des données (nLPD) ; exigences de la FINMA.
- **Belgique** : législation belge sur les assurances ; IDD ; supervision de la FSMA.

## Banque et services financiers

- **France et UE** :
  - **DSP2** (authentification forte, accès aux comptes) : toujours applicable. **À venir** : son remplacement par un règlement sur les services de paiement (PSR) et une troisième directive (DSP3), en fin de procédure d'adoption en décembre 2026, avec une application attendue au plus tôt fin 2028. Principaux changements annoncés : remboursement de certaines fraudes, vérification du nom du bénéficiaire avec l'IBAN, renforcement de l'open banking.
  - **Lutte contre le blanchiment et le financement du terrorisme (LCB-FT)** et connaissance client : règles actuelles applicables. **À venir** : le règlement européen anti-blanchiment (AMLR) s'applique directement à partir du **10 juillet 2027**.
  - Supervision de l'ACPR ; **DORA** (applicable depuis le 17 janvier 2025).
  - Accessibilité des services bancaires aux consommateurs : voir European Accessibility Act.
- **Suisse** : loi sur le blanchiment d'argent (LBA) ; LSFin/LEFin ; nLPD ; circulaires de la FINMA (identification à distance notamment).
- **International** : recommandations du GAFI ; Bâle III/IV si impact prudentiel.

## Fintech et établissements de paiement

- Agrément d'établissement de paiement ou de monnaie électronique (**À venir** : la DSP3 doit fusionner ces deux statuts).
- DSP2 et open banking (API d'accès aux comptes) ; voir PSR/DSP3 ci-dessus.
- LCB-FT et connaissance client ; voir AMLR ci-dessus.

## Santé

- Hébergement de données de santé : certification HDS en France pour l'hébergeur.
- RGPD, données de santé comme catégorie particulière (régime renforcé).
- Secret médical et règles de partage entre professionnels.
- Dispositifs médicaux : réglementation européenne si le logiciel a une finalité médicale.

## Secteur public

- RGAA (accessibilité).
- Référentiel général de sécurité (RGS) et homologation de sécurité.
- Règles de la commande publique si le document sert à une consultation.

## SaaS et éditeurs de logiciels

- RGPD : rôle de responsable de traitement ou de sous-traitant, clauses contractuelles.
- Localisation des données si les clients sont dans un secteur régulé.
- Exigences de sécurité attendues par les clients entreprises (ISO 27001, SOC 2) : à mentionner seulement si le document cible ce type de clients.

## Royaume-Uni

- **UK GDPR**, modifié par la **Data (Use and Access) Act 2025**, dont les principales modifications sont en vigueur depuis le 5 février 2026 : nouvelle base légale d'« intérêt légitime reconnu », règles assouplies sur les décisions automatisées (avec garanties), précisions sur les demandes d'accès des personnes. Une procédure de réclamation auprès de l'organisation s'applique depuis le 19 juin 2026.
- Les règles européennes (AI Act, European Accessibility Act, facturation électronique française) ne s'appliquent pas à une organisation établie uniquement au Royaume-Uni, sauf si elle vend ou fournit ses services dans l'Union européenne : dans ce cas, constat conditionnel.
