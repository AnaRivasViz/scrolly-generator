# Scrolly Generator · Flourish + Shorthand

**[🇦🇷 Español](#español) · [🇺🇸 English](#english)**

---

## Español

### ¿Qué es esto?

Una herramienta web para generar código de scrollytelling que combina [Flourish](https://flourish.studio) con [Shorthand](https://shorthand.com). El gráfico de Flourish queda fijo en el fondo a pantalla completa mientras los bloques de texto scrollean por encima con fondo semitransparente.

Desarrollado para la materia **Diseño de Información** · Universidad de Belgrano · 2026.

### Cómo usarlo

1. Ingresá el **ID de tu Flourish story** — lo encontrás en la URL: `app.flourish.studio/story/ID/edit`
2. Completá los **pasos de texto** — cada paso corresponde a un slide de tu story (paso 1 → slide-1, paso 2 → slide-2, etc.)
3. Elegí la **posición del texto** (izquierda, derecha o centro)
4. Hacé clic en **Generar HTML**
5. Copiá el código y pegalo en un bloque **HTML embed** de Shorthand

### Ocultar la navegación de Flourish

Para que no se vea la barra de navegación ("1 of 4", flechas), agregá esto en el **CSS personalizado de Shorthand**:

```css
nav.story-furniture {
  display: none !important;
}
```

### Requisitos

- Tu Flourish story debe estar en modo **público**
- Shorthand debe tener habilitados los bloques HTML embed

### Tecnologías

- HTML / CSS / JavaScript vanilla
- [IntersectionObserver API](https://developer.mozilla.org/en-US/docs/Web/API/Intersection_Observer_API) — detecta qué paso es visible y actualiza el iframe
- Sin dependencias externas

---

## English

### What is this?

A web tool for generating scrollytelling code that combines [Flourish](https://flourish.studio) with [Shorthand](https://shorthand.com). The Flourish visualization stays fixed fullscreen in the background while text blocks scroll over it with a semi-transparent background.

Built for the **Information Design** course · Universidad de Belgrano · 2026.

### How to use it

1. Enter your **Flourish story ID** — found in the URL: `app.flourish.studio/story/ID/edit`
2. Fill in the **text steps** — each step corresponds to one slide in your story (step 1 → slide-1, step 2 → slide-2, etc.)
3. Choose **text position** (left, right or center)
4. Click **Generate HTML**
5. Copy the code and paste it into an **HTML embed block** in Shorthand

### Hiding Flourish navigation

To hide the navigation bar ("1 of 4", arrows), add this to your **Shorthand custom CSS**:

```css
nav.story-furniture {
  display: none !important;
}
```

### Requirements

- Your Flourish story must be set to **public**
- Shorthand must have HTML embed blocks enabled

### How it works

Each text step has a `data-slide` attribute. An `IntersectionObserver` watches when a step becomes 60% visible in the viewport and updates the iframe `src` to the corresponding Flourish slide (`#slide-1`, `#slide-2`, etc.). No scroll events, no external libraries — works reliably inside Shorthand's iframe containers.

### Tech stack

- HTML / CSS / vanilla JavaScript
- [IntersectionObserver API](https://developer.mozilla.org/en-US/docs/Web/API/Intersection_Observer_API)
- No external dependencies

---

### Credits

Made with ♥ by [Ana Rivas](https://github.com/anarivasviz) · Universidad de Belgrano · 2026  
Inspired by [Kontinentalist's scrollytelling method](https://www.linkedin.com/pulse/so-you-want-code-data-story-kontinentalist/)
