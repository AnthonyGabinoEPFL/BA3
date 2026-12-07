# 3.3 — Propriétés fondamentales de la mesure de Lebesgue
> Poly p. 41–47 · Notes de référence reformulées

## 3.3.1 $(\mathbb R^n,\mathcal M,m)$ est un espace mesuré
### Proposition 3.28 (σ-additivité) ★
Pour des $E_j$ mesurables **disjoints**, $m(\bigcup E_j)=\sum m(E_j)$.
*Idée :* (≤) sous-additivité. (≥) Cas borné : on approche chaque $E_j$ par un compact $F_j\subset E_j$ à $\varepsilon/2^j$ près ; les $F_j$ sont à distance $>0$ les uns des autres, donc le Lemme 3.11 s'applique. Cas général : on découpe chaque $E_j$ selon les couronnes $Q_{k+1}\setminus Q_k$ (avec $Q_k=[-k,k]^n$) et on somme.

### Proposition 3.29 (Continuité monotone) ★
- (i) $E_j\uparrow E$ ⇒ $m(E)=\lim m(E_j)$ (télescopage avec $F_j=E_{j+1}\setminus E_j$).
- (ii) $E_j\downarrow E$ **avec $m(E_1)<\infty$** ⇒ $m(E)=\lim m(E_j)$ (on écrit $E_1\setminus E=\bigsqcup(E_j\setminus E_{j+1})$ et on soustrait $m(E_1)$, ce qui exige qu'il soit fini).

## 3.3.2 Ensembles non mesurables
### Lemme 3.30 (Invariance par translation)
$E$ mesurable ⇒ $E+a$ mesurable et $m(E+a)=m(E)$ (les cubes translatés restent des cubes de même volume).
**Rem. 3.31 :** $m$ est invariante par toutes les isométries (montré plus tard).

**Construction :** sur $[0,1]$, $x\sim y\iff x-y\in\mathbb Q$. Les classes $R_\alpha$ sont dénombrables, et il y en a une quantité non dénombrable. Avec l'**axiome du choix**, on prend un représentant par classe : $\mathcal N=\{r_\alpha\}$.

### Théorème 3.32 (Vitali) ★
$\mathcal N$ n'est pas mesurable.
*Preuve par l'absurde :* les translatés $\mathcal N+a$, $a\in\mathbb Q\cap[-1,1]$, sont disjoints, de même mesure, et vérifient $[0,1]\subset\bigsqcup(\mathcal N+a)\subset[-1,2]$. Donc $1\le\sum_a m(\mathcal N)\le3$, ce qui est impossible : la somme vaut 0 ou $\infty$.

## 3.3.3 La σ-algèbre de Borel
### Définitions 3.33–3.35
σ-algèbre **minimale** ayant une propriété $\mathbf P$ (unique si elle existe, Rem. 3.34). Une intersection de σ-algèbres est une σ-algèbre (Lemme 3.35, exercice). Si $\mathbf P$ est stable par intersection et qu'au moins une σ-algèbre a $\mathbf P$, la minimale est l'intersection de toutes celles qui l'ont.

### Définition 3.36 (Borel)
$\mathcal B$ = plus petite σ-algèbre contenant les ouverts. On a $\mathcal B\subset\mathcal M$ (Lebesgue), inclusion **stricte** (Rem. 3.38, axiome du choix).

### Proposition 3.37 ★
$E$ est mesurable ⇔ il existe $F\in\mathcal B$ avec $E\subset F$ et $m_*(F\setminus E)=0$ ⇔ il existe $\tilde F\in\mathcal B$ avec $\tilde F\subset E$ et $m_*(E\setminus\tilde F)=0$.
Plus précisément : $E$ est mesurable ⇔ $E$ = un **$G_\delta$** (intersection dénombrable d'ouverts) à un ensemble négligeable près ⇔ $E$ = un **$F_\sigma$** (réunion dénombrable de fermés) à un négligeable près.
*Idée :* $F=\bigcap_nU_n$ avec $m_*(U_n\setminus E)<1/n$.
