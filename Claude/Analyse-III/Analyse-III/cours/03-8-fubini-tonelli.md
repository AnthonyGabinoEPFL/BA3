# 3.8 — Fubini et Tonelli
> Poly p. 71–76 · Notes de référence reformulées · Notation : $\mathbb R^n=\mathbb R^{n_1}\times\mathbb R^{n_2}$, $f_{x_1}(x_2)=f(x_1,x_2)$

**Pourquoi ce n'est pas évident :** pour $f=\chi_{\mathcal N\times\mathcal E}$ avec $\mathcal N$ de Vitali et $m(\mathcal E)=0$, on a $f=0$ p.p. sur $\mathbb R^2$, mais les tranches $f_{x_2}$ sont non mesurables pour $x_2\in\mathcal E$. D'où les énoncés « pour presque tout $x_1$ ».

## 3.8.1 Fubini
### Théorème 3.81 (Fubini) ★★
Pour $f$ **intégrable** sur $\mathbb R^{n_1+n_2}$ :
1. pour presque tout $x_1$, $f_{x_1}$ est intégrable sur $\mathbb R^{n_2}$ ;
2. $x_1\mapsto\int f_{x_1}(x_2)\,\mathrm dx_2$ est intégrable sur $\mathbb R^{n_1}$ (valeur arbitraire sur l'ensemble négligeable restant) ;
3. $\displaystyle\int_{\mathbb R^n}f=\int_{\mathbb R^{n_1}}\Big(\int_{\mathbb R^{n_2}}f(x_1,x_2)\,\mathrm dx_2\Big)\mathrm dx_1$ ;
4. même chose en échangeant $x_1$ et $x_2$.

### Lemme 3.82
Les conclusions de Fubini sont stables par **combinaison linéaire finie** (on réunit les ensembles exceptionnels).

### Lemme 3.83
Elles sont stables par **limite monotone** $f_k\uparrow f$ ou $f_k\downarrow f$ avec $f$ intégrable (convergence monotone appliquée deux fois, puis 3.65(4) pour la finitude p.p.).

### Preuve de Fubini par étapes (p. 73–75)
1. $\chi$ d'un cube ouvert $\mathring Q_1\times\mathring Q_2$ : calcul direct, $|Q_1||Q_2|$.
2. $\chi_E$ avec $E\subset\partial Q$ : les deux côtés sont nuls (exercice).
3. $\chi_U$ avec $U$ ouvert de mesure finie : décomposition en cubes (Lemme 3.6), puis 3.82 et 3.83.
4. $\chi_E$ avec $E$ de type $G_\delta$ et de mesure finie : limite décroissante (3.83).
5. $\chi_E$ avec $m(E)=0$ : on inclut $E$ dans un $G_\delta$ négligeable (exercice).
6. $\chi_E$ avec $E$ mesurable de mesure finie : $\chi_E=\chi_{G_\delta}-\chi_{\text{négligeable}}$.
7. $f$ intégrable quelconque : fonctions simples (3.47) puis 3.82 et 3.83.

## 3.8.2 Tonelli
### Théorème 3.84 (Tonelli) ★★
Pour $f\ge0$ **mesurable**, sans hypothèse d'intégrabilité :
1. $f_{x_1}$ est mesurable pour presque tout $x_1$ ;
2. $x_1\mapsto\int f_{x_1}$ est mesurable ;
3. $\int f=\int\big(\int f_{x_1}\big)\mathrm dx_1$, **les deux côtés pouvant valoir $+\infty$**.
*Preuve :* troncatures $f_k=\chi_{|x|<k}\min(f,k)$, qui sont intégrables ; on applique Fubini à chacune, puis la convergence monotone trois fois.
**Usage typique :** pour montrer que $f$ est intégrable, on applique Tonelli à $|f|$ (intégrales itérées finies), puis Fubini.

## 3.8.3 Application : $L^1$ est une algèbre pour la convolution
### Proposition 3.85 ★
Pour $f,g\in L^1(\mathbb R^n)$ :
- $y\mapsto f(x-y)g(y)$ est intégrable pour presque tout $x$ ;
- $f*g(x)=\int f(x-y)g(y)\,\mathrm dy$ est intégrable ;
- $\int f*g=\int f\cdot\int g$ et $\|f*g\|_1\le\|f\|_1\|g\|_1$.
*Preuve :* $(x,y)\mapsto f(x-y)g(y)$ est mesurable. Tonelli donne $\iint|f(x-y)||g(y)|=\|f\|_1\|g\|_1<\infty$ (invariance par translation), puis Fubini conclut.
