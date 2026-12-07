# 4.2 — Approximations de l'identité, Fejér, théorie $L^2(\mathbb T)$
> Poly p. 88–93 · Notes de référence reformulées

## 4.2.1 Approximations de l'identité
### Définition 4.7 ★
Une famille $\{\phi_N\}\subset L^1(\mathbb T)$ réelle est une **approximation de l'identité** si :
1. $\int_0^1\phi_N=1$ (normalisation) ;
2. $\sup_N\|\phi_N\|_{L^1}<\infty$ (borne uniforme) ;
3. pour tout $\delta>0$, $\int_{\delta\le|x|\le1/2}|\phi_N|\to0$ (la masse se concentre en 0).
⚠ **Le noyau de Dirichlet n'en est pas une** : la propriété 2 échoue, $\|D_N\|_1\to\infty$ (exercice).

### Proposition 4.8 ★
Pour une approximation de l'identité :
1. $f\in C^0(\mathbb T)$ ⇒ $\|\phi_N*f-f\|_{L^\infty}\to0$ (convergence uniforme) ;
2. $f\in L^p$, $p\in\{1,2\}$ ⇒ $\|\phi_N*f-f\|_{L^p}\to0$.
*Preuve de (1) :* on écrit $\phi_N*f-f=\int\phi_N(y)[f(x-y)-f(x)]\,\mathrm dy$ et on coupe en $|y|<\delta$ (continuité uniforme de $f$ et propriété 2) et $|y|\ge\delta$ (borne $2\|f\|_\infty$ et propriété 3).
*Preuve de (2) :* on approche $f$ par $g\in C^0$ (densité), on applique (1) à $g$ avec $\|h\|_{L^1(\mathbb T)}\le\|h\|_{L^\infty}$, et on contrôle $\|\phi_N*(f-g)\|_1\le\|\phi_N\|_1\|f-g\|_1$ (variante de 3.85).

## 4.2.2 Noyau de Fejér
### Définition 4.9 (Moyennes de Cesàro)
$\sigma_Nf=\frac1N\sum_{n=0}^{N-1}S_nf=K_N*f$, avec
$$K_N(x)=\sum_{|n|\le N-1}\Big(1-\frac{|n|}N\Big)e^{2\pi inx}\quad(4.3).$$
Par exemple $K_1=1$, $K_2=\frac12(e^{i\pi x}+e^{-i\pi x})^2$ : ce sont des carrés, donc $K_N\ge0$, contrairement à $D_N$.

### Lemme 4.10
$K_N(x)=\dfrac1N\Big(\dfrac{\sin\pi Nx}{\sin\pi x}\Big)^2$ (exercice).

### Proposition 4.11 (Fejér) ★
$\{K_N\}$ est une approximation de l'identité. Donc $K_N*f\to f$ **uniformément** pour $f\in C^0(\mathbb T)$, et dans $L^p$ pour $p=1,2$.
*Vérification :* (1) se lit sur (4.3) ; (2) $K_N\ge0$ donne $\|K_N\|_1=1$ ; (3) pour $\delta\le|x|\le\frac12$, $K_N\le\dfrac1{N\sin^2(\pi\delta)}\to0$.

### Corollaire 4.12 ★
Les polynômes trigonométriques sont **denses** dans $L^p(\mathbb T)$, $p=1,2$ (et dans $C^0$ pour la norme uniforme).

## Théorie $L^2$
### Théorème 4.13 ★★
Pour $f\in L^2(\mathbb T)$ : $\|S_Nf-f\|_{L^2}\to0$. L'application $f\mapsto\hat f$ est un **isomorphisme d'espaces de Hilbert** $L^2(\mathbb T)\to\ell^2(\mathbb Z)$, avec $\langle c,d\rangle=\sum c_n\overline{d_n}$.
*Preuve :* l'orthonormalité (4.1) et la densité (4.12) permettent d'appliquer la Prop. 3.96 : convergence et $\|f\|^2=\|\hat f\|_{\ell^2}^2$. L'identité de **polarisation** donne $\langle f,g\rangle=\sum\hat f(n)\overline{\hat g(n)}$. **Surjectivité :** pour $c\in\ell^2$, les sommes $\sum_{|n|\le k}c_ne^{2\pi inx}$ forment une suite de Cauchy dans $L^2$, dont la limite $g$ vérifie $\hat g=c$.
**Contraste avec $L^1$ :** on n'y a pas de description de l'image ; on sait seulement que $\hat f\in\ell_0^\infty$, et toutes les suites de $\ell_0^\infty$ ne sont pas atteintes.

**Relation de Parseval :** $\|f\|_{L^2(\mathbb T)}^2=\sum_n|\hat f(n)|^2$.

### Théorème 4.14 (Euler, problème de Bâle)
$\sum_{n\ge1}\frac1{n^2}=\frac{\pi^2}6$.
*Preuve :* $f(x)=x$ sur $\mathbb T$ (dans $L^2$, mais pas continue sur le tore). On calcule $\hat f(0)=\frac12$ et $\hat f(n)=-\frac1{2\pi in}$ par parties. Parseval donne $\frac14+\sum_{n\neq0}\frac1{4\pi^2n^2}=\int_0^1x^2=\frac13$.

## 4.2.3 Régularité et décroissance des coefficients
### Proposition 4.15 ★
$f\in C^l(\mathbb T)$ ⇒ $\widehat{\partial^lf}(n)=(2\pi in)^l\hat f(n)$, donc $|\hat f(n)|\le C_l|n|^{-l}$ avec $C_l=(2\pi)^{-l}\|\partial^lf\|_1$ (on intègre $l$ fois par parties, puis on utilise 4.3).
**Idée clé pour les EDP :** la transformée de Fourier change la dérivation en multiplication par $2\pi in$. C'était la motivation de Fourier pour l'équation de la chaleur.

> Le poly s'arrête ici pour le ch. 4 (version du 26/11/2026) : la transformée de Fourier sur $\mathbb R^n$, Plancherel et les EDP annoncés en introduction n'y sont pas encore rédigés.
