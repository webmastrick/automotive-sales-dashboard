# 🚗 Automotive Sales Dashboard — Analyse Commerciale Industrie Automobile

![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=flat&logo=powerbi&logoColor=black)
![Excel](https://img.shields.io/badge/Excel-217346?style=flat&logo=microsoftexcel&logoColor=white)
![Transactions](https://img.shields.io/badge/Transactions-150-blue?style=flat)
![CA](https://img.shields.io/badge/CA%20Total-1.43M%20€-green?style=flat)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen?style=flat)

> Tableau de bord commercial complet pour un distributeur automobile — analyse des ventes, performance vendeurs, suivi des impayés, satisfaction client et rentabilité par région. 150 transactions · 9 vendeurs · 11 régions françaises · 3 catégories de produits.

---

## 📊 Dashboard Preview

![Dashboard Preview](dashboard_preview.png)

---

## 🎯 Objectif du Projet

Ce dashboard répond aux 5 questions clés d'un directeur commercial automobile :

- Quel est le chiffre d'affaires réel vs encaissé ?
- Quels vendeurs performent le mieux — en volume et en qualité client ?
- Quelles régions génèrent le plus de CA et les meilleurs scores de satisfaction ?
- Quel est le risque d'impayés sur le portefeuille ?
- Quelles sources d'acquisition client sont les plus rentables ?

---

## 🔍 Chiffres Clés

| Indicateur | Valeur |
|---|---|
| Chiffre d'affaires total HT | **1 432 694 €** |
| CA TTC | **1 719 233 €** |
| Transactions totales | **150** |
| Score satisfaction moyen | **8,1 / 10** |
| Taux de recouvrement | **77,3%** (116 payées / 150) |
| Montant impayé HT | **11 620 €** |
| Remise moyenne accordée | **3,7%** |
| Délai moyen de paiement | **~17 jours** |

---

## 📈 3 Insights Clés Révélés par les Données

### 1. Les véhicules représentent 87% du CA malgré 24% des transactions

| Catégorie | Transactions | CA HT | Part CA |
|---|---|---|---|
| Véhicule | 36 (24%) | 1 248 860 € | **87%** |
| Pièce Détachée | 71 (47%) | 167 776 € | 12% |
| Service | 43 (29%) | 16 058 € | 1% |

La stratégie de vente doit être centrée sur les véhicules — mais les pièces détachées et services assurent la fidélisation client et la régularité du flux de transactions.

### 2. La satisfaction chute dramatiquement chez les clients impayés

| Statut Paiement | Score Satisfaction moyen |
|---|---|
| Payé | **9,1 / 10** |
| En Attente | 5,8 / 10 |
| Remboursé | 4,3 / 10 |
| Impayé | **2,4 / 10** |

Les impayés ne sont pas seulement un risque financier — ils signalent une insatisfaction profonde. Un système d'alerte précoce basé sur le score de satisfaction permettrait d'anticiper les impayés avant qu'ils ne surviennent.

### 3. Laurent Dubois génère 21% du CA avec 31 transactions — mais Catherine Moreau n'a qu'1 transaction

| Vendeur | CA HT | Transactions | CA moyen/transaction |
|---|---|---|---|
| Laurent Dubois | 300 084 € | 31 | 9 680 € |
| Thomas Martin | 229 191 € | 18 | 12 733 € |
| Sophie Bernard | 213 619 € | 17 | 12 566 € |
| Jean Petit | 122 068 € | 17 | 7 181 € |
| Catherine Moreau | 2 280 € | 1 | 2 280 € |

Thomas Martin et Sophie Bernard ont le meilleur CA moyen par transaction — ils vendent mieux, pas plus. Catherine Moreau nécessite un accompagnement urgent.

---

## 🗺️ Performance par Région

| Région | CA HT | Part |
|---|---|---|
| Île-de-France | 266 531 € | 18,6% |
| Provence-Alpes-Côte d'Azur | 232 440 € | 16,2% |
| Auvergne-Rhône-Alpes | 227 290 € | 15,9% |
| Occitanie | 195 622 € | 13,7% |
| Bretagne | 125 420 € | 8,8% |

---

## 📣 Sources d'Acquisition — Toutes Équivalentes

| Source | CA HT |
|---|---|
| Web | 324 503 € |
| Appel Entrant | 323 434 € |
| Partenaire | 297 738 € |
| Réseau | 278 872 € |
| Salon Auto | 208 147 € |

Aucune source ne domine clairement — le Salon Auto est la moins performante. Insight actionnable : réduire les investissements salon et renforcer le canal Web + Appel entrant.

---

## 🛠️ Structure du Dataset

| Colonne | Description |
|---|---|
| `Transaction_ID` | Identifiant unique de transaction |
| `Date_Transaction` | Date de la vente |
| `Client_*` | Nom, secteur, région, taille du client |
| `Produit_*` | ID, nom, catégorie du produit |
| `Quantite` | Quantité vendue |
| `Prix_Unitaire_HT` | Prix unitaire hors taxe |
| `Remise_%` | Remise accordée |
| `Montant_HT / TTC` | Montants calculés |
| `Mode_Paiement` | Carte / Virement / Chèque / Prélèvement |
| `Statut_Paiement` | Payé / En Attente / Impayé / Remboursé |
| `Vendeur_Nom` | Nom du commercial |
| `Source_Acquisition` | Canal d'acquisition client |
| `Score_Satisfaction` | Note satisfaction (1–10) |
| `Nb_Relances` | Nombre de relances de paiement effectuées |

---

## 💡 Visuels Power BI Recommandés

1. **KPI Cards** — CA HT total, taux encaissement, satisfaction moyenne, montant impayé
2. **Histogramme** — CA par vendeur trié décroissant (coloré par taux satisfaction)
3. **Graphique en aires** — Évolution mensuelle du CA HT par catégorie de produit
4. **Nuage de points** — Score satisfaction (X) vs Nombre de relances (Y) par client
5. **Carte choroplèthe France** — CA par région (Power BI reconnaît les régions françaises)
6. **Matrice** — Vendeur × Mode paiement avec CA moyen
7. **Segments** — Statut paiement / Catégorie produit / Région / Source acquisition

---

## 📁 Fichiers du Dépôt

```
├── Donnees_Auto_Industrie.xlsx    # Dataset source (150 lignes, 24 colonnes)
├── industrie_automobile.pbix      # Dashboard Power BI
├── dashboard_preview.png          # Capture du dashboard
└── README.md                      # Documentation
```

---

## 🔗 Projets Connexes

| Projet | Description | Lien |
|---|---|---|
| 🌾 Food Security Dashboard | Sécurité alimentaire — Bénin 2020–2023 | [Voir →](https://github.com/webmastrick/food-security-benin-dashboard) |
| 📈 Economic Development | PIB & pauvreté — 6 pays CEDEAO | [Voir →](https://github.com/webmastrick/eco-west-africa-dashboard) |
| 🔍 Web Performance Audit | 10 sites africains vs standards Google | [Voir →](https://github.com/webmastrick/web-performance-audit-africa) |
| 📊 NGO Portfolio Tracker | Suivi portefeuille bailleur/ONG | [Voir →](https://github.com/webmastrick/ngo-portfolio-tracker) |
| 🌍 Portfolio | Tous les projets | [Voir →](https://webmastrick.github.io) |

---

## 👤 À Propos de l'Auteur

**Patrick Alloumon Gbeho**
Webmaster & Data Analyst — Cotonou, Bénin 🇧🇯

Je construis des dashboards commerciaux, des systèmes de monitoring et des sites web performants pour des organisations en Afrique de l'Ouest et à l'international.

- 🌍 Disponible pour des collaborations à distance
- 💼 Missions freelance · Consulting data · Partenariats ONG
- 🔗 [Portfolio](https://webmastrick.github.io) · [GitHub](https://github.com/webmastrick) · [LinkedIn](https://linkedin.com/in/)

---

## 📜 Licence

Ce projet est open source sous licence [MIT](./LICENSE).

---

*Built with 🌍 from Cotonou, Benin*
