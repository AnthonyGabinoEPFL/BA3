# 3.9 — $L^2(\mathbb R^n)$ et géométrie des espaces de Hilbert
> Poly p. 76–81 · Notes de référence reformulées · Corps de base : $\mathbb C$

## 3.9.1 Définition et propriétés
### Définition 3.86
$\mathcal L^2$ = fonctions mesurables $f:\mathbb R^n\to\mathbb C$ avec $\int|f|^2<\infty$, et $L^2=\mathcal L^2/\!\sim$ (égalité p.p.).

### Lemme 3.87
$L^2$ est un $\mathbb C$-espace vectoriel, car $|\alpha f+\beta g|^2\le2(|\alpha|^2|f|^2+|\beta|^2|g|^2)$.
Comme $|f\bar g|\le\frac12(|f|^2+|g|^2)$, on a $f\bar g\in L^1$.

### Définition 3.88 / Lemme 3.89
$\langle f,g\rangle=\int f\bar g$ est une forme sesquilinéaire (antilinéaire à droite), **hermitienne définie positive**.

### Proposition 3.90 (Cauchy-Schwarz)
$|\langle f,g\rangle|\le\|f\|\|g\|$. *Idée :* développer $\langle f-\alpha g,f-\alpha g\rangle\ge0$ avec $\alpha=\langle f,g\rangle/\|g\|^2$.

### Corollaires 3.91–3.92
$\|f\|=\sqrt{\langle f,f\rangle}$ est une norme (l'inégalité triangulaire vient de C-S). Donc $\|f\|_{L^2}=(\int|f|^2)^{1/2}$ fait de $L^2$ un espace normé.

### Théorème 3.93 ★
$(L^2(\mathbb R^n),\langle\cdot,\cdot\rangle)$ est un **espace de Hilbert** (complet).
*Preuve :* même schéma que pour $L^1$ (3.77). Sous-suite rapide en norme $L^2$, $g=|f_{n_1}|+\sum|f_{n_{l+1}}-f_{n_l}|\in L^2$ par convergence monotone, donc convergence p.p. ; **Fatou** donne $\|f-f_{n_k}\|_2^2\le2^{-2k}$.

## 3.9.2 Géométrie hilbertienne ($\mathcal H$ abstrait)
### Proposition 3.94 (Projection orthogonale) ★
$V\subset\mathcal H$ sous-espace **fermé**, $v\in\mathcal H$. Il existe un unique $w_*\in V$ qui minimise $\|v-w\|$ sur $V$, et il est caractérisé par $\langle v-w_*,w\rangle=0$ pour tout $w\in V$. On note $w_*=\Pi_V(v)$.
*Preuve (p. 79) :* existence par l'**identité du parallélogramme**, qui rend toute suite minimisante de Cauchy ; on conclut par fermeture de $V$. Orthogonalité : sinon, perturber $w_*$ par $\varepsilon e^{i\alpha}w$ ferait diminuer la distance. Unicité : exercice.
**Conséquence (3.11) :** $\|v\|^2=\|v-w_*\|^2+\|w_*\|^2$ (Pythagore).

### Définition 3.95 (Système orthonormé, série de Fourier abstraite)
$\{w_n\}$ au plus dénombrable avec $\langle w_n,w_m\rangle=\delta_{nm}$. Coefficients $c_j=\langle v,w_j\rangle$, série formelle $\sum c_jw_j$.

### Proposition 3.96 (Bessel, Parseval) ★★
- **Bessel :** $\sum|c_j|^2\le\|v\|^2$, et la série $\sum c_jw_j$ **converge** dans $\mathcal H$ (les sommes partielles sont de Cauchy).
- Si $\operatorname{span}\{w_n\}$ est **dense**, alors $\sum c_jw_j=v$ et $\|v\|^2=\sum|c_j|^2$ (**Parseval**).
*Idée :* $\|v-\sum_{j\le k}c_jw_j\|^2=\|v\|^2-\sum_{j\le k}|c_j|^2$. La somme tronquée est exactement $\Pi_{V_k}(v)$, et densité veut dire $\operatorname{dist}(v,V_k)\to0$.

### Remarque 3.97
En général, $\sum c_jw_j=\Pi_V(v)$ avec $V=\overline{\operatorname{span}\{w_n\}}$.
