# 3.7 — L'espace $L^1(\mathbb R^n)$
> Poly p. 66–71 · Notes de référence reformulées

## 3.7.1 Définition et propriétés
### Définition 3.75
$f=u+iv$ (complexe) est intégrable si $u$ et $v$ le sont. On pose $\|f\|_{L^1}=\int|f|$. C'est seulement une semi-norme : $\|f\|_{L^1}=0$ implique seulement $f=0$ **p.p.**

### Proposition 3.76
$L^1(\mathbb R^n)$ = classes d'équivalence des fonctions intégrables pour l'égalité p.p. C'est un espace **normé** (opérations et norme bien définies sur les classes ; inégalité triangulaire ; $\int|f|=0\iff f=0$ p.p.). En pratique, on manipule directement les fonctions.

### Théorème 3.77 (Riesz-Fischer, complétude de $L^1$) ★
$L^1(\mathbb R^n)$ est **complet**, donc un espace de Banach.
*Preuve (p. 67–68) :*
1. Une suite de Cauchy peut ne converger en **aucun** point. On extrait donc une sous-suite rapide avec $\|f_{n_{k+1}}-f_{n_k}\|<2^{-k}$.
2. $g=|f_{n_1}|+\sum_l|f_{n_{l+1}}-f_{n_l}|$ est intégrable (convergence monotone), donc finie p.p. La série télescopique converge alors p.p. vers une fonction $f$.
3. Comme $|f_{n_j}|\le g$, la convergence dominée donne $f_{n_j}\to f$ dans $L^1$.
4. Une suite de Cauchy qui a une sous-suite convergente converge entièrement.
**À retenir :** toute suite convergente dans $L^1$ admet une sous-suite qui converge **p.p.**

## 3.7.2 Sous-espaces denses
### Proposition 3.78 ★
Sont **denses** dans $L^1(\mathbb R^n)$ :
1. les fonctions simples (via 3.49 et la convergence monotone) ;
2. les combinaisons linéaires d'indicatrices de **boîtes** (on approche $\chi_E$ par une réunion finie de cubes à $\varepsilon$ près, puis par des boîtes disjointes) ;
3. $C_c^0(\mathbb R^n)$ (en dimension 1, on remplace $\chi_{[a,b]}$ par un trapèze, d'erreur $\varepsilon$ ; en dimension $n$, on prend un produit de trapèzes).

## 3.7.3 Invariance et continuité
### Théorème 3.79 (Invariance par isométrie)
Pour une isométrie $T$ de $\mathbb R^n$ et $\phi_T(x)=\phi(Tx)$ : $\phi$ intégrable ⇒ $\phi_T$ intégrable, et $\int\phi_T=\int\phi$. Donc $T$ induit une isométrie de $L^1$.
*Idée :* le résultat est vrai pour $C_c^0$ (Riemann, $T$ = orthogonale + translation). On passe aux fonctions bornées à support compact par densité, sous-suite p.p. et convergence bornée, puis au cas général par troncature et convergence monotone.

### Proposition 3.80 (Continuité des translations dans $L^1$) ★
$\lim_{h\to0}\|f(\cdot+h)-f\|_{L^1}=0$.
*Idée :* on approche $f$ par $g\in C_c^0$ (uniformément continue), puis argument en $\varepsilon/3$.
