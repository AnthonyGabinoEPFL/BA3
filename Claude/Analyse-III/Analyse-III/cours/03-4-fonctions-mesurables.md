# 3.4 — Fonctions mesurables
> Poly p. 47–53 · Notes de référence reformulées

## 3.4.1 Motivation
Une **fonction simple** est une combinaison finie $\sum_k a_k\chi_{E_k}$ avec $E_k$ mesurables de mesure finie (3.7). Son intégrale naturelle est $\sum a_km(E_k)$ ; l'indépendance vis-à-vis de la représentation est vérifiée en 3.5. L'intégrale de Lebesgue portera sur les *limites* de fonctions simples, d'où la notion de fonction mesurable.

## 3.4.2 Définition et propriétés de base
Fonctions $f:\mathbb R^n\to[-\infty,+\infty]$.

### Définition 3.39 ★
$f$ est **mesurable** si $f^{-1}([-\infty,a))$ est mesurable pour tout $a\in\mathbb R$.

### Remarque 3.40
Si $f$ est finie, ou ne vaut $\pm\infty$ que sur un ensemble négligeable, on peut utiliser $f^{-1}((-\infty,a))$ à la place.
**Exemple :** les fonctions simples sont mesurables. On écrit la forme avec $E_i$ disjoints et $a_1<\dots<a_N$ ; chaque préimage est une réunion de $E_i$, éventuellement avec le complémentaire de leur réunion.

### Proposition 3.41 (Caractérisations équivalentes)
Il revient au même de demander que, pour tout $a$, soit mesurable :
- $f^{-1}([-\infty,a])$ ($=\bigcap_kf^{-1}([-\infty,a+1/k))$),
- $f^{-1}((a,\infty])$ ou $f^{-1}([a,\infty])$ (par complémentaire),
- $f^{-1}(\{-\infty\})$ et $f^{-1}((a,b))$ pour tous $a<b$.

### Proposition 3.42
Pour $f$ finie : $f$ est mesurable ⇔ $f^{-1}(U)$ mesurable pour tout ouvert $U\subset\mathbb R$ ⇔ $f^{-1}(F)$ mesurable pour tout fermé $F$ (via le Lemme 3.5).

### Corollaire 3.43
- Toute fonction continue est mesurable.
- Si $f$ est mesurable finie et $\phi\in C^0(\mathbb R)$, alors $\phi\circ f$ est mesurable (car $(\phi\circ f)^{-1}(U)=f^{-1}(\phi^{-1}(U))$).
- Même chose si $f=\pm\infty$ sur un ensemble négligeable, en posant $\phi\circ f=0$ là.
- ⚠ En revanche, **$f\circ\phi$ n'est pas forcément mesurable** pour $\phi:\mathbb R^n\to\mathbb R^n$ continue.

## 3.4.3 Limites de fonctions mesurables
### Proposition 3.44 ★
Si les $f_n$ sont mesurables, alors $\sup f_n$, $\inf f_n$, $\limsup f_n$, $\liminf f_n$ le sont, ainsi que $\lim f_n$ quand elle existe.
*Idée :* $\{\sup_nf_n<a\}=\bigcup_k\bigcap_n\{f_n<a-1/k\}$, puis $\limsup=\inf_n\sup_{k\ge n}$.

### Lemme 3.45 / Rem. 3.46
- $f^k$ est mesurable ($k\ge0$), même si $f$ prend des valeurs infinies : on sépare $k$ pair et $k$ impair.
- $f+g$ et $fg$ sont mesurables pour $f,g$ finies.
*Idée :* $\{f+g<a\}=\bigcup_{r\in\mathbb Q}\{f<r\}\cap\{g<a-r\}$ et $fg=\tfrac14[(f+g)^2-(f-g)^2]$.

### Proposition 3.47 (Approximation par des fonctions simples) ★
Pour $f$ mesurable, il existe des fonctions simples $\phi_k\to f$ **partout**, avec $|\phi_k|\le|\phi_{k+1}|$.
**Rem. 3.48 :** fonctions mesurables = limites simples de fonctions simples.
*Preuve :* on écrit $f=f_+-f_-$ et on applique le lemme suivant à chaque partie.

### Lemme 3.49 ★
Pour $f\ge0$ mesurable, il existe des fonctions simples $0\le\phi_k\uparrow f$ partout.
*Construction :* tronquer, $g_k=\min(f,k)$ sur $\{|x|<k\}$ ; découper $[0,k)$ en intervalles dyadiques de longueur $2^{-k}$ ; prendre $\phi_k=\sum_l\frac{l-1}{2^k}\chi_{E_{kl}}+k\,\chi_{\{|x|<k,\ f\ge k\}}$. La suite croît car chaque intervalle dyadique se coupe en deux. Si $f(x)<\infty$, on a $0\le f-\phi_k<2^{-k}$ dès que $k>\max(f(x),|x|)$.

## 3.4.4 « Presque partout »
- Modifier $f$ sur un ensemble de mesure nulle ne change ni sa mesurabilité ni (plus tard) son intégrale : on écrit $f=g$ **p.p.**
- $f_n\to\phi$ p.p. : convergence hors d'un ensemble négligeable.
- Ici, le **support** d'une fonction mesurable est $\{f\neq0\}$, **sans adhérence** (contrairement à la Déf. 2.33).

### Remarque 3.50
Toute fonction Lebesgue-mesurable coïncide p.p. avec une fonction **Borel**-mesurable.
