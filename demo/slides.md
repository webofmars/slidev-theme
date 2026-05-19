---
theme: slidev-theme-webofmars
title: "Demo - slidev-theme-webofmars"
author: webofmars
highlighter: shiki
lineNumbers: false
---

# Titre principal de la présentation

## Sous-titre ou accroche de la session

<!--
Slide de type "cover".
Layout : cover (défaut pour la première slide).
Fond : dégradé violet foncé → cyan.
Logo affiché en haut à droite via le layout ET ici dans le contenu à titre de démo.
-->

---
layout: default
---

# Layout : default

Slide de contenu standard avec barre de couleur en haut et logo en coin.

## Sous-titre h2

### Sous-titre h3

Un paragraphe de texte normal. Le thème utilise la police **Inter** pour le corps et **Fira Code** pour le code. La hiérarchie typographique est claire et volontairement sobre.

- Item de liste avec puce colorée
- Second item
- Troisième item avec du `code inline` dans la liste
  - Item imbriqué

> Blockquote avec bordure orange accent `#FF5A02` - idéal pour les citations ou les points clés.

<!--
Layout par défaut. Utilisé pour toutes les slides de contenu générales.
Barre dégradée cyan→orange en haut, logo couleur en haut à droite.
-->

---
layout: default
---

# Typographie - Titres & Texte

<div class="grid grid-cols-2 gap-8">

<div>

## Niveaux de titres

# H1 - Titre principal
## H2 - Titre secondaire
### H3 - Titre tertiaire

Paragraphe de texte courant avec une longueur réaliste pour voir le rendu du line-height et de la lisibilité générale du thème.

</div>

<div>

## Éléments inline

`code inline` dans du texte

**Texte en gras**

*Texte en italique*

~~Texte barré~~

Lien : [webofmars.com](https://webofmars.com)

<span class="pill">Tag / Badge</span>
<span class="pill pill-accent">Accent</span>

</div>

</div>

<!--
Démonstration des styles typographiques : titres h1-h3, inline code, gras, italique,
classes utilitaires .pill et .pill-accent.
-->

---
layout: default
---

# Typographie - Listes & Tableaux

<div class="grid grid-cols-2 gap-8">

<div>

## Liste non ordonnée

- Déploiement continu (CD)
- Intégration continue (CI)
- Infrastructure as Code (IaC)
  - Terraform
  - Ansible
  - Pulumi

## Liste ordonnée

1. Planifier
2. Coder
3. Tester
4. Déployer
5. Observer

</div>

<div>

## Tableau

| Métrique | Cible | Statut |
|----------|-------|--------|
| MTTR     | < 1h  | ✅      |
| Deploy freq | daily | ✅   |
| Change failure | < 5% | ⚠️ |
| Lead time | < 1j | ❌     |

</div>

</div>

<!--
Listes ordonnées, non ordonnées avec imbrication, et tableau avec alternance de lignes.
-->

---
layout: default
---

# Typographie - Code

Bloc de code avec coloration syntaxique (shiki) :

```yaml
# Exemple de pipeline GitLab CI
stages:
  - build
  - test
  - deploy

build:
  stage: build
  image: docker:24
  script:
    - docker build -t my-app:$CI_COMMIT_SHA .
```

```bash
# Commandes shell
kubectl get pods -n production
helm upgrade --install my-app ./charts/my-app \
  --set image.tag=$VERSION \
  --wait
```

<!--
Blocs de code YAML et Bash. La coloration est assurée par Shiki.
Fond : violet foncé (var(--wom-primary)), police Fira Code.
-->

---
layout: section
---

# Layout : section

Séparateur de chapitre

<!--
Slide de type "section".
Fond plein violet foncé, titre en cyan, texte secondaire en blanc translucide.
Idéal pour marquer le début d'un nouveau module ou chapitre.
-->

---
layout: chapter
---

# Chapitre 2

## Un autre séparateur avec sous-titre

<!--
Layout chapter : centré, barre horizontale en haut.
Niveau hiérarchique : sous-partie d'un chapitre.
-->

---
layout: two-cols
---

# Layout : two-cols

Colonne **gauche** - texte, listes, code.

- Intégration continue (CI)
- Déploiement continu (CD)
- Infrastructure as Code

> Chaque colonne est indépendante.

::right::

Colonne **droite** - même liberté de contenu.

```yaml
pipeline:
  stages:
    - build
    - test
    - deploy
```

- ArgoCD
- Flux
- Helm

<!--
Layout natif Slidev. Séparer gauche/droite avec ::right::
-->

---
layout: two-cols-header
---

# Layout : two-cols-header

Le header occupe toute la largeur. Les colonnes sont en dessous.

::left::

### Colonne gauche

- Prometheus
- Grafana
- Loki

::right::

### Colonne droite

- OpenTelemetry
- Jaeger
- Tempo

<!--
Layout natif Slidev. Header pleine largeur, puis ::left:: et ::right::
-->

---
layout: image-right
image: /demo-bg.svg
---

# Layout : image-right

Layout natif Slidev avec image en colonne droite.

- Ratio texte/image configurable via `imageSize`
- Accepte une URL locale ou distante
- Alternative à notre `illustration-right` customisé

```md
---
layout: image-right
image: /path/to/image.png
---
```

<!--
Layout natif image-right. Notre illustration-right est une version
personnalisée avec plus de contrôle sur les proportions.
-->

---
layout: image
image: /demo-bg.svg
---

# Layout : image (plein écran)

<!--
Layout natif image - fond plein écran.
Le titre s'affiche par-dessus si on le met dans le slot.
-->

---
layout: fact
---

# Layout : Fact: 87 %

des organisations ont adopté le cloud

## Mais moins de 30 % ont une vraie culture DevOps

<!--
Layout natif fact - chiffre/stat mis en avant.
h1 = grande valeur, paragraphe = contexte.
-->

---
layout: quote
---
# Layout: quote

"La seule façon d'aller vite, c'est d'aller bien."

- Robert C. Martin

<!--
Layout natif quote - citation centrée.
-->

---
layout: statement
---

# Layout: statement

## DevOps n'est pas un outil, c'est une culture.

<!--
Layout natif statement - affirmation courte et impactante.
-->

---
layout: illustration-right
---

# Layout : illustration-right

Contenu texte sur 58 % de la largeur, visuel à droite sur 42 %.

- Idéal pour présenter un concept avec un schéma
- Permet de garder le texte concis
- L'image peut être un `<WomPlaceholder>` ou une vraie image

**Règle :** toujours utiliser `::image::` pour placer le visuel dans le bon slot.

::image::

<WomPlaceholder width="380" height="300" label="Schéma : architecture exemple" />

<!--
Layout deux colonnes. Le slot ::image:: place le contenu dans la colonne de droite.
Le ratio est 58/42 - ajustable dans le CSS du layout.
-->

---
layout: illustration-right
---

# Illustration avec une vraie image

Ce layout accepte aussi une prop `image` directement pour éviter le slot si l'URL est connue.

```md
---
layout: illustration-right
image: https://example.com/schema.png
imageAlt: "Description"
---
```

Mais pendant la création, `<WomPlaceholder>` est recommandé pour réserver la place.

::image::

<WomPlaceholder width="380" height="280" label="Schéma : diagramme réseau K8s" />

<!--
Démonstration alternative du layout illustration-right.
-->

---
layout: default
---

# Composant : `<WomPlaceholder>`

Réservation visuelle pour une illustration à venir, avec label descriptif.

<div class="grid grid-cols-3 gap-4 mt-4">

<WomPlaceholder width="280" height="180" label="Schéma : pipeline CI/CD" />

<WomPlaceholder width="280" height="180" label="Diagramme : architecture micro-services" />

<WomPlaceholder width="280" height="180" label="Screenshot : dashboard Grafana" />

</div>

```md
<WomPlaceholder width="280" height="180" label="Schéma : pipeline CI/CD" />
```

<!--
Le composant WomPlaceholder utilise picsum.photos en mode grayscale+blur comme fond,
avec un label en overlay. Il sert à réserver la place avec les bonnes proportions
avant que l'illustration réelle soit prête.
-->

---
layout: default
---

# Composant : `<WomLogo>`

Trois variantes disponibles.

<div class="grid grid-cols-3 gap-6 mt-6">

<div class="p-4 rounded-lg border border-gray-200">
  <p class="text-muted text-sm mb-2">variant="color" (défaut)</p>
  <WomLogo variant="color" height="40" />
</div>

<div class="p-4 rounded-lg" style="background:#2c285b">
  <p style="color:rgba(255,255,255,0.6); font-size:0.75rem; margin-bottom:0.5rem">variant="white"</p>
  <WomLogo variant="white" height="40" />
</div>

<div class="p-4 rounded-lg border border-gray-200">
  <p class="text-muted text-sm mb-2">variant="black"</p>
  <WomLogo variant="black" height="40" />
</div>

</div>

```md
<WomLogo variant="white" height="40" />
<WomLogo variant="color" height="36" />
```

<!--
Démonstration du composant WomLogo sur fond clair et fond sombre.
La variante "white" est utilisée dans les layouts cover et section.
La variante "color" est utilisée dans les layouts default et illustration-right.
-->

---
layout: default
---

# Classes utilitaires CSS

Le thème expose des classes directement utilisables dans les slides.

<div class="grid grid-cols-2 gap-6 mt-4">

<div>

## Couleurs de texte

<p class="text-primary">`.text-primary` - #2C285B</p>
<p class="text-secondary">`.text-secondary` - #09D4FD</p>
<p class="text-accent">`.text-accent` - #FF5A02</p>
<p class="text-muted">`.text-muted` - #506690</p>

## Badges / Pills

<span class="pill">Pipeline</span>
<span class="pill">Kubernetes</span>
<span class="pill pill-accent">Nouveau</span>

</div>

<div>

## Fonds

<div class="bg-primary p-3 rounded mb-2 text-sm">`.bg-primary`</div>
<div class="bg-secondary p-3 rounded mb-2 text-sm" style="color:#2c285b">`.bg-secondary`</div>
<div class="bg-accent p-3 rounded text-sm">`.bg-accent`</div>

</div>

</div>

<!--
Récapitulatif des classes utilitaires disponibles : couleurs de texte, arrière-plans,
et badges/pills. Ces classes s'utilisent directement dans le Markdown des slides.
-->

---
layout: default
---

# Diagrammes Mermaid

Le support Mermaid est intégré nativement dans Slidev - aucun plugin requis.

```mermaid
flowchart LR
  Dev -->|commit| Git
  Git -->|CI trigger| Pipeline
  Pipeline -->|build| Image
  Pipeline -->|test| Tests
  Image -->|push| Registry
  Tests -->|✅| Deploy
  Registry --> Deploy
  Deploy -->|run| K8s
  K8s -->|metrics| Monitoring
  Monitoring -->|alert| Dev
```

<!--
Diagramme Mermaid : cycle DevOps simplifié.
Utiliser des blocs ```mermaid directement dans le Markdown.
-->

---
layout: cover
---

# Fin de la démo

## Thème prêt à l'emploi

Retrouvez tous les layouts et composants dans ce fichier `demo/slides.md`.

---

**Layouts :** `cover` · `chapter` · `section` · `default` · `illustration-right`

**Composants :** `<WomLogo>` · `<WomPlaceholder>`

<!--
Slide de fin - réutilise le layout cover pour boucler.
-->
