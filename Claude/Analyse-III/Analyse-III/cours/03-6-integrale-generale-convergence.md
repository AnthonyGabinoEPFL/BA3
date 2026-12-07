# 3.6 — Intégrale de Lebesgue générale et théorèmes de convergence
> Poly p. 61–66 · Notes de référence reformulées

## 3.6.1 Fonctions positives
### Définition 3.64 ★
Pour $f\ge0$ mesurable :
$$\int f:=\sup\Big\{\int g\ :\ 0\le g\le f,\ g\text{ bornée, mesurable, à support de mesure finie}\Big\}\in[0,\infty].$$
C'est cohérent avec §3.5. $f$ est **intégrable** si $\int f<\infty$.

### Proposition 3.65
1. $\int(af+bg)=a\int f+b\int g$ pour $a,b\ge0$.
   *Idée pour $\ge$ :* toute fonction $\zeta\le f+g$ se découpe en $\phi=\min(f,\zeta)$ et $\psi=\zeta-\phi\le g$.
2. Les analogues de (2), (3), (5) de 3.60 restent vrais.
3. $0\le f\le g$ avec $g$ intégrable ⇒ $f$ intégrable.
4. $f$ intégrable ⇒ $f<\infty$ p.p. (sinon $\int f\ge k\,m(E)$ pour tout $k$).
5. $\int f=0$ ⇒ $f=0$ p.p.

## 3.6.2 Théorèmes de convergence (fonctions positives)
### Théorème 3.66 (Lemme de Fatou) ★
$f_k\ge0$ mesurables, $f_k\to f$ (p.p.) ⇒ $\displaystyle\int f\le\liminf\int f_k$.
*Preuve :* pour $g\le f$ admissible, on pose $\phi_k=\min(g,f_k)$. Par la convergence bornée, $\int\phi_k\to\int g$, et $\int\phi_k\le\int f_k$ ; on prend ensuite le sup sur $g$.
**Rem. 3.67 :** la positivité est essentielle.

### Corollaire 3.68
$0\le f_k\le f$ et $f_k\to f$ ⇒ $\int f_k\to\int f$ (Fatou d'un côté, monotonie de l'autre).

### Théorème 3.69 (Convergence monotone) ★
$0\le f_k\uparrow f$ ⇒ $\int f_k\uparrow\int f$.
**Exemple :** $f(x)=x^\alpha$ sur $(0,1]$ avec $\alpha>-1$. En tronquant sur $[1/k,1]$ (Riemann) et en passant à la limite, $\int f=\frac1{\alpha+1}$.

## 3.6.3 Cas général
### Définition 3.70 ★
$f$ mesurable est **intégrable** si $|f|$ l'est (Rem. 3.71 : $|f|$ est mesurable). On pose alors $\int f=\int f_+-\int f_-$ (3.9).

### Lemme 3.72
Si $f=f_1-f_2$ avec $f_1,f_2\ge0$ intégrables, alors $\int f=\int f_1-\int f_2$ (car $f_++f_2=f_-+f_1$).

### Proposition 3.73
Les fonctions intégrables forment un espace vectoriel, et les propriétés (1)–(4) de 3.60 restent vraies.

### Théorème 3.74 (Convergence dominée de Lebesgue) ★★
$f_k$ mesurables, $f_k\to f$ (p.p.), et $|f_k|\le g$ avec $g$ **intégrable**. Alors
$$\int|f_k-f|\to0\qquad\text{et donc}\qquad\int f_k\to\int f.$$
*Preuve (p. 65–66) :* on se ramène à la convergence bornée. On pose $E_N=\{|x|\le N,\ g\le N\}$. Par convergence monotone, $\int_{E_N^c}g<\varepsilon/3$ pour $N$ grand, ce qui contrôle aussi $f_k$ et $f$ hors de $E_N$. Sur $E_N$, les fonctions sont bornées à support de mesure finie, et 3.61 s'applique.
*Intuition :* la domination empêche la masse de fuir à l'infini ($\frac1kf(x/k)$) ou de se concentrer ($kf(kx)$).
