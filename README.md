# Transicions i Animacions — Restaurant Els Coberts

Resum de totes les transicions i animacions del projecte, organitzades per exercici.

---

## EX1 — Transicions CSS en hover

### EX1.1 — Imatges de la Carta (`.image`)

**Fitxer:** `style.css` — línia 253  
**Selector:** `.image` / `.container:hover .image`

```css
transition: transform 0.5s ease, filter 0.5s ease;
```

En fer hover sobre el contenidor (`.container`), la imatge del plat:
- **Escala i rota:** `transform: scale(1.1) rotate(2deg)`
- **Escala de grisos:** `filter: grayscale(80%)`
- El `.container` té `overflow: hidden` per evitar que la imatge surti del marc.

---

### EX1.1 — Overlay de text sobre les imatges de la Carta (`.overlay`)

**Fitxer:** `style.css` — línia 268  
**Selector:** `.overlay` / `.container:hover .overlay`

```css
transition: .5s ease;
```

L'overlay (nom del plat) passa d'`opacity: 0` a `opacity: 1` en fer hover, apareixent suaument sobre la imatge.

---

### EX1.1 — Imatges de la Galeria (`.galeria-item img`)

**Fitxer:** `style.css` — línia 301  
**Selector:** `.galeria-item img` / `.galeria-item:hover img`

```css
transition: transform 0.5s ease, filter 0.5s ease;
```

En fer hover sobre un element de la galeria:
- **Escala i rota:** `transform: scale(1.45) rotate(-10deg)` — la mida gran (1.45) cobreix els buits blancs als cantons al rotar.
- **Grisos i foscor:** `filter: grayscale(70%) brightness(30%)`
- El `.galeria-item` té `overflow: hidden` per contenir la imatge.

---

### EX1.1 — Vora del marc de la Galeria (`.galeria-item`)

**Fitxer:** `style.css` — línia 293  
**Selector:** `.galeria-item` / `.galeria-item:hover`

```css
transition: 0.3s;
```

En fer hover, la vora del marc canvia de `#cccccc` a negre (`border-color: var(--negre)`).

---

### EX1.2 — Imatges de la secció "Sobre Nosaltres" (`.img-restaurant`)

**Fitxer:** `style.css` — línia 171  
**Selector:** `.img-restaurant` / `.img-restaurant:hover`

```css
transition: border-radius 0.4s ease, box-shadow 0.4s ease, opacity 0.4s ease;
```

En fer hover sobre les fotos de la secció "Nosaltres", tres propietats canvien simultàniament:

| Propietat | Estat normal | En hover |
|---|---|---|
| `border-radius` | `1.5rem` (arrodonit) | `0.3rem` (quasi recte) |
| `box-shadow` | cap | ombra fosca pronunciada |
| `opacity` | `1` | `0.85` (lleugerament transparent) |

---

## EX2 — Animacions CSS (`@keyframes`)

### EX2.1 — Entrada del text de capçalera (`.text-capcalera`)

**Fitxer:** `style.css` — línia 99 i keyframes a línia 109  
**Selector:** `.text-capcalera`

```css
animation: entrada-text 2.5s ease forwards;
```

Animació d'un sol ús (no en bucle) en carregar la pàgina. Combina tres propietats en 4 fotogrames:

| Fotograma | `opacity` | `transform` | `color` |
|---|---|---|---|
| 0% | 0 (invisible) | `translateY(30%)` (avall) | taronja |
| 50% | 0.5 | `translateY(10%)` | taronja |
| 75% | 0.8 | `translateY(-45%)` | taronja fosc |
| 100% | 1 (visible) | `translateY(-50%)` (posició final) | blanc |

El text puja des de baix mentre apareix i canvia de color taronja a blanc.

---

### EX2.2 — Pulsació del botó flotant de reserva (`.boton-reserva`)

**Fitxer:** `style.css` — línia 337  
**Selector:** `.boton-reserva`

```css
animation: polsa-boto 2s ease-in-out infinite;
```

Animació en bucle infinit que fa "polsar" el botó. Combina tres propietats en 4 fotogrames:

| Fotograma | `background-color` | `transform` | `box-shadow` |
|---|---|---|---|
| 0% | negre | `scale(1)` | cap |
| 33% | `#444444` | `scale(1.05)` | ombra suau |
| 66% | `#222222` | `scale(1.1)` | ombra forta |
| 100% | negre | `scale(1)` | cap |

---

## EX4 — Transició dels controls de vídeo (`.video-btn`)

**Fitxer:** `style.css` — línia 379  
**Selector:** `.video-btn` / `.video-btn:hover`

```css
transition: text-shadow 0.2s ease;
```

En fer hover sobre qualsevol icona de control del vídeo (play, pause, volum, silenci), apareix un efecte de llum brillant:

```css
text-shadow: 0 0 10px var(--blanc), 0 0 20px rgba(255,255,255,0.7);
```

---

## EX5 — Transició del menú en fer scroll (`.menu`)

**Fitxer:** `style.css` — línia 41  
**Selector:** `.menu`

```css
transition: height 0.3s ease, padding 0.3s ease;
```

Quan l'usuari fa scroll més de 80px, JavaScript afegeix la classe `.navbar-shrink` al menú. La transició CSS fa que el canvi de mida sigui suau:

| Propietat | Normal | Amb `.navbar-shrink` |
|---|---|---|
| `height` | `4.375rem` | `2.5rem` |
| `padding` | `padding-right: 3rem` | `0.3rem` superior i inferior |

---

## Resum global

| Exercici | Element | Tipus | Propietats afectades |
|---|---|---|---|
| EX1.1 | Imatges Carta | `transition` en hover | `transform`, `filter` |
| EX1.1 | Overlay Carta | `transition` en hover | `opacity` |
| EX1.1 | Imatges Galeria | `transition` en hover | `transform`, `filter` |
| EX1.1 | Marc Galeria | `transition` en hover | `border-color` |
| EX1.2 | Imatges Nosaltres | `transition` en hover | `border-radius`, `box-shadow`, `opacity` |
| EX2.1 | Text capçalera | `@keyframes` (1 cop) | `opacity`, `transform`, `color` |
| EX2.2 | Botó reserva | `@keyframes` (infinit) | `background-color`, `transform`, `box-shadow` |
| EX4 | Icones vídeo | `transition` en hover | `text-shadow` |
| EX5 | Menú navegació | `transition` per JS scroll | `height`, `padding` |