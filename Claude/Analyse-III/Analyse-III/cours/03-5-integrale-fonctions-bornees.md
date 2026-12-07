# 3.5 — Intégrale de Lebesgue : fonctions simples, puis bornées
> Poly p. 53–61 · Notes de référence reformulées

## 3.5.1 Fonctions simples
**Représentation canonique :** $f=\sum a_k\chi_{E_k}$ avec $E_k$ disjoints et $a_k$ distincts et non nuls (elle est unique).

### Définition 3.51
$\int f=\sum a_km(E_k)$, calculée sur la représentation canonique.

### Lemme 3.52
La formule reste vraie pour **n'importe quelle** représentation $\sum b_k\chi_{\tilde E_k}$.
*Idée :* raffiner les $\tilde E_k$ en une famille disjointe $E_l^*$ (par récurrence), regrouper les coefficients et utiliser l'additivité de $m$.

### Proposition 3.53 (fonctions simples)
(1) linéarité, (2) $\int_E+\int_F=\int_{E\cup F}$ pour $E,F$ disjoints, avec $\int_E\phi:=\int\phi\chi_E$, (3) monotonie, (4) $|\int\phi|\le\int|\phi|$. Tout découle du Lemme 3.52.

## 3.5.2 Fonctions mesurables bornées, de support de mesure finie
Si $\phi_k\to f$ **uniformément**, la suite $\int\phi_k$ est de Cauchy (borne $\varepsilon\,m(E)$). Mais la convergence uniforme est trop exigeante, d'où Egorov.

### Proposition 3.54 (Egorov) ★
$f_k$ mesurables à support dans $E$ avec $m(E)<\infty$, et $f_k\to f$ p.p. avec $f$ finie p.p. Alors pour tout $\varepsilon>0$, il existe $A_\varepsilon\subset E$ avec $m(E\setminus A_\varepsilon)<\varepsilon$ **et convergence uniforme sur $A_\varepsilon$**.
**Rem. 3.55 :** les hypothèses $m(E)<\infty$ et $f$ finie p.p. sont nécessaires.
*Preuve (p. 57–58) :* pour chaque $k$, les ensembles $\{|f_n-f|<1/k\ \forall n\ge N\}$ croissent vers $E$ quand $N\to\infty$. On choisit $N_k$ pour que le reste soit de mesure $<\varepsilon/2^k$, puis $A_\varepsilon=\bigcap_kE_k$.

### Théorème 3.56 ★
$f$ mesurable de support $E$ avec $m(E)<\infty$, $\phi_k$ simples de support dans $E$, avec $|\phi_k|\le M$ et $\phi_k\to f$ p.p. Alors $\lim\int\phi_k$ existe, et vaut 0 si $f=0$.
*Idée :* sur $A_\varepsilon$, la convergence est uniforme ; hors de $A_\varepsilon$, l'erreur est $\le2M\varepsilon$. **Rem. 3.57 :** la borne $M$ est indispensable.

### Lemme 3.58 / Définition 3.59 ★
Pour $f$ bornée à support de mesure finie et des $\phi_k$ simples avec $|\phi_k|\le|f|$ et $\phi_k\to f$ p.p., la limite $\lim\int\phi_k$ ne dépend pas de la suite (appliquer 3.56 à $\phi_k-\psi_k$). On **définit** $\int f:=\lim\int\phi_k$.

### Proposition 3.60
Propriétés (1)–(4) comme en 3.53, plus (5) : $f=0$ p.p. ⇒ $\int f=0$, et $f=g$ p.p. ⇒ $\int f=\int g$.

### Théorème 3.61 (Convergence bornée) ★
$f_k$ mesurables, **uniformément bornées**, toutes à support dans $E$ avec $m(E)<\infty$, et $f_k\to f$ p.p. Alors $f$ est mesurable et $\int|f_k-f|\to0$, donc $\int f_k\to\int f$.
*Preuve :* Egorov, avec la même décomposition $A_\varepsilon$ / complémentaire qu'en 3.56.

## 3.5.3 Optionnel : Riemann vs Lebesgue
### Proposition 3.62
Une fonction bornée, à support compact et Riemann-intégrable est mesurable, et ses intégrales de Riemann et de Lebesgue coïncident.
*Idée :* on l'encadre par des fonctions en escalier $\psi_k\le f\le\phi_k$ avec $\int(\phi_k-\psi_k)\to0$, ce qui force $\liminf\phi_k=\limsup\psi_k=f$ p.p. ; on conclut par 3.61.
**Rem. 3.63 :** Riemann-intégrable n'implique pas Borel-mesurable.
