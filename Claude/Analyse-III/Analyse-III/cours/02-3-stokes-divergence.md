# 2.3–2.5 — Kelvin-Stokes, potentiels en $\mathbb{R}^3$, divergence (+ optionnel physique)
> Poly p. 17–28 · Notes de référence reformulées

## 2.3.1 Surfaces, intégrales de surface et flux
### Définition 2.42 (Surface paramétrée régulière)
$U\subseteq\mathbb{R}^2$ domaine, $\varphi\in C^1(U,\mathbb{R}^3)$. $S=\varphi(U)$ est régulière si (1) $\varphi$ injective, (2) $\varphi_u\times\varphi_v\neq0$, ce qui revient à dire que $\varphi_u,\varphi_v$ sont linéairement indépendants.
**Ex. 2.43 :** $\varphi(u,v)=(u,v,0)$ (plan $xy$), $\varphi_u\times\varphi_v=e_z$.
**Rem. 2.44 :** le plan tangent $T_pS=\operatorname{span}(\varphi_u,\varphi_v)=(\varphi_u\times\varphi_v)^\perp$.

### Définition 2.45 (Intégrale de surface)
$$\iint_S f\,\mathrm d\sigma=\iint_U f\circ\varphi\ \|\varphi_u\times\varphi_v\|\,\mathrm d(u,v).$$

### Définition 2.46 / Lemme 2.47 (Reparamétrisation)
$\tilde\varphi=\varphi\circ\psi$ avec $\psi$ un $C^1$-difféomorphisme : l'intégrale est invariante.
*Idée :* $\tilde\varphi_{\tilde u}\times\tilde\varphi_{\tilde v}=(\varphi_u\times\varphi_v)\cdot\det D\psi$, puis changement de variables (p. 18).
**Rem. 2.48 :** l'indépendance vis-à-vis de *toute* paramétrisation (pas seulement celles reliées par un difféomorphisme) est démontrée en MATH-322.

### Définition 2.49 / Ex. 2.50 (Orientation)
Normale unitaire $\mathbf n$ continue sur $S$. Nécessairement $\mathbf n=\pm\dfrac{\varphi_u\times\varphi_v}{\|\varphi_u\times\varphi_v\|}$.

### Définition 2.51 (Flux)
Le flux de $\mathbf f$ à travers $(S,\mathbf n)$ est $\iint_S\mathbf f\cdot\mathbf n\,\mathrm d\sigma$. (Rem. 2.52 : indépendant de la paramétrisation, cf. MATH-322.)

### Théorème 2.53 (Kelvin-Stokes) ★
$U\subseteq\mathbb{R}^2$ domaine, $\overline U$ compact, $\partial U$ = lacet $\gamma$ simple, régulier, orienté positivement. $\varphi\in C^1(\overline U,\mathbb{R}^3)$ paramétrisation régulière de $S=\varphi(U)$, avec $\partial S=\varphi(\partial U)$ paramétré par $\varphi\circ\gamma$. Pour $\mathbf f\in C^1(V,\mathbb{R}^3)$ avec $\overline S\subseteq V$ ouvert :
$$\iint_S\operatorname{rot}\mathbf f\cdot\mathbf n\,\mathrm d\sigma=\int_{\partial S}\mathbf f\cdot\mathrm d\mathbf s,\qquad\mathbf n=\frac{\varphi_u\times\varphi_v}{\|\varphi_u\times\varphi_v\|}.$$
*Preuve (cas $\varphi\in C^2$, p. 19–21) :* on se ramène à Green-Riemann avec le champ plan $\mathbf g=(\mathbf f(\varphi)\cdot\varphi_u,\ \mathbf f(\varphi)\cdot\varphi_v)$, pour lequel $\int_{\partial S}\mathbf f\cdot\mathrm d\mathbf s=\int_{\partial U}\mathbf g\cdot\mathrm d\mathbf s$.
Les termes en $\varphi_{uv}$ se compensent et $\operatorname{rot}\mathbf g=\varphi_u^\top(D\mathbf f^\top-D\mathbf f)\varphi_v$ : seule la partie antisymétrique de $D\mathbf f$ contribue.
Identité clé (série 6, ex. 1) : $\mathbf v^\top(D\mathbf f^\top-D\mathbf f)\mathbf w=(\mathbf v\times\mathbf w)\cdot\operatorname{rot}\mathbf f$.

## 2.3.2 Potentiels scalaires en $\mathbb{R}^3$
### Théorème 2.54 ★
$U\subseteq\mathbb{R}^3$ **simplement connexe**, $\mathbf f\in C^1(U,\mathbb{R}^3)$, $\operatorname{rot}\mathbf f=0$ ⇒ $\mathbf f=\nabla g$.
*Esquisse :* (1) si $U$ est étoilé, Stokes sur des triangles donne $\int_{\partial\Delta}\mathbf f\cdot\mathrm d\mathbf s=0$, donc un potentiel ; (2) par la Prop. 2.12, il suffit d'avoir une circulation nulle sur tout lacet ; (3) même découpage par homotopie qu'au Thm 2.41. Preuve rigoureuse dans la série d'exercices.
Le cas $n\ge4$ n'est pas traité (MATH-322).

## 2.4 Théorème de la divergence (Gauss-Ostrogradski)
Il généralise l'intégration par parties (version 2D : série 3, ex. 3). Dire que $S$ est une surface $C^1$ compacte fermée revient à dire que, localement, $B_\delta(p)\cap S$ admet une paramétrisation régulière. Par le théorème des fonctions implicites, c'est localement un graphe sur $(x,y)$, $(x,z)$ ou $(y,z)$.

### Théorème 2.55 (Divergence) ★
$U\subset\mathbb{R}^3$ domaine borné de bord $S$ (surface compacte, fermée, $C^1$), $\mathbf n$ normale **sortante**, $\mathbf f\in C^1(\overline U,\mathbb{R}^3)$ :
$$\iint_S\mathbf f\cdot\mathbf n\,\mathrm d\sigma=\iiint_U\operatorname{div}\mathbf f\,\mathrm dx\,\mathrm dy\,\mathrm dz,\qquad\operatorname{div}\mathbf f=\partial_1f_1+\partial_2f_2+\partial_3f_3.$$
*Preuve (p. 22–24) :* recouvrement fini de $S$ par des ouverts $V_j$ où $S$ est un graphe (types I/II/III), plus un ouvert $V_{L+1}$ disjoint de $S$ pour couvrir $\overline U$. Partition de l'unité $\varphi_j$ ⇒ il suffit de traiter $\varphi_j\mathbf f$ (2.4). Le terme $j=L+1$ est nul des deux côtés. Pour $j\le L$, on applique le Lemme 2.56.

### Lemme 2.56 (Domaine sous un graphe)
$R=[a,b]\times[c,d]$, $h\in C^1(\overline R)$ avec $0<h\le\ell$, $V=\{(x,y)\in R,\ 0<z<h(x,y)\}$, et $\mathbf f$ à support compact dans la boîte $R\times[0,\ell]$. Alors $\iiint_V\operatorname{div}\mathbf f=\iint_{\partial V}\mathbf f\cdot\mathbf n\,\mathrm d\sigma$.
**Rem. 2.57 :** $\mathbf f=0$ sur les faces planes, donc seule la face $z=h(x,y)$ contribue.
*Calcul :* par Leibniz et le TFA, $(1)=-\iint h_xf_1(\cdot,h)$, $(2)=-\iint h_yf_2(\cdot,h)$, $(3)=\iint f_3(\cdot,h)$. Avec $\varphi(x,y)=(x,y,h)$, on a $\mathbf n\,\mathrm d\sigma=(-h_x,-h_y,1)\,\mathrm dx\,\mathrm dy$ (composante $z>0$, donc sortante), et les deux côtés coïncident.

## 2.5 Optionnel : exemples de physique
- **2.5.1 Équation de la chaleur.** Conservation de l'énergie, loi de flux $c\nabla u$ et divergence donnent $\iiint_U u_t=c\iiint_U\Delta u$ pour tout $U$, d'où $u_t=c\Delta u$.
- **2.5.2 Maxwell (vide).** $\partial_t\mathbf E=\operatorname{rot}\mathbf B$, $\partial_t\mathbf B=-\operatorname{rot}\mathbf E$, $\operatorname{div}\mathbf E=\operatorname{div}\mathbf B=0$. Avec $\operatorname{rot}\operatorname{rot}=\nabla\operatorname{div}-\Delta$ (série 5, ex. 1), on obtient l'**équation des ondes** pour $\mathbf E$ et $\mathbf B$.
- **2.5.3 Gravitation / Poisson.** $\mathbf F=-\nabla V$, $\operatorname{div}\mathbf F=-4\pi G\rho$, d'où $\Delta V=4\pi G\rho$ (2.5).

### Proposition 2.58
Pour $\rho\in C_0^\infty(\mathbb{R}^3)$, (2.5) admet une **unique** solution $V\in C^\infty$ telle que $V\to0$ à l'infini : $V=\Gamma*f$ avec $f=4\pi G\rho$ et $\Gamma(y)=-\dfrac1{4\pi\|y\|}$.

### Lemme 2.59
$V=\Gamma*f\in C^\infty(\mathbb{R}^3)$ et $V\to0$ à l'infini. *Idée :* la singularité de $\Gamma$ est intégrable ; on dérive sous l'intégrale sur $f$ ; à l'infini, $|V(x)|\le C/\|x\|$.

### Lemme 2.60 (Potentiel de Newton)
$\Delta(\Gamma*f)=f$. *Idée :* on intègre deux fois par parties (divergence) sur la couronne $B_R\setminus B_\varepsilon$. On utilise $\Delta\Gamma=0$ hors de 0 (série 5, ex. 3) ; seul le bord $\partial B_\varepsilon$ survit, avec $\mathbf n\cdot\nabla\Gamma=\dfrac1{4\pi\|y\|^2}$, ce qui donne $f(x)+o(1)$.
**Unicité :** la différence $u$ de deux solutions est harmonique et tend vers 0 à l'infini. Par la propriété de la moyenne sur les sphères, $u\equiv0$ (exercice).
