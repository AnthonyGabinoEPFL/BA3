# 3.1 — Motivations, boîtes, mesure extérieure
> Poly p. 29–34 · Notes de référence reformulées · Référence suivie : Stein-Shakarchi, *Real Analysis*

## Rappel : Riemann
$f$ bornée sur $I=[a,b]$ est Riemann-intégrable ssi, pour tout $\varepsilon>0$, il existe une partition finie $\{I_j\}$ avec $\sum|I_j|(\sup_{I_j}f-\inf_{I_j}f)<\varepsilon$ (3.1). De façon équivalente, avec les sommes de Darboux, $\sup_{\mathcal B}\underline S(f,\mathcal B)=\inf_{\mathcal B}\overline S(f,\mathcal B)$.

## Trois motivations pour Lebesgue
1. **TFA** (3.2)–(3.3) : si $f$ est continue, $F(x)=\int_a^xf$ vérifie $F'=f$. Pour $f$ seulement Riemann-intégrable, l'égalité échoue en certains points (exemple : saut en $1/2$). Quelles $F$ sont des intégrales ? Riemann n'a pas de bonne réponse ; Lebesgue en a une (**continuité absolue**). La fonction de Weierstrass (continue, nulle part dérivable) n'est pas une intégrale.
2. **Fourier** : quelles suites $(f_n)$ sont des coefficients de Fourier ? Réponse élégante dans $L^2$ ↔ $\ell^2$.
3. **Limites de suites de fonctions** : la convergence uniforme préserve l'intégrabilité, mais la convergence simple non. Exemple : $f_{nm}(x)=\cos^{2n}(\pi m!x)$. Les $f_m=\lim_nf_{nm}$ sont d'intégrale nulle (3.4), mais $\lim_mf_m$ est la fonction de Dirichlet.

### Définition 3.1 (Fonction de Dirichlet)
$f=\mathbf 1_{\mathbb Q}$.

### Lemme 3.2
$\mathbf 1_{\mathbb Q}$ n'est Riemann-intégrable sur aucun intervalle compact non trivial : $\underline S=0$ et $\overline S=1$ pour toute partition.

**Idée clé :** recouvrir $\mathbb Q=\{q_m\}$ par des intervalles $I_m$ de longueur $\varepsilon/2^m$ donne une « aire totale » $\le\varepsilon$ (3.5), argument encore formel ici. La nouveauté par rapport à Riemann/Jordan est d'autoriser des **recouvrements dénombrables**.

## 3.1.1 Boîtes rectangulaires
### Définition 3.3
Boîte fermée $B=\prod[a_j,b_j]$, dégénérée autorisée. $|B|=\prod(b_j-a_j)$. Partition finie $\{B_j\}$ de $B$ : intérieurs disjoints, réunion égale à $B$.

### Proposition 3.4
Pour une partition finie, $|B|=\sum|B_j|$. Pour un recouvrement fini, $|B|\le\sum|B'_j|$ (on raffine en une partition commune).

### Lemme 3.5 (Ouverts de $\mathbb R$)
Tout ouvert de $\mathbb R$ est une réunion **dénombrable d'intervalles ouverts disjoints**, de façon canonique : composantes $I_x$ maximales, chacune contenant un rationnel.

### Lemme 3.6 (Ouverts de $\mathbb R^n$)
Tout ouvert de $\mathbb R^n$ est une réunion dénombrable de **cubes fermés presque disjoints** (intérieurs disjoints). Construction par cubes dyadiques de côté $2^{-k}$.
**Rem. 3.7 :** décomposition non unique (contrairement à $n=1$).

## 3.1.2 Mesure extérieure
### Définition 3.8 (Mesure extérieure) ★
$$m_*(E)=\inf\Big\{\sum_j|Q_j|\ :\ E\subset\bigcup_jQ_j,\ Q_j\text{ cubes fermés}\Big\}\in[0,\infty].$$
Exemple : $m_*(\mathbb Q)=0$.

### Lemme 3.9
Pour une boîte $R$, $m_*(R)=|R|$.
*Idée :* (≥) on dilate les cubes d'un facteur $1+\varepsilon$, on passe aux intérieurs, on extrait un sous-recouvrement fini (Heine-Borel) et on applique la Prop. 3.4. (≤) On recouvre $R$ par une grille de cubes de côté $\delta$ et on fait $\delta\to0$.
