# 4.1 — Séries de Fourier : introduction, Riemann-Lebesgue, Dirichlet
> Poly p. 82–87 · Notes de référence reformulées · Tore $\mathbb T=[0,1]/(0\sim1)$, $\langle f,g\rangle=\int_0^1f\bar g$

## 4.1.1 Introduction (heuristique)
Analogie avec l'algèbre linéaire : un opérateur hermitien sur $\mathbb C^n$ admet une base orthonormée de vecteurs propres. On l'applique à $T=\partial_{xx}$ sur $V$ = fonctions $C^\infty$ périodiques. Deux intégrations par parties donnent $\langle Tf,g\rangle=\langle f,Tg\rangle$.
Les vecteurs propres $e^{\alpha x}$ ne sont périodiques que pour $\alpha=2\pi in$, d'où les fonctions propres $e^{2\pi inx}$, $n\in\mathbb Z$, de valeurs propres $-4\pi^2n^2$ (spectre périodique de $\partial_{xx}$). Rappels : $e^z$ par sa série entière, Euler $e^{ix}=\cos x+i\sin x$.

### Lemme 4.1
$\{e^{2\pi inx}\}_{n\in\mathbb Z}$ est **orthonormé**, car $\int_0^1e^{\alpha x}=(e^\alpha-1)/\alpha$ pour $\alpha\neq0$.

## 4.1.2 Définition
$L^2([0,1])$ = fonctions de $L^2(\mathbb R)$ à support dans $[0,1]$. Les coefficients ont un sens dès que $f\in L^1$.

### Définition 4.2 ★
Pour $f\in L^1(\mathbb T)$ : $\hat f(n)=\int_0^1f(x)e^{-2\pi inx}\,\mathrm dx$ et $Sf(x)=\sum_{n\in\mathbb Z}\hat f(n)e^{2\pi inx}$ (série **formelle**).
Les deux questions centrales sont : en quel sens $Sf$ converge-t-elle, et vers quoi ?

### Proposition 4.3 (Riemann-Lebesgue) ★
Pour $f\in L^1(\mathbb T)$ : $\sup_n|\hat f(n)|\le\|f\|_{L^1}$ (4.1) et $\hat f(n)\to0$ quand $|n|\to\infty$. Autrement dit, $\hat f\in\ell_0^\infty$.
*Preuve :* par densité, on approche $f$ à $\varepsilon/2$ près par $g\in C^1(\mathbb T)$. Une intégration par parties donne $|\hat g(n)|\le\|g'\|_1/(2\pi|n|)$, puis on combine avec (4.1).

## 4.1.3 Sommes partielles, noyau de Dirichlet
### Définition 4.4
$S_Nf=\sum_{|n|\le N}\hat f(n)e^{2\pi inx}$, qui est un **polynôme trigonométrique**.
**Question centrale :** $S_Nf\to f$ en quel sens ?
- **Kolmogorov (1923) :** il existe $f\in L^1$ pour laquelle $S_Nf$ diverge presque partout.
- **Carleson (1966) :** pour $f\in L^2$, $S_Nf\to f$ p.p. (très difficile ; inconnu avant lui même pour $f$ continue).

**Noyau de Dirichlet :** par la somme géométrique, $S_Nf=D_N*f$ avec
$$D_N(x)=\sum_{|n|\le N}e^{2\pi inx}=\frac{\sin((2N+1)\pi x)}{\sin(\pi x)},\qquad D_N(0)=2N+1,\qquad\int_0^1D_N=1\ \ (4.2).$$

### Théorème 4.5 (Convergence ponctuelle, $f\in C^1$) ★
$f\in C^1(\mathbb T)$ ⇒ $S_Nf(x)\to f(x)$ **pour tout** $x$.
*Preuve :* on écrit $D_N*f-f=\int D_N(x-y)[f(y)-f(x)]\,\mathrm dy$ grâce à la normalisation. Le quotient $g_x(y)=\dfrac{f(y)-f(x)}{\sin\pi(y-x)}$ se prolonge continûment en $y=x$ (car $f\in C^1$). En développant le sinus en exponentielles, on obtient deux coefficients de Fourier de $g_x$, qui tendent vers 0 par Riemann-Lebesgue.

### Remarque 4.6
- Il suffit que $f$ soit **Hölder** $C^{0,\alpha}$ avec $\alpha>0$.
- C'est **faux** pour $f$ seulement continue : pour tout $E$ de mesure nulle, il existe $f\in C^0$ dont la série diverge sur $E$. Remède : les moyennes de Fejér (§4.2).
