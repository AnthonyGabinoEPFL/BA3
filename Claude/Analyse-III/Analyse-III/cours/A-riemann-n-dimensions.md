# Annexe A — Intégrale de Riemann en dimension $n$
> Poly p. 94–113 · Notes de référence reformulées · Référence suivie : Duistermaat-Kolk, *Multidimensional Real Analysis II* · Peu prioritaire pour l'examen (rappels d'Analyse II), sauf le changement de variables.

## A.1 Intégrabilité de Riemann
- **Déf. A.1–A.2 :** boîtes (dégénérées admises), $\operatorname{vol}(B)=\prod(b_j-a_j)$, partitions (intérieurs disjoints).
- **Prop. A.3 :** le volume est additif sur les partitions. *Idée :* d'abord un découpage selon une seule coordonnée, puis les grilles produit, puis une partition quelconque via la grille de tous les sommets.
- **Rem. A.4 :** raffinement, et existence d'un raffinement commun à deux partitions.
- **Déf. A.5 / Lemme A.6 :** sommes de Darboux $\underline S\le\overline S$. Raffiner fait monter $\underline S$ et descendre $\overline S$ ; on a toujours $\underline S(f,\mathcal B)\le\overline S(f,\mathcal B')$.
- **Déf. A.7–A.8 :** intégrales inférieure et supérieure ; $f$ est Riemann-intégrable si elles coïncident.
- **Prop. A.9 (critère) :** $f$ est intégrable ⇔ pour tout $\varepsilon>0$, il existe une partition avec $\overline S-\underline S<\varepsilon$ (A.1).
- Le résultat ne dépend pas de la boîte choisie si $f$ s'annule en dehors.
- **Déf. A.10–A.11 :** $\operatorname{supp}f=\overline{\{f\neq0\}}$ ; une fonction bornée à support compact est intégrable sur $\mathbb R^n$ si elle l'est sur une boîte contenant son support.

## A.2 Propriétés
### Théorème A.12
$\mathcal R(\mathbb R^n)$ est un espace vectoriel, stable par $|\cdot|$ et par produit, l'intégrale est monotone et linéaire.
*Idées :* raffinement commun pour la somme ; $\operatorname{osc}f_+\le\operatorname{osc}f$ ; pour $f,g\ge0$, $\operatorname{osc}(fg)\le M(\operatorname{osc}f+\operatorname{osc}g)$.

### A.2.2 Mesurabilité au sens de Jordan
- **Déf. A.13 :** $A$ borné est Jordan-mesurable si $1_A\in\mathcal R$, et $\operatorname{vol}_n(A)=\int1_A$. Il est **négligeable** si de plus ce volume est nul. $\mathcal J(\mathbb R^n)$ = compacts Jordan-mesurables.
- **Rem. A.14 :** $A$ est négligeable dès qu'il est recouvert par un nombre **fini** de boîtes de volume total $<\varepsilon$.
- (A.2) $\overline S(1_A)-\underline S(1_A)$ = volume des boîtes qui rencontrent à la fois $A$ et $A^c$.
- **Prop. A.15 ★ :** $A$ est Jordan-mesurable ⇔ $\partial A$ est négligeable.
- **Prop. A.16 :** stabilité par $\cap$, $\cup$, $\setminus$, intérieur et adhérence.

### A.2.3 Intégrale sur un ensemble
- **Déf. A.17 :** $\int_Af=\int1_Af$ quand $1_Af\in\mathcal R$.
- **Thm A.18 :** pour $K\in\mathcal J$, toute $f$ continue sur $K$ est intégrable (continuité uniforme à l'intérieur, petites boîtes autour de $\partial K$).
- **Cor. A.19 :** $C_c^0(\mathbb R^n)\subset\mathcal R(\mathbb R^n)$.

## A.3 Intégrales itérées
- **Thm A.20 :** pour $K\in\mathcal J$ et $g\le f$ continues, la région $\{x\in K,\ g(x)\le y\le f(x)\}$ est Jordan-mesurable. *Idée :* on la compare à des empilements de boîtes $B_i\times[0,\sup f]$ et $B_i\times[0,\inf f]$ ; le graphe de $g$ est négligeable.
- **Cor. A.21 :** les régions définies de proche en proche $K_j=\{a_j(\cdot)\le x_j\le b_j(\cdot)\}$ sont Jordan-mesurables.
- **Prop. A.22 (Fubini-Riemann) :** pour $f\in\mathcal R(\mathbb R^{q+p})$, $\int f=\int_{\mathbb R^q}\underline{\int}f(y,z)\,\mathrm dz\,\mathrm dy=\int_{\mathbb R^q}\overline{\int}f(y,z)\,\mathrm dz\,\mathrm dy$, avec intégrales inférieure et supérieure à l'intérieur (preuve optionnelle).
- **Cor. A.23 ★ :** pour $f\in C_c^0$, $\int f=\int(\int f\,\mathrm dz)\,\mathrm dy$, et sur $K_n$, $\int_{K_n}f=\int_{a_1}^{b_1}\int_{a_2(x_1)}^{b_2(x_1)}\cdots f\,\mathrm dx_n\cdots\mathrm dx_1$.

## A.4 Changement de variables
En dimension 1 : $\int_{\psi(I)}f=\int_If(\psi)|\psi'|$ si $\psi'\neq0$.

### Théorème A.24 ★
$\psi:V\to U$ un $C^1$-difféomorphisme entre ouverts de $\mathbb R^n$, $f\in C_c^0$ avec $\operatorname{supp}f\subset U$ :
$$\int_Uf(x)\,\mathrm dx=\int_Vf(\psi(y))\,|\det D\psi(y)|\,\mathrm dy.$$
- **Rem. A.25 :** les deux intégrandes sont dans $C_c^0$.
- **Rem. A.26 :** reste vrai pour $f$ intégrable à support compact dans $U$. Avec $f=1_K$ et $\psi=A\in O(n)$, on obtient l'**invariance du volume par transformation orthogonale**.

**Preuve (optionnelle, p. 110–113) :** récurrence sur $n$.
1. Le résultat est stable par somme $f=\sum f_j$.
2. Localement, comme $D\psi(p)$ est inversible, on peut supposer $\partial_{y_n}\psi_n(p)\neq0$. Avec $\xi(y)=(y_1,\dots,y_{n-1},\psi_n(y))$, on factorise $\psi=(\psi\circ\xi^{-1})\circ\xi$, où chaque facteur ne modifie que $n-1$ coordonnées ou une seule ; on applique l'hypothèse de récurrence et la règle de dérivation en chaîne.
3. Par compacité et partition de l'unité (Lemme A.27), on se ramène aux morceaux locaux.

### Lemme A.27 (Partition de l'unité, version boîtes)
Pour $K$ compact recouvert par des ouverts $U_1,\dots,U_N$, il existe $\psi_j\in C_c^0$, chacune à support dans un $U_{k(j)}$, avec $\sum\psi_j=1$ sur $K$.
*Construction :* une fonction plateau produit de trapèzes entre deux boîtes emboîtées $B\subset B'$, puis la même astuce qu'en 2.35 : $\psi_{j+1}=(1-\chi_1)\cdots(1-\chi_j)\chi_{j+1}$.
