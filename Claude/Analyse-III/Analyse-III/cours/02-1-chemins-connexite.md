# 2.1 — Intégrale de chemin et connexité
> Poly p. 5–10 · Notes de référence reformulées (preuves : idée clé + renvoi à la page)

## Conventions
### Définition 2.1 (Champs)
$U\subset\mathbb{R}^n$ domaine. $f:U\to\mathbb{R}$ **champ scalaire**, $\mathbf f:U\to\mathbb{R}^n$ **champ vectoriel**. Classes $C^k(U,\mathbb{R}^n)$, $C^\infty$. Notation alternative $\overline f$ pour un champ vectoriel.

### Définition 2.2 (Potentiel)
$\mathbf g\in C(U,\mathbb{R}^n)$ **dérive du potentiel** $f\in C^1(U,\mathbb{R})$ si $\mathbf g=\nabla f$.

## 2.1.1 Intégrale curviligne d'un champ scalaire
### Définition 2.3 (Chemin, chemin fermé)
**Chemin** = $\gamma:[s,t]\to\mathbb{R}^n$ continu et $C^1$ **par morceaux** (partition finie). **Fermé / lacet** si $\gamma(s)=\gamma(t)$.
⚠ Dans ce cours, « chemin » = $C^1$ par morceaux (≠ topologie où un chemin est juste continu).

### Définition 2.4 (Intégrale curviligne)
$$\int_\gamma f\,\mathrm ds := \int_0^1 f(\gamma(t))\,\|\gamma'(t)\|_2\,\mathrm dt.$$

### Exemple 2.5
$f\ge0$ densité → masse du fil ; $f=1$ → longueur du chemin.

### Définition 2.6 (Reparamétrisation)
$\tilde\gamma=\gamma\circ\varphi$ avec $\varphi:[\tilde s,\tilde t]\to[s,t]$ $C^1$-difféomorphisme, $\varphi'>0$.

### Lemme 2.7
$\int_{\tilde\gamma}f\,\mathrm ds=\int_\gamma f\,\mathrm ds$ (invariance par reparamétrisation).
*Idée :* changement de variable $y=\varphi(x)$, en utilisant $\varphi'>0$. (p. 6)

## 2.1.2 Circulation d'un champ vectoriel
### Définition 2.8 (Circulation)
$$\int_\gamma\mathbf f\cdot\mathrm d\mathbf s:=\int_0^1\mathbf f(\gamma(t))\cdot\gamma'(t)\,\mathrm dt. \tag{2.1}$$

### Remarque 2.9
Invariante par reparamétrisation (série 2, ex. 1).

### Définition 2.10 (Concaténation) & Remarque 2.11
$\gamma\oplus\tilde\gamma$ sur $[a,c]$ si $\gamma(b)=\tilde\gamma(b)$. Chemin inverse $-\gamma(t):=\gamma(a+b-t)$.
$\int_{-\gamma}=-\int_\gamma$, $\int_{\gamma\oplus\tilde\gamma}=\int_\gamma+\int_{\tilde\gamma}$.

### Proposition 2.12 (Existence d'un potentiel scalaire) ★
$U$ domaine, $\mathbf f\in C^0(U,\mathbb{R}^n)$. **Circulation nulle sur tout lacet $\iff$ $\mathbf f=\nabla g$ pour un $g\in C^1(U,\mathbb{R})$.**
De façon équivalente : la circulation ne dépend que des extrémités (2.2).
*Preuve (p. 7).* ($\Leftarrow$) $\int_\gamma\nabla g\cdot\gamma'=g(\gamma(1))-g(\gamma(0))=0$. ($\Rightarrow$) Fixer $p$, poser $g(x)=\int_{\gamma_{p\to x}}\mathbf f\cdot\mathrm d\mathbf s$ (bien défini par indépendance du chemin, Rem. 1.4 pour l'existence d'un chemin lisse) ; puis calculer $\partial_j g$ en prolongeant par le segment $x\to x+he_j$.

### Remarque 2.13 (Condition nécessaire)
Si $\mathbf f=\nabla g$ avec $g\in C^2$ : Schwarz donne $\partial_k f_j=\partial_j f_k$ pour tous $j,k$.
- $n=2$ : $\partial_{x_2}f_1-\partial_{x_1}f_2=0$.
- $n=3$ : trois égalités croisées.

### Définition 2.14 (Rotationnel)
- $n=2$ : $\operatorname{rot}\mathbf f=\partial_{x_1}f_2-\partial_{x_2}f_1$ (scalaire).
- $n=3$ : $\operatorname{rot}\mathbf f=\nabla\times\mathbf f=\big(\partial_2f_3-\partial_3f_2,\ \partial_3f_1-\partial_1f_3,\ \partial_1f_2-\partial_2f_1\big)$.

### Remarque 2.15
$\mathbf f$ dérive d'un potentiel et $C^1$ $\Rightarrow\operatorname{rot}\mathbf f=0$. Question du chapitre : sous quelle condition **géométrique** la réciproque est-elle vraie ?

## 2.1.3 Ensembles simplement connexes
### Définition 2.16 (Homotopie de chemins)
$\gamma,\tilde\gamma:[0,1]\to U$ de mêmes extrémités. Homotopes s'il existe $\Gamma:[0,1]^2\to U$ continue avec $\Gamma(0,\cdot)=\gamma$, $\Gamma(1,\cdot)=\tilde\gamma$, et extrémités fixes : $\Gamma(s,0)=\gamma(0)$, $\Gamma(s,1)=\gamma(1)$.

### Définition 2.17 (Homotopie de lacets)
Même chose pour deux lacets, mais on demande seulement que chaque $\Gamma(s,\cdot)$ soit un lacet : $\Gamma(s,0)=\Gamma(s,1)$.

### Définition 2.18 (Lacet contractible)
Homotope (au sens des lacets) à un lacet constant $c\in U$.

### Remarque 2.19
- Les chemins $\gamma,\tilde\gamma$ sont $C^1$ par morceaux, mais les chemins intermédiaires $\Gamma(s,\cdot)$ ne sont pas supposés réguliers : on peut toujours régulariser (série 3, ex. 5).
- « Homotopie » sans précision = Déf. 2.16. La Déf. 2.17 est spécifique au cours.

### Lemme 2.20
Un lacet contractible est homotope (au sens 2.16) au lacet constant $t\mapsto\gamma(0)$. (Série 3, ex. 1.)
**Remarque 2.21 :** reste vrai pour des lacets seulement continus.

### Définition 2.22 (Simplement connexe)
Domaine où **tout lacet est contractible**.

### Remarque 2.23
Équivalent à la définition topologique (deux chemins continus de mêmes extrémités sont homotopes).

### Exemple 2.24
$\mathbb{R}^2$ est simplement connexe, $\mathbb{R}^2\setminus\{0\}$ ne l'est pas (série 3, ex. 2).

### Définition 2.25 (Étoilé) / 2.26 (Convexe)
Étoilé : il existe $z_\star$ tel que $[z_\star,z]\subseteq U$ pour tout $z\in U$. Convexe : $[z_1,z_2]\subseteq U$ pour tous $z_1,z_2$.

### Remarque 2.27
**convexe ⇒ étoilé ⇒ simplement connexe**, réciproques fausses (carré / étoile / domaine en « U »).
