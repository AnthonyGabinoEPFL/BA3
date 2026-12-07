# Ch. 1 — Introduction et rappels
> Poly p. 1–4 · Notes de référence (reformulées) · Norme par défaut : $\|\cdot\| = \|\cdot\|_2$

## Plan du cours
Trois blocs : **analyse vectorielle** (ch. 2 : intégrales de chemin/surface, Green-Riemann, Kelvin-Stokes, divergence), **mesure et intégrale de Lebesgue** sur $\mathbb{R}^n$ (ch. 3), **analyse de Fourier** sur le tore (ch. 4). Annexe A : intégrale de Riemann en dimension $n$.

## 1.2.1 Normes et produit scalaire
- $\|x\|_p = \big(\sum_i |x_i|^p\big)^{1/p}$ pour $1\le p<\infty$, $\|x\|_\infty=\max_i|x_i|$.
- Toutes les normes sur $\mathbb{R}^n$ sont équivalentes : $cN_1\le N_2\le CN_1$.
- $\langle x,y\rangle=\sum x_iy_i$, Cauchy-Schwarz $|\langle x,y\rangle|\le\|x\|\|y\|$.

## 1.2.2 Topologie de $\mathbb{R}^n$
- $B(x,r)$ boule ouverte, $S(x,r)$ sphère, $\overline{B(x,r)}$ boule fermée.
- Ouvert / fermé (complémentaire ouvert) / borné. Réunions quelconques et intersections finies d'ouverts sont ouvertes (dual pour les fermés).
- Intérieur $\mathring\Omega$, frontière $\partial\Omega$ (toute boule rencontre $\Omega$ et $\Omega^c$), adhérence $\overline\Omega$.
  $\mathring\Omega\subseteq\Omega\subseteq\overline\Omega$, $\overline\Omega=\Omega\cup\partial\Omega$, $\partial\Omega=\overline\Omega\setminus\mathring\Omega$.
- Fermé $\iff$ stable par limites de suites.
- **Compacité** ($K\neq\emptyset$) : fermé borné $\iff$ séquentiellement compact $\iff$ Borel-Lebesgue (Heine-Borel).

### Définition 1.1 (Connexe)
$\Omega$ non vide est connexe s'il n'existe pas d'ouverts disjoints $U,V$ avec $\Omega\subseteq U\cup V$, $U\cap\Omega\neq\emptyset$, $V\cap\Omega\neq\emptyset$. Dans $\mathbb{R}$ : les intervalles. **Domaine** = ouvert connexe.

### Remarque 1.2
Cette définition est équivalente à la définition topologique.

### Définition 1.3 (Connexe par arcs)
Tout couple $x,y\in\Omega$ est relié par un chemin continu $\gamma:[0,1]\to\Omega$.

### Remarque 1.4
Connexe par arcs $\Rightarrow$ connexe (réciproque fausse en général), **équivalent si $\Omega$ ouvert** ; dans un domaine, deux points sont même reliés par un chemin $C^\infty([0,1],\Omega)$.

Image continue d'un compact / connexe / connexe par arcs : même propriété.
