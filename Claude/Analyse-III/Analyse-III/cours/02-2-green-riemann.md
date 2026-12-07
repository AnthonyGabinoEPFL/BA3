# 2.2 — Green-Riemann et potentiels scalaires en $\mathbb{R}^2$
> Poly p. 10–17 · Notes de référence reformulées

## 2.2.1 Green-Riemann
### Définition 2.28 (Lacet simple et régulier)
$\gamma\in C^1([0,1],U)$, $\gamma'(0)=\gamma'(1)$, $\gamma'(t)\neq0$ pour tout $t$, injectif sur $[0,1)$.

### Théorème 2.29 (Green-Riemann) ★
$U\subseteq\mathbb{R}^2$ domaine, $\mathbf f\in C^1(U,\mathbb{R}^2)$, $V$ sous-domaine avec $\overline V\subset U$, bord de $V$ = lacet $\gamma$ simple, régulier, **orienté positivement**. Alors
$$\int_\gamma\mathbf f\cdot\mathrm d\mathbf s=\iint_V\Big(\frac{\partial f_2}{\partial x}-\frac{\partial f_1}{\partial y}\Big)\,\mathrm d(x,y).$$

### Remarques 2.30–2.32
- 2.30 : intuition. Simplement connexe = « pas de trous », donc circulation nulle sur les lacets simples, puis sur tous les lacets par décomposition et approximation, d'où un potentiel par la Prop. 2.12 (rendu rigoureux au Thm 2.41).
- 2.31 : Green-Riemann reste vrai pour des bords réguliers par morceaux.
- 2.32 : $\iint$ et $\iiint$ sont une notation de physicien ; en maths on écrit souvent un seul $\int$.

### Stratégie de la preuve
1. Montrer le résultat sur des domaines **de type 1** $\{a<x<b,\ \varphi_1(x)<y<\varphi_2(x)\}$ ou **de type 2** (rôles de $x$ et $y$ échangés).
2. Recoller grâce à une **partition de l'unité** : $\mathbf f=\sum_i\mathbf f_i$ avec $\operatorname{supp}\mathbf f_i\subseteq V_i$ et $V_i\cap V$ de type 1 ou 2, puis sommer (p. 11).

### Définition 2.33 (Support)
$\operatorname{supp}f=\overline{\{x\in U:f(x)\neq0\}}$ (adhérence dans $U$).

### Définition 2.34 ($C_0^\infty(U)$)
$f\in C^\infty(\mathbb{R}^n)$ dont le support est un compact inclus dans $U$.

### Proposition 2.35 (Partition de l'unité) ★
$K$ compact, $(U_i)_{i\le N}$ et $(V_i)_{i\le N}$ ouverts, avec $U_i$ borné, $\overline{U_i}\subset V_i$ et $K\subset\bigcup U_i=:U$. Alors il existe $\phi_i\in C_0^\infty(V_i)$, $\phi_i\ge0$, avec $\sum_i\phi_i=1$ **sur $U$**.
**Remarque 2.36 :** on dit que $(\phi_i)$ est **subordonnée** au recouvrement $(V_i)$.

*Preuve en 3 étapes (p. 11–13) :*
1. $f_i=g(\operatorname{dist}(x,\overline{U_i}))$ avec $g$ affine par morceaux, qui vaut 1 près de $\overline{U_i}$ et 0 au-delà de $\varepsilon/2$. On utilise $\operatorname{dist}(\overline{U_i},\partial V_i)>0$ (série 4, ex. 2).
2. Lisser par **convolution** avec un noyau $\psi_\delta(x)=\delta^{-n}\psi(x/\delta)$ ($\psi\ge0$, d'intégrale 1, support dans $B_1(0)$, série 1 ex. 3). Pour $\delta<\varepsilon/4$, $\varphi_i=f_i*\psi_\delta$ vaut 1 sur $\overline{U_i}$ et a son support dans $V_i$.
3. $\phi_1=\varphi_1$, $\phi_k=(1-\varphi_1)\cdots(1-\varphi_{k-1})\varphi_k$. Par récurrence, $1-\sum\phi_i=\prod(1-\varphi_i)$, qui s'annule sur $U$.

### Preuve du Thm 2.29 (p. 13–16)
- Comme $\gamma'\neq0$, le **théorème des fonctions implicites** montre que $\gamma$ est localement un graphe $x=\phi(y)$ ou $y=h(x)$. Par compacité, on obtient un recouvrement fini $(U_i,V_i)_{i\le L}$ de la courbe.
- On complète par $U_{L+1}=\{p\in V:\operatorname{dist}(p,\gamma)>\delta/2\}$ et $V_{L+1}$ (avec $\delta/4$) pour recouvrir $\overline V$, puis on applique la Prop. 2.35 → fonctions $q_j$.
- Il suffit de montrer $\int_\gamma q_j\mathbf f\cdot\mathrm d\mathbf s=\iint_V\operatorname{rot}(q_j\mathbf f)$ (2.3).

### Lemme 2.37 (Green sur un domaine de type I)
$V=\{a<x<b,\ h_1(x)<y<h_2(x)\}$, bord $\gamma=\gamma_1\oplus\gamma_2\oplus\gamma_3\oplus\gamma_4$ (bas, droite, haut parcouru à l'envers, gauche). Alors Green-Riemann est vrai.
*Preuve (p. 15) :* calcul direct. Le terme $\iint\partial_xf_2$ se traite par dérivation sous l'intégrale (règle de Leibniz), le terme $\iint\partial_yf_1$ par le théorème fondamental de l'analyse. On compare ensuite avec les 4 intégrales de bord.
**Remarque 2.38 :** idem pour le type II.

*Fin de la preuve :* pour $i\le L$, $V\cap V_i$ est de type I ou II, et $q_i$ s'annule sur le bord de $V_i$, donc seul le morceau de $\gamma$ contribue. Pour $i=L+1$, les deux côtés sont nuls (support loin de $\gamma$, et $q_{L+1}$ à support compact dans $V$).

## 2.2.2 Potentiels scalaires en $\mathbb{R}^2$
Sur un triangle $\Delta$ contractible, Green donne $\int_{\partial\Delta}\mathbf f\cdot\mathrm d\mathbf s=0$ si $\operatorname{rot}\mathbf f=0$.
**Domaine étoilé (centre $\mathbf a$) :** $g(\mathbf x)=\int_{[\mathbf a,\mathbf x]}\mathbf f\cdot\mathrm d\mathbf s$. Comme l'intégrale sur le triangle $(\mathbf a,\mathbf x,\mathbf x+h\mathbf e_i)$ est nulle, $g(\mathbf x+h\mathbf e_i)-g(\mathbf x)=\int_0^hf_i(\mathbf x+t\mathbf e_i)\,\mathrm dt$, donc $\nabla g=\mathbf f$ (p. 16).
**Remarque 2.39 :** Green ne s'applique pas directement à un triangle (coins) : il faut l'approcher de l'intérieur par des chemins réguliers.

### Lemme 2.40 (Potentiel sur un domaine étoilé)
$U\subseteq\mathbb{R}^2$ étoilé, $\mathbf f\in C^1$, $\operatorname{rot}\mathbf f=0$ ⇒ $\mathbf f$ dérive d'un potentiel.

### Théorème 2.41 (Potentiel sur un domaine simplement connexe) ★
$U\subseteq\mathbb{R}^2$ **simplement connexe**, $\mathbf f\in C^1(U,\mathbb{R}^2)$, $\operatorname{rot}\mathbf f=0$ ⇒ $\mathbf f$ dérive d'un potentiel.
*Preuve (p. 17) :* par la Prop. 2.12, il suffit que $\int_\gamma=0$ sur tout lacet. On prend l'homotopie $\Gamma$ vers le lacet constant (Lemme 2.20). Son image est compacte, à distance $>0$ de $\partial U$, et $\Gamma$ est uniformément continue. On découpe en lacets $\gamma_k=\Gamma(k/N,\cdot)$, qu'on régularise (série 3, ex. 5). Deux lacets voisins diffèrent par une somme de « petits lacets » contenus dans des disques, sur lesquels l'intégrale est nulle (Lemme 2.40). Détails : série 4, ex. 3.

Question ouverte : que se passe-t-il en $\mathbb{R}^3$ ? → §2.3.
