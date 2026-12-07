# 3.2 — Propriétés de $m_*$ et ensembles mesurables
> Poly p. 35–41 · Notes de référence reformulées

## 3.2.1 Propriétés de la mesure extérieure
- **Monotonie** : $E_1\subset E_2\Rightarrow m_*(E_1)\le m_*(E_2)$.

### Lemme 3.10 (Sous-additivité dénombrable) ★
$m_*(\bigcup E_j)\le\sum m_*(E_j)$. *Idée :* recouvrir chaque $E_j$ à $\varepsilon/2^j$ près, puis réunir les recouvrements.

### Lemme 3.11 (Additivité 1)
Si $\operatorname{dist}(E_1,E_2)>0$, alors $m_*(E_1\cup E_2)=m_*(E_1)+m_*(E_2)$.
*Idée :* on redécoupe les cubes en cubes de diamètre $<\delta/2$ ; chacun ne touche alors qu'un seul des deux ensembles.

### Lemme 3.12 (Additivité 2)
Pour une réunion de cubes presque disjoints, $m_*(\bigcup Q_j)=\sum|Q_j|$.
*Idée :* les cubes rétrécis d'un facteur $1-\varepsilon$ sont à distance $>0$ les uns des autres ; on applique 3.11 par récurrence puis on fait $N\to\infty$.

### Corollaire 3.13
Pour un ouvert $U=\bigcup Q_j$ (décomposition presque disjointe), $m_*(U)=\sum|Q_j|$, indépendamment de la décomposition.

**Question (3.6) :** a-t-on $m_*(A)=m_*(A\cap E)+m_*(A\cap E^c)$ pour tous $A,E$ ? **Non en général**, mais oui pour tout $A$ dès que $E$ est mesurable (§3.2.3).

## 3.2.2 Ensembles mesurables, mesure de Lebesgue
### Lemme 3.14
Pour des ouverts disjoints, $m_*$ est σ-additive (conséquence de 3.13).

### Définition 3.15 (Mesurable au sens de Lebesgue) ★
$E$ est mesurable si, pour tout $\varepsilon>0$, il existe un ouvert $U\supset E$ avec $m_*(U\setminus E)<\varepsilon$. On pose alors $m(E):=m_*(E)$.

### Lemme 3.16 / Corollaire 3.17
$m_*(E)=0\Rightarrow E$ est mesurable et de mesure nulle (on double les cubes). En particulier, $\mathbb Q$ est mesurable et $m(\mathbb Q)=0$.

### Lemme 3.18
Les ouverts sont mesurables.

### Définition 3.19 (σ-algèbre)
Contient $\emptyset$ et $\mathbb R^n$, stable par complémentaire et par réunion dénombrable.

### Définition 3.20 (Espace mesuré)
$(X,\mathcal A,m)$ avec $m(\emptyset)=0$ et $m$ σ-additive sur les ensembles disjoints.
**Exemple :** les ensembles **Jordan-mesurables** ne forment *pas* une σ-algèbre ($\{p\}$ l'est, mais pas $\mathbb Q$).

### Proposition 3.21
Une réunion dénombrable d'ensembles mesurables est mesurable (on prend $U_j$ à $\varepsilon/2^j$ près).

### Lemme 3.22
Les fermés sont mesurables.
*Idée :* on se ramène au cas compact via $E\cap\overline{B_j(0)}$. On écrit $U\setminus E$ (ouvert borné) comme réunion de cubes presque disjoints, on retire les $N$ premiers cubes : il reste un ouvert contenant $E$, à $\varepsilon$ près.

### Proposition 3.23 ★
Le complémentaire d'un ensemble mesurable est mesurable.
*Idée :* $U_n\supset E$ avec $m_*(U_n\setminus E)<1/n$. Alors $E^c=(E^c\setminus\bigcup U_m^c)\cup\bigcup U_m^c$ : le premier morceau est de mesure nulle, le second est une réunion de fermés.

### Corollaire 3.24 (Approximation intérieure par des fermés)
Pour $E$ mesurable et $\varepsilon>0$, il existe un fermé $F\subset E$ avec $m(E\setminus F)<\varepsilon$.

### Théorème 3.25 ★
Les ensembles Lebesgue-mesurables de $\mathbb R^n$ forment une **σ-algèbre**.

### Corollaire 3.26
Une intersection dénombrable d'ensembles mesurables est mesurable (De Morgan).

## 3.2.3 Optionnel : (3.6) et mesurabilité
### Proposition 3.27
Si $E$ est mesurable, alors (3.6) est vraie pour tout $A$ (critère de **Carathéodory**).
*Idée :* tronquer $A$ dans une grande boule, approcher $E$ et $E^c$ par des fermés $F_1,F_2$, qui sont à distance $>0$ une fois bornés, puis appliquer le Lemme 3.11. La réciproque est vraie aussi (exercice).
