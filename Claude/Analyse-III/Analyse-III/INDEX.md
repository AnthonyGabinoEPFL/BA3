# Analyse III (avancée) — INDEX
> Prof. J. Krieger · poly du 26/11/2026 (116 p.) · **Examen : 16 janvier 2027 · 9 crédits**
> Fichiers de `cours/` = notes de référence **reformulées et condensées** : tous les énoncés numérotés comme dans le poly, avec l'idée des preuves et un renvoi à la page. Pour une preuve complète mot pour mot → le PDF, à la page indiquée.
> Légende : ★ résultat central · ★★ incontournable pour l'examen

## Comment chercher (pour Claude)
- Chaque énoncé est un titre `### Type N.M (Nom)`, par exemple `### Théorème 3.74 (Convergence dominée de Lebesgue)`. Chercher le numéro ou le nom, puis ne lire que ce passage.
- Numérotation du poly : Déf./Lemme/Prop./Thm partagent un même compteur par chapitre (2.1 → 2.60, 3.1 → 3.97, 4.1 → 4.15, A.1 → A.27).

## Fichiers
| Fichier | Sections | Pages | Contenu clé |
|---|---|---|---|
| `cours/01-rappels.md` | 1.1–1.2 | 1–4 | normes, topologie de $\mathbb R^n$, compacité, connexité (1.1–1.4) |
| `cours/02-1-chemins-connexite.md` | 2.1 | 5–10 | intégrale curviligne, circulation, **potentiel ⇔ circulation nulle (2.12)**, rotationnel, homotopie, simplement connexe |
| `cours/02-2-green-riemann.md` | 2.2 | 10–17 | **Green-Riemann (2.29)**, partition de l'unité (2.35), potentiel sur un simplement connexe dans $\mathbb R^2$ (2.41) |
| `cours/02-3-stokes-divergence.md` | 2.3–2.5 | 17–28 | surfaces, flux, **Kelvin-Stokes (2.53)**, potentiel dans $\mathbb R^3$ (2.54), **divergence (2.55)**, (optionnel) chaleur, Maxwell, Poisson/Newton |
| `cours/03-1-motivations-mesure-exterieure.md` | 3.1 | 29–34 | motivations, Dirichlet, ouverts = réunions de cubes (3.5–3.6), **mesure extérieure (3.8)** |
| `cours/03-2-mesurabilite.md` | 3.2 | 35–41 | sous-additivité, **déf. mesurable (3.15)**, **σ-algèbre (3.25)**, Carathéodory (optionnel) |
| `cours/03-3-espace-mesure-vitali-borel.md` | 3.3 | 41–47 | σ-additivité (3.28), continuité monotone (3.29), **Vitali (3.32)**, Borel, $G_\delta$/$F_\sigma$ (3.37) |
| `cours/03-4-fonctions-mesurables.md` | 3.4 | 47–53 | **fonctions mesurables (3.39)**, limites (3.44), **approximation par des fonctions simples (3.47, 3.49)**, p.p. |
| `cours/03-5-integrale-fonctions-bornees.md` | 3.5 | 53–61 | intégrale des fonctions simples, **Egorov (3.54)**, **convergence bornée (3.61)**, Riemann = Lebesgue (3.62) |
| `cours/03-6-integrale-generale-convergence.md` | 3.6 | 61–66 | $\int f$ pour $f\ge0$, **Fatou (3.66)**, **convergence monotone (3.69)**, **convergence dominée (3.74)** |
| `cours/03-7-espace-L1.md` | 3.7 | 66–71 | **complétude de $L^1$ (3.77)**, **densités (3.78)**, isométries, continuité des translations |
| `cours/03-8-fubini-tonelli.md` | 3.8 | 71–76 | **Fubini (3.81)**, **Tonelli (3.84)**, convolution dans $L^1$ (3.85) |
| `cours/03-9-espace-L2-hilbert.md` | 3.9 | 76–81 | $L^2$ est un Hilbert (3.93), **projection (3.94)**, **Bessel/Parseval (3.96)** |
| `cours/04-1-series-fourier-dirichlet.md` | 4.1 | 82–87 | $\hat f(n)$, **Riemann-Lebesgue (4.3)**, noyau de Dirichlet, **convergence ponctuelle pour $C^1$ (4.5)** |
| `cours/04-2-fejer-L2.md` | 4.2 | 88–93 | **approximations de l'identité (4.7–4.8)**, **Fejér (4.11)**, **$L^2\cong\ell^2$ (4.13)**, Bâle (4.14), régularité ↔ décroissance (4.15) |
| `cours/A-riemann-n-dimensions.md` | Annexe A | 94–113 | Darboux, Jordan, Fubini-Riemann, **changement de variables (A.24)** |

## Notations et conventions du cours
- $\|\cdot\|$ = norme euclidienne. **Chemin** = $C^1$ *par morceaux* (≠ topologie). **Domaine** = ouvert connexe.
- $\operatorname{rot}$ en 2D = scalaire $\partial_1f_2-\partial_2f_1$ ; en 3D = $\nabla\times\mathbf f$.
- $m_*$ = mesure extérieure (recouvrements par des **cubes fermés**), $m$ = mesure de Lebesgue.
- ⚠ **Deux sens de « support »** : en ch. 2 et annexe A, $\overline{\{f\neq0\}}$ ; en ch. 3, $\{f\neq0\}$ sans adhérence.
- Fourier : $\mathbb T=[0,1]/0\sim1$, $\hat f(n)=\int_0^1f e^{-2\pi inx}$, convention $e^{2\pi inx}$ (pas $e^{inx}$). Produit scalaire antilinéaire à droite : $\langle f,g\rangle=\int f\bar g$.
- Fejér : $\sigma_N=\frac1N\sum_{n=0}^{N-1}S_n$.

## Structure prévue (à remplir)
- `series/serie-XX.md` — énoncés des séries hebdomadaires
- `corriges/corrige-XX.md` — corrigés officiels
- `fiches/` — fiches de révision produites à partir de ces notes

## Renvois du poly vers les séries (exercices référencés dans le cours)
S1 ex3 (noyau régularisant) · S2 ex1 (invariance de la circulation) · S3 ex1, ex2, ex3, ex5 (homotopie, $\mathbb R^2\setminus\{0\}$, divergence 2D, régularisation) · S4 ex2, ex3 (distance compact/bord, fin du Thm 2.41) · S5 ex1, ex3 (rot rot, $\Delta\Gamma=0$) · S6 ex1 (identité de Stokes).
