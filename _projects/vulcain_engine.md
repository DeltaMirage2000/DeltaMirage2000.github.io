---
layout: page
title: Dimensionnement du moteur Vulcain
description: Étude énergétique et pré-dimensionnement du refroidissement régénératif du moteur cryogénique Vulcain (Ariane 5) sous Cantera
importance: 2
category: /ingénierie ISAE-ENSMA
related_publications: false
---

Étude complète de propulsion fusée portant sur le **moteur cryogénique Vulcain** ($\text{LOX}/\text{LH}_2$) du premier étage d'Ariane 5 : modélisation thermodynamique de la détente dans la tuyère, études paramétriques de performances (altitude, richesse, section d'éjection, couple d'ergols) et pré-dimensionnement thermique du circuit de refroidissement régénératif.

- **Contexte :** Projet Majeur AET (Aérodynamique, Énergétique et Thermique), ISAE-ENSMA Poitiers — Groupe 1b. Encadré par Thanh Tung Hoang et Vincent Rodriguez.
- **Outils & méthodes :** Python, Cantera (combustion et détente isentropique $\text{H}_2/\text{O}_2$ et $\text{CH}_4/\text{O}_2$), corrélation de Bartz, modélisation thermique par analogie électrique (résistances thermiques en parallèle).
- **Résultats clés :** Diamètre au col retrouvé à **260 mm** (contre **262 mm** sur le Vulcain 1 réel), poussée de **763 kN** au sol à **1 035 kN** dans le vide ($\text{ISP} = 439\text{ s}$), flux thermique de **40,8 MW/m²** au col, et pré-dimensionnement de la jupe en Inconel à **$N = 450$ canaux** pour un débit de refroidissement **$\dot{m}_{\text{H}_2} = 2\text{ kg/s}$**.

## 1. Contexte et enjeux du moteur Vulcain

Le Vulcain est un moteur-fusée cryogénique à usage unique et à **cycle ouvert** (générateur de gaz) fonctionnant avec le couple oxygène liquide / hydrogène liquide ($\text{LOX}/\text{LH}_2$). Sa conception repose sur deux enjeux majeurs étroitement couplés :

1. **Enjeu énergétique :** maximiser la poussée et l'impulsion spécifique ($\text{ISP}$) sur l'ensemble du profil de vol du premier étage, du décollage au niveau de la mer jusqu'au vide spatial.
2. **Enjeu thermique :** maîtriser un environnement extrême où la température des gaz dépasse **$3\,000\text{ K}$** au col — sans refroidissement actif, la paroi serait détruite en quelques secondes. L'objectif est de maintenir la température de paroi **$T_{\text{paroi}} < 750\text{ K}$** en tout point par refroidissement régénératif.

<div class="row mt-3 align-items-center">
    <div class="col-sm-8 mt-3 mt-md-0">
        <table>
            <thead>
                <tr>
                    <th>Grandeur de référence</th>
                    <th>Valeur</th>
                </tr>
            </thead>
            <tbody>
                <tr>
                    <td>Pression chambre ($P_{ch}$)</td>
                    <td><strong>100 bar</strong> ($10^7\text{ Pa}$)</td>
                </tr>
                <tr>
                    <td>Débit massique total ($\dot{D}_{tot}$)</td>
                    <td><strong>240 kg/s</strong></td>
                </tr>
                <tr>
                    <td>Rapport de mélange ($\text{RM}$)</td>
                    <td><strong>6</strong></td>
                </tr>
                <tr>
                    <td>Richesse ($\varphi = \text{RM}/\text{RM}_{st}$)</td>
                    <td><strong>1,33</strong> (mélange riche en $\text{H}_2$)</td>
                </tr>
                <tr>
                    <td>Diamètre d'éjection ($\psi_{\text{éj}}$)</td>
                    <td><strong>1,85 m</strong> ($S_{\text{éj}} = 2{,}68\text{ m}^2$)</td>
                </tr>
            </tbody>
        </table>
    </div>
    <div class="col-sm-4 mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/projects/vulcain-cycle.png" title="Architecture du cycle ouvert du moteur Vulcain" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="caption">
    Paramètres nominaux du moteur Vulcain et schéma de son cycle ouvert cryogénique ($\text{LH}_2$, $\text{LOX}$ et gaz chauds).
</div>

## 2. Étude énergétique : détente dans la tuyère et performances

### Évolution des grandeurs dans la tuyère

La détente isentropique des gaz de combustion $\text{H}_2/\text{O}_2$ a été simulée sous **Cantera** dans l'hypothèse d'un écoulement 1D homogène. Le long de la tuyère convergente-divergente, l'énergie de pression et l'énergie thermique sont converties en énergie cinétique : la pression et la température chutent tandis que la vitesse et le nombre de Mach augmentent fortement au-delà du col sonique ($M = 1$).

| Grandeur | Chambre | Au col ($M = 1$) | À l'éjection |
| :--- | :---: | :---: | :---: |
| Pression $P$ | $10^7\text{ Pa}$ (100 bar) | $5{,}65 \times 10^6\text{ Pa}$ (56 bar) | $1{,}4 \times 10^4\text{ Pa}$ (0,14 bar) |
| Température $T$ | **3 600 K** | **3 241 K** | 1 049 K |
| Vitesse $v$ | 0 m/s | 1 552 m/s | **4 158 m/s** |
| Nombre de Mach $M$ | 0 | 1,0 | **4,71** |
| Diamètre $\psi$ | — | **0,26 m** (260 mm) | 1,85 m |

Le diamètre du col issu de la simulation s'établit à **260 mm**, soit un écart inférieur à 1 % par rapport à la valeur réelle du Vulcain 1 (**262 mm**), ce qui valide la cohérence du modèle thermodynamique.

<div class="row mt-3">
    <div class="col-sm-10 mt-3 mt-md-0 mx-auto">
        {% include figure.liquid loading="eager" path="assets/img/projects/vulcain-nozzle-velocity.png" title="Profil d'écoulement dans la tuyère et vitesse en fonction de la pression" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="caption">
    À gauche : évolution qualitative de la température, de la pression et de la vitesse à travers le col sonique ($M=1$). À droite : vitesse d'écoulement simulée sous Cantera en fonction de la pression de détente.
</div>

### Performances en fonction de l'altitude

La poussée résulte de la somme du terme de quantité de mouvement et du terme de pression en sortie de tuyère :

$$
F = \dot{m}\,V_{\text{éj}} + \left(P_{\text{éj}} - P_{\text{atm}}\right)\,S_{\text{éj}}
$$

| Régime de vol | Poussée $F$ | Impulsion spécifique ($\text{ISP}$) | Comportement aérodynamique |
| :--- | :---: | :---: | :--- |
| **Au sol** ($0\text{ m}$) | **763 kN** | **324 s** | Gaz sur-détendus ($P_{\text{éj}} < P_{\text{atm}}$) : le terme de pression dégrade la poussée |
| **Altitude d'adaptation** ($16\,750\text{ m}$) | **998 kN** | **423 s** | Régime adapté ($P_{\text{éj}} = P_{\text{atm}}$) |
| **Dans le vide** ($> 40\text{ km}$) | **1 035 kN** | **439 s** | Performances maximales stabilisées |

<div class="row mt-3">
    <div class="col-sm-8 mt-3 mt-md-0 mx-auto">
        {% include figure.liquid loading="eager" path="assets/img/projects/vulcain-isp-altitude.png" title="Impulsion spécifique en fonction de l'altitude" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="caption">
    Évolution de l'impulsion spécifique en fonction de l'altitude pour un diamètre d'éjection de 1,85 m : forte progression dans les basses couches puis plateau au-delà de 40 km.
</div>

## 3. Études paramétriques et compromis de conception

### Influence de la richesse ($\varphi$) et de la section d'éjection ($A_e$)

- **Richesse ($\varphi$) :** la poussée et l'ISP atteignent un maximum autour de **$\varphi \approx 2{,}2$** ($\text{RM} \approx 3{,}63$ pour $\text{H}_2/\text{O}_2$). L'excès d'hydrogène abaisse la masse molaire moyenne des gaz de combustion, ce qui augmente la vitesse d'éjection. Au-delà de $\varphi = 2{,}2$, la diminution de l'énergie libérée par la combustion fait chuter les performances. Le fonctionnement retenu sur le Vulcain ($\text{RM} = 6$, $\varphi = 1{,}33$) traduit un **compromis performance / faisabilité** lié notamment à la faible densité de l'hydrogène liquide et au volume des réservoirs.
- **Section d'éjection ($A_e$) :** une petite tuyère offre de meilleures performances au décollage mais limite la détente dans le vide ; une grande tuyère maximise la poussée dans le vide mais pénalise fortement le vol à basse altitude et expose la tuyère à des dommages structuraux par **sur-détente** (décollement de couche limite et interactions avec des ondes de choc). La géométrie du Vulcain ($\psi = 1{,}85\text{ m}$, $S = 2{,}68\text{ m}^2$) réalise un compromis adapté à toute la trajectoire du premier étage (des architectures avancées comme les tuyères extensibles ou *aerospike* visent précisément à lever cette contrainte).

<div class="row mt-3">
    <div class="col-sm-5 mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/projects/vulcain-richness-thrust.png" title="Poussée adaptée en fonction de la richesse" class="img-fluid rounded z-depth-1" %}
    </div>
    <div class="col-sm-7 mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/projects/vulcain-nozzle-area-altitude.png" title="Évolution de la poussée en fonction de l'altitude pour différentes sections d'éjection" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="caption">
    À gauche : poussée à l'altitude d'adaptation en fonction de la richesse $\varphi$. À droite : influence de la section de sortie $A_e \in [2, 9]\text{ m}^2$ sur la poussée entre 0 et 50 km d'altitude.
</div>

### Comparaison des couples d'ergols : $\text{H}_2/\text{O}_2$ vs $\text{CH}_4/\text{O}_2$

Pour mettre en perspective les choix de propulsion des lanceurs actuels et futurs, les performances du couple $\text{H}_2/\text{O}_2$ ont été comparées à celles du couple méthane / oxygène ($\text{CH}_4/\text{O}_2$) :

- **$\text{H}_2/\text{O}_2$ :** impulsion spécifique nettement supérieure (**439 s** contre **345 s**), portée par la très faible masse molaire du dihydrogène ($2\text{ g/mol}$) et le haut pouvoir calorifique du mélange, avec un optimum nettement en mélange riche ($\varphi \approx 2{,}2$).
- **$\text{CH}_4/\text{O}_2$ :** effet de mélange riche moins marqué ($M_{\text{CH}_4} = 16\text{ g/mol}$, optimum à $\varphi \approx 1{,}5$), mais densité d'ergols supérieure permettant des **réservoirs plus compacts**, température de stockage moins contraignante que $\text{LH}_2$, combustion plus propre que le kérosène (réutilisation facilitée) et potentiel de production *in situ* sur Mars.

<div class="row mt-3">
    <div class="col-sm-11 mt-3 mt-md-0 mx-auto">
        {% include figure.liquid loading="eager" path="assets/img/projects/vulcain-h2-vs-ch4.png" title="Comparaison de l'ISP en fonction de la richesse pour H2/O2 et CH4/O2" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="caption">
    Comparaison de l'impulsion spécifique à l'altitude d'adaptation en fonction de la richesse : $\text{H}_2/\text{O}_2$ (à gauche, pic à 439 s) vs $\text{CH}_4/\text{O}_2$ (à droite, pic à 345 s).
</div>

## 4. Étude thermique et choix des matériaux

### Coefficient d'échange convectif et flux thermique au col

Le col constitue la zone thermiquement la plus critique : la masse volumique élevée et la vitesse sonique y maximisent le coefficient d'échange convectif côté gaz $h_g$, évalué par la **corrélation de Bartz** :

$$
h_g = 0{,}023\,\frac{\lambda}{D_H}\,\text{Re}^{0{,}8}\,\text{Pr}^{0{,}4}\left(\frac{D_{gC}}{R_{cc}}\right)^{0{,}1}
$$

Au col ($T_{\text{gaz}} \approx 3\,240\text{ K}$), pour maintenir la paroi en dessous de $T_{\text{paroi}} = 750\text{ K}$, le calcul donne :

- **Coefficient convectif côté gaz :** $h_g \approx \mathbf{16\,300\text{ W/(m}^2\cdot\text{K)}}$
- **Flux thermique à évacuer :** $\Phi = h_g\,(T_{\text{gaz}} - T_{\text{paroi}}) = 16\,300 \times (3\,240 - 750) = \mathbf{40{,}8\text{ MW/m}^2}$
- **Coefficient convectif requis côté $\text{H}_2$ :** $h_{\text{H}_2} \approx \mathbf{66\,744\text{ W/(m}^2\cdot\text{K)}}$

<div class="row mt-3">
    <div class="col-sm-8 mt-3 mt-md-0 mx-auto">
        {% include figure.liquid loading="eager" path="assets/img/projects/vulcain-bartz-convection.png" title="Coefficient d'échange convectif à la paroi en fonction de la section de tuyère" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="caption">
    Évolution du coefficient d'échange convectif $h_g$ le long de la tuyère en fonction de l'aire de section : pic très marqué au col ($16\,300\text{ W/(m}^2\cdot\text{K)}$) puis décroissance rapide dans le divergent.
</div>

### Sélection des matériaux de paroi

Trois matériaux candidats ont été comparés au col en évaluant la température de paroi côté hydrogène $T_{p\text{H}_2}$ nécessaire pour conduire le flux de $40{,}8\text{ MW/m}^2$ :

| Matériau | Conductivité $\lambda$ | $T_{p\text{H}_2}$ au col | Décision |
| :--- | :---: | :---: | :--- |
| **Cuivre (Cu)** | $375\text{ W/(m}\cdot\text{K)}$ | **642 K** | **Retenu au col** (zone col → nourrice) : forte conductivité, $T_{p\text{H}_2} < 750\text{ K}$ |
| **Aluminium (Al)** | $237\text{ W/(m}\cdot\text{K)}$ | 578 K | **Écarté** : perte de tenue mécanique au-dessus de $400\text{ K}$ |
| **Inconel (Ni)** | $11{,}4\text{ W/(m}\cdot\text{K)}$ | $< 0\text{ K}$ | **Trop isolant au col**, mais **retenu pour la jupe (divergent)** où le flux est réduit et où sa tenue à haute température ($700\text{ }^\circ\text{C}$) est décisive |

## 5. Pré-dimensionnement et optimisation des canaux de refroidissement

### Modélisation par analogie électrique

Pour pré-dimensionner les canaux de refroidissement régénératif de la jupe en Inconel, la paroi a été modélisée par un **circuit thermique équivalent à deux branches en parallèle** entre les gaz brûlés ($T_{\text{gaz}}$) et l'hydrogène de refroidissement ($T_{\text{H}_2} \in [35, 600]\text{ K}$), en séparant le flux thermique en deux trapèzes :

- **Chemin ailette ($T_{pGA}$) :** convection gaz ($R_{GA}$) $\rightarrow$ conduction paroi Inconel ($R_{CA}$) $\rightarrow$ résistance de l'ailette ($R_{AA}$).
- **Chemin direct ($T_{pGC}$) :** convection gaz ($R_{GC}$) $\rightarrow$ conduction paroi Inconel ($R_{CC}$) $\rightarrow$ convection $\text{H}_2$ en fond de canal ($R_{HC}$).

Les paramètres géométriques — demi-largeur de canal $a$, demi-largeur totale $L$, hauteur $H$ et épaisseur de paroi sous le canal $e$ — sont dimensionnés de manière à garantir **$T_{pGA} < 750\text{ K}$** et **$T_{pGC} < 750\text{ K}$** sur les 10 stations de calcul réparties le long de la jupe.

<div class="row mt-3 align-items-center">
    <div class="col-sm-7 mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/projects/vulcain-thermal-circuit.png" title="Circuit thermique équivalent par analogie électrique" class="img-fluid rounded z-depth-1" %}
    </div>
    <div class="col-sm-5 mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/projects/vulcain-cooling-channels.png" title="Paramètres géométriques d'une section de canal de refroidissement" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="caption">
    À gauche : circuit thermique équivalent à deux chemins parallèles sous contrainte $T_{pGA}, T_{pGC} < 750\text{ K}$. À droite : paramétrage géométrique ($a, L, H, e$) et découpage du flux thermique en deux trapèzes dans la jupe en Inconel.
</div>

### Optimisation du nombre de canaux $N$

Le choix du nombre de canaux $N$ résulte d'un compromis entre trois critères antagonistes :

1. **Minimiser le débit $\dot{m}_{\text{H}_2}$** consacré au refroidissement (ergol non propulsif sur la jupe).
2. **Minimiser la masse totale** des canaux (elle diminue quasi-linéairement avec $N$).
3. **Maintenir la faisabilité industrielle et hydraulique :** un nombre de canaux trop élevé complexifie la fabrication, augmente les risques de défaillance et accroît les pertes de charge.

Le débit $\dot{m}_{\text{H}_2}$ chute fortement entre $N = 100$ et $N = 400$, puis tend vers un plateau au-delà de $N = 600$. Le point de compromis retenu est **$N = 450$ canaux**, pour un débit de refroidissement de **$\dot{m}_{\text{H}_2} = 2\text{ kg/s}$**, tout en respectant le critère $T_{pGA}, T_{pGC} < 750\text{ K}$ sur l'ensemble des 10 points de la jupe.

<div class="row mt-3">
    <div class="col-sm-8 mt-3 mt-md-0 mx-auto">
        {% include figure.liquid loading="eager" path="assets/img/projects/vulcain-channels-optimization.png" title="Évolution du débit d'hydrogène de refroidissement en fonction du nombre de canaux" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="caption">
    Évolution du débit massique $\dot{m}_{\text{H}_2}$ requis en fonction du nombre de canaux $N$ : chute rapide jusqu'à $N = 400$, puis gain marginal au-delà de $600$ — optimum retenu à $N = 450$ ($\dot{m}_{\text{H}_2} = 2\text{ kg/s}$).
</div>

## 6. Bilan, validation et limites du modèle

Malgré les hypothèses simplificatrices propres à un pré-dimensionnement analytique et 1D, les ordres de grandeur obtenus restent remarquablement cohérents avec les caractéristiques réelles du moteur Vulcain :

- **Points validés :** diamètre au col retrouvé à moins de 1 % ($260\text{ mm}$ vs $262\text{ mm}$), coefficient convectif $h_g \approx 16\,300\text{ W/(m}^2\cdot\text{K)}$ et flux de $40{,}8\text{ MW/m}^2$ conformes aux régimes cryogéniques haute pression, pertinence qualitative du nombre de canaux ($N = 450$) et respect de la limite $T_{\text{paroi}} < 750\text{ K}$ en tous les points de la jupe.
- **Limites identifiées :** profil de température d'hydrogène $T_{\text{H}_2}$ supposé linéaire de $35\text{ K}$ à $600\text{ K}$, modèle analytique 1D des résistances thermiques (sans couplage 2D/3D complet ni prise en compte fine des pertes de charge hydrauliques), et hypothèse d'écoulement 1D homogène dans la tuyère.

## Documents

- [Diapositives de soutenance (PDF)](/assets/pdf/vulcain_presentation.pdf)

Équipe : Dorian Mandrino, Yientiabri Barthélémy Phinéhas Tindano (Groupe 1b — encadrement : Thanh Tung Hoang et Vincent Rodriguez).
