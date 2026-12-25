<!DOCTYPE html>
<html lang="es" class="scroll-smooth">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <meta name="theme-color" content="#161310" />
  <title>Capítulo Cero — Podcast &amp; Blog Literario</title>

  <!-- Inline SVG Favicon (evita errores 404 de /favicon.ico en Termux / offline) -->
  <link rel="icon" type="image/svg+xml" href="data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 64 82'%3E%3Crect width='64' height='82' rx='14' fill='%23161310'/%3E%3Cpath d='M32 6C16.8 6 7 20 7 41C7 62 16.8 76 32 76C47.2 76 57 62 57 41C57 20 47.2 6 32 6ZM32 72.2C22.8 72.2 17 59.5 17 41C17 22.5 22.8 9.8 32 9.8C41.2 9.8 47 22.5 47 41C47 59.5 41.2 72.2 32 72.2Z' fill='%23df7e26'/%3E%3C/svg%3E" />

  <!-- Fuentes remotas opcionales (no bloquean el render; si estás sin conexión usa los fallbacks de css/variables.css).
       Para 0 peticiones externas en modo 100% offline, elimina estas 3 líneas y añade tus .woff2 en assets/fonts/. -->
  <link id="remote-fonts-preconnect-1" rel="preconnect" href="https://fonts.googleapis.com" />
  <link id="remote-fonts-preconnect-2" rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link id="remote-fonts-link" href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600&family=Montserrat:wght@800;900&family=Playfair+Display:ital,wght@0,400;0,500;0,600;1,400&display=swap" rel="stylesheet" />

  <!-- CSS 1: css/variables.css — Tokens y variables editables del diseño -->
  <style id="mod-variables-css" data-export-path="css/variables.css">
    /* =====================================================================
       CAPÍTULO CERO — VARIABLES DE DISEÑO (css/variables.css)
       Modifica aquí colores, fuentes, radios, sombras y opacidad de efectos.
       Nota: las tripletas RGB (ej. "223 126 38") permiten usar opacidad
       en las clases utilitarias locales (css/utilities.css).
       ===================================================================== */
    :root {
      /* --- Paleta base (Oscuro estudio / Espresso) --- */
      --c-espresso-950: 19 16 13;
      --c-espresso-900: 24 20 16;
      --c-espresso-850: 31 25 20;
      --c-espresso-800: 39 32 25;
      --c-espresso-700: 56 46 36;

      /* --- Color de acento (Cobre metálico) --- */
      --c-copper-400: 235 141 54;
      --c-copper-500: 223 126 38;
      --c-copper-600: 199 105 24;
      --c-copper-700: 156 78 14;

      /* --- Tintas / Textos (Crema editorial) --- */
      --c-cream-50: 245 241 235;
      --c-cream-100: 236 231 223;
      --c-cream-200: 220 212 200;
      --c-cream-300: 191 182 168;
      --c-cream-400: 153 143 130;

      /* --- Fondo principal e imagen opcional de portada --- */
      --bg-main: #161310;
      --hero-bg-image: none;
      --hero-glow-opacity: 0.22;
      --grain-opacity: 0.03;

      /* --- Tipografías con respaldo local para modo sin conexión --- */
      --font-serif: "Playfair Display", Georgia, "Times New Roman", serif;
      --font-display: "Montserrat", "Arial Black", "Helvetica Neue", Arial, sans-serif;
      --font-sans: "Inter", system-ui, -apple-system, "Segoe UI", Roboto, sans-serif;
      --font-mono: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace;

      /* --- Controles del reproductor --- */
      --scrubber-track-bg: #4a3e33;
      --scrubber-height: 3.5px;
      --scrubber-glow: rgba(223, 126, 38, 0.75);

      /* --- Scrollbar --- */
      --scrollbar-track: #14110e;
      --scrollbar-thumb: #362c22;

      /* --- Radios, sombras y transiciones --- */
      --radius-input: 0.75rem;
      --radius-card: 1rem;
      --radius-pill: 9999px;
      --shadow-studio: 0 25px 50px -12px rgba(0, 0, 0, 0.52);
      --ease-default: cubic-bezier(0.4, 0, 0.2, 1);

      /* --- Capas z-index --- */
      --z-base: 10;
      --z-header: 20;
      --z-floating: 30;
      --z-grain: 40;
      --z-modal: 50;
    }

    /* Plantilla opcional para fuentes 100% locales en Termux/Acode:
       1. Guarda los archivos .woff2 dentro de assets/fonts/
       2. Descomenta estos bloques y elimina el enlace remoto de Google Fonts en index.html.

    @font-face {
      font-family: "Playfair Display";
      src: url("../assets/fonts/playfair-display.woff2") format("woff2");
      font-weight: 400 600;
      font-display: swap;
    }
    @font-face {
      font-family: "Montserrat";
      src: url("../assets/fonts/montserrat-black.woff2") format("woff2");
      font-weight: 800 900;
      font-display: swap;
    }
    @font-face {
      font-family: "Inter";
      src: url("../assets/fonts/inter.woff2") format("woff2");
      font-weight: 300 600;
      font-display: swap;
    }
    */
  </style>

  <!-- CSS 2: css/utilities.css — Utilidades locales offline (reemplaza Tailwind CDN) -->
  <style id="mod-utilities-css" data-export-path="css/utilities.css">
    /* =====================================================================
       CAPÍTULO CERO — UTILIDADES OFFLINE (css/utilities.css)
       Reemplaza por completo a cdn.tailwindcss.com para funcionar sin red.
       ===================================================================== */

    /* Preflight / Reset ligero */
    *, ::before, ::after {
      box-sizing: border-box;
      border-width: 0;
      border-style: solid;
      border-color: rgba(255, 255, 255, 0.1);
      --tw-translate-x: 0px;
      --tw-translate-y: 0px;
      --tw-scale-x: 1;
      --tw-scale-y: 1;
      --tw-gradient-from: transparent;
      --tw-gradient-via: transparent;
      --tw-gradient-to: transparent;
    }
    html { line-height: 1.5; -webkit-text-size-adjust: 100%; scroll-behavior: smooth; }
    body { margin: 0; line-height: inherit; }
    h1, h2, h3, h4, h5, h6 { font-size: inherit; font-weight: inherit; margin: 0; }
    p, blockquote, figure, pre { margin: 0; }
    a { color: inherit; text-decoration: none; }
    button, input, optgroup, select, textarea {
      font-family: inherit;
      font-size: 100%;
      font-weight: inherit;
      line-height: inherit;
      color: inherit;
      margin: 0;
      padding: 0;
    }
    button, select { text-transform: none; }
    button, [type="button"], [type="submit"] {
      -webkit-appearance: button;
      appearance: button;
      background-color: transparent;
      background-image: none;
      cursor: pointer;
    }
    img, svg, video, canvas { display: block; vertical-align: middle; }
    img, video { max-width: 100%; height: auto; }
    ol, ul { list-style: none; margin: 0; padding: 0; }
    input::placeholder, textarea::placeholder { opacity: 1; color: rgb(var(--c-cream-400)); }
    code, pre { font-family: var(--font-mono); }
    [hidden] { display: none; }

    /* Display & Layout */
    .block { display: block; }
    .inline { display: inline; }
    .inline-flex { display: inline-flex; }
    .flex { display: flex; }
    .grid { display: grid; }
    .flex-col { flex-direction: column; }
    .flex-row { flex-direction: row; }
    .flex-wrap { flex-wrap: wrap; }
    .flex-1 { flex: 1 1 0%; }
    .flex-shrink-0 { flex-shrink: 0; }
    .items-start { align-items: flex-start; }
    .items-center { align-items: center; }
    .items-end { align-items: flex-end; }
    .justify-center { justify-content: center; }
    .justify-between { justify-content: space-between; }
    .justify-end { justify-content: flex-end; }
    .grid-cols-1 { grid-template-columns: repeat(1, minmax(0, 1fr)); }
    .grid-cols-2 { grid-template-columns: repeat(2, minmax(0, 1fr)); }
    .grid-cols-3 { grid-template-columns: repeat(3, minmax(0, 1fr)); }
    .col-span-2 { grid-column: span 2 / span 2; }
    .hidden { display: none; }

    /* Position & Z-Index */
    .relative { position: relative; }
    .absolute { position: absolute; }
    .fixed { position: fixed; }
    .inset-0 { inset: 0; }
    .top-0 { top: 0; }
    .top-4 { top: 1rem; }
    .top-6 { top: 1.5rem; }
    .top-1\/2 { top: 50%; }
    .right-0 { right: 0; }
    .right-4 { right: 1rem; }
    .bottom-4 { bottom: 1rem; }
    .bottom-20 { bottom: 5rem; }
    .left-1\/2 { left: 50%; }
    .z-10 { z-index: 10; }
    .z-20 { z-index: 20; }
    .z-30 { z-index: 30; }
    .z-40 { z-index: 40; }
    .z-50 { z-index: 50; }

    /* Overflow & Misc */
    .overflow-hidden { overflow: hidden; }
    .overflow-visible { overflow: visible; }
    .overflow-auto { overflow: auto; }
    .overflow-x-auto { overflow-x: auto; }
    .overflow-y-auto { overflow-y: auto; }
    .scroll-smooth { scroll-behavior: smooth; }
    .pointer-events-none { pointer-events: none; }
    .select-none { user-select: none; -webkit-user-select: none; }
    .cursor-pointer { cursor: pointer; }
    .whitespace-nowrap { white-space: nowrap; }
    .whitespace-pre { white-space: pre; }
    .truncate { overflow: hidden; text-overflow: ellipsis; white-space: nowrap; }
    .resize-y { resize: vertical; }
    .object-contain { object-fit: contain; }
    .object-cover { object-fit: cover; }
    .antialiased { -webkit-font-smoothing: antialiased; -moz-osx-font-smoothing: grayscale; }
    .tabular-nums { font-variant-numeric: tabular-nums; }
    .uppercase { text-transform: uppercase; }
    .italic { font-style: italic; }
    .text-left { text-align: left; }
    .text-center { text-align: center; }
    .accent-\[\#df7e26\] { accent-color: rgb(var(--c-copper-500)); }

    /* Sizing */
    .w-1\.5 { width: 0.375rem; }
    .w-2 { width: 0.5rem; }
    .w-3 { width: 0.75rem; }
    .w-3\.5 { width: 0.875rem; }
    .w-4 { width: 1rem; }
    .w-5 { width: 1.25rem; }
    .w-6 { width: 1.5rem; }
    .w-7 { width: 1.75rem; }
    .w-8 { width: 2rem; }
    .w-9 { width: 2.25rem; }
    .w-10 { width: 2.5rem; }
    .w-11 { width: 2.75rem; }
    .w-12 { width: 3rem; }
    .w-14 { width: 3.5rem; }
    .w-16 { width: 4rem; }
    .w-64 { width: 16rem; }
    .w-72 { width: 18rem; }
    .w-full { width: 100%; }
    .w-\[92\%\] { width: 92%; }

    .h-1\.5 { height: 0.375rem; }
    .h-2 { height: 0.5rem; }
    .h-3 { height: 0.75rem; }
    .h-3\.5 { height: 0.875rem; }
    .h-4 { height: 1rem; }
    .h-5 { height: 1.25rem; }
    .h-6 { height: 1.5rem; }
    .h-7 { height: 1.75rem; }
    .h-8 { height: 2rem; }
    .h-9 { height: 2.25rem; }
    .h-12 { height: 3rem; }
    .h-14 { height: 3.5rem; }
    .h-16 { height: 4rem; }
    .h-36 { height: 9rem; }
    .h-44 { height: 11rem; }
    .h-56 { height: 14rem; }
    .h-auto { height: auto; }
    .h-full { height: 100%; }
    .h-\[1px\] { height: 1px; }
    .h-\[3\.5px\] { height: var(--scrubber-height); }

    .min-w-0 { min-width: 0; }
    .min-h-0 { min-height: 0; }
    .min-h-screen { min-height: 100vh; min-height: 100dvh; }
    .max-w-\[180px\] { max-width: 180px; }
    .max-w-\[340px\] { max-width: 340px; }
    .max-w-\[360px\] { max-width: 360px; }
    .max-w-\[460px\] { max-width: 460px; }
    .max-w-sm { max-width: 24rem; }
    .max-w-md { max-width: 28rem; }
    .max-w-lg { max-width: 32rem; }
    .max-w-xl { max-width: 36rem; }
    .max-w-2xl { max-width: 42rem; }
    .max-w-3xl { max-width: 48rem; }
    .max-w-4xl { max-width: 56rem; }
    .max-w-5xl { max-width: 64rem; }
    .max-h-44 { max-height: 11rem; }
    .max-h-80 { max-height: 20rem; }
    .max-h-\[90vh\] { max-height: 90vh; }

    /* Spacing */
    .mx-auto { margin-left: auto; margin-right: auto; }
    .my-1 { margin-top: 0.25rem; margin-bottom: 0.25rem; }
    .my-auto { margin-top: auto; margin-bottom: auto; }
    .mt-0\.5 { margin-top: 0.125rem; }
    .mt-1 { margin-top: 0.25rem; }
    .mt-2 { margin-top: 0.5rem; }
    .mt-3 { margin-top: 0.75rem; }
    .mt-4 { margin-top: 1rem; }
    .mt-5 { margin-top: 1.25rem; }
    .mt-6 { margin-top: 1.5rem; }
    .mt-7 { margin-top: 1.75rem; }
    .mt-10 { margin-top: 2.5rem; }
    .mt-16 { margin-top: 4rem; }
    .mt-20 { margin-top: 5rem; }
    .mb-1 { margin-bottom: 0.25rem; }
    .mb-2 { margin-bottom: 0.5rem; }
    .mb-2\.5 { margin-bottom: 0.625rem; }
    .mb-3 { margin-bottom: 0.75rem; }
    .mb-3\.5 { margin-bottom: 0.875rem; }
    .mb-4 { margin-bottom: 1rem; }
    .mb-5 { margin-bottom: 1.25rem; }
    .mb-8 { margin-bottom: 2rem; }
    .\!mb-0 { margin-bottom: 0 !important; }
    .\!mb-1 { margin-bottom: 0.25rem !important; }
    .ml-0\.5 { margin-left: 0.125rem; }
    .-ml-2\.5 { margin-left: -0.625rem; }
    .-mr-2\.5 { margin-right: -0.625rem; }

    .p-1\.5 { padding: 0.375rem; }
    .p-2 { padding: 0.5rem; }
    .p-2\.5 { padding: 0.625rem; }
    .p-3 { padding: 0.75rem; }
    .p-3\.5 { padding: 0.875rem; }
    .p-4 { padding: 1rem; }
    .p-5 { padding: 1.25rem; }
    .p-6 { padding: 1.5rem; }
    .p-8 { padding: 2rem; }
    .px-2 { padding-left: 0.5rem; padding-right: 0.5rem; }
    .px-2\.5 { padding-left: 0.625rem; padding-right: 0.625rem; }
    .px-3 { padding-left: 0.75rem; padding-right: 0.75rem; }
    .px-3\.5 { padding-left: 0.875rem; padding-right: 0.875rem; }
    .px-4 { padding-left: 1rem; padding-right: 1rem; }
    .px-5 { padding-left: 1.25rem; padding-right: 1.25rem; }
    .px-6 { padding-left: 1.5rem; padding-right: 1.5rem; }
    .py-0\.5 { padding-top: 0.125rem; padding-bottom: 0.125rem; }
    .py-1 { padding-top: 0.25rem; padding-bottom: 0.25rem; }
    .py-1\.5 { padding-top: 0.375rem; padding-bottom: 0.375rem; }
    .py-2 { padding-top: 0.5rem; padding-bottom: 0.5rem; }
    .py-2\.5 { padding-top: 0.625rem; padding-bottom: 0.625rem; }
    .py-3 { padding-top: 0.75rem; padding-bottom: 0.75rem; }
    .py-4 { padding-top: 1rem; padding-bottom: 1rem; }
    .py-6 { padding-top: 1.5rem; padding-bottom: 1.5rem; }
    .py-16 { padding-top: 4rem; padding-bottom: 4rem; }
    .pt-1 { padding-top: 0.25rem; }
    .pt-2 { padding-top: 0.5rem; }
    .pt-3 { padding-top: 0.75rem; }
    .pt-4 { padding-top: 1rem; }
    .pt-6 { padding-top: 1.5rem; }
    .pt-8 { padding-top: 2rem; }
    .pt-14 { padding-top: 3.5rem; }
    .pb-2 { padding-bottom: 0.5rem; }
    .pb-5 { padding-bottom: 1.25rem; }
    .pb-6 { padding-bottom: 1.5rem; }
    .pb-10 { padding-bottom: 2.5rem; }
    .pl-4 { padding-left: 1rem; }

    .gap-1\.5 { gap: 0.375rem; }
    .gap-2 { gap: 0.5rem; }
    .gap-2\.5 { gap: 0.625rem; }
    .gap-3 { gap: 0.75rem; }
    .gap-3\.5 { gap: 0.875rem; }
    .gap-4 { gap: 1rem; }
    .gap-5 { gap: 1.25rem; }
    .gap-6 { gap: 1.5rem; }
    .gap-7 { gap: 1.75rem; }
    .gap-8 { gap: 2rem; }

    .space-y-1 > :not([hidden]) ~ :not([hidden]) { margin-top: 0.25rem; }
    .space-y-1\.5 > :not([hidden]) ~ :not([hidden]) { margin-top: 0.375rem; }
    .space-y-2 > :not([hidden]) ~ :not([hidden]) { margin-top: 0.5rem; }
    .space-y-2\.5 > :not([hidden]) ~ :not([hidden]) { margin-top: 0.625rem; }
    .space-y-3 > :not([hidden]) ~ :not([hidden]) { margin-top: 0.75rem; }
    .space-y-3\.5 > :not([hidden]) ~ :not([hidden]) { margin-top: 0.875rem; }
    .space-y-4 > :not([hidden]) ~ :not([hidden]) { margin-top: 1rem; }
    .space-y-5 > :not([hidden]) ~ :not([hidden]) { margin-top: 1.25rem; }
    .space-y-6 > :not([hidden]) ~ :not([hidden]) { margin-top: 1.5rem; }

    /* Typography */
    .font-serif { font-family: var(--font-serif); }
    .font-display { font-family: var(--font-display); }
    .font-sans { font-family: var(--font-sans); }
    .font-mono { font-family: var(--font-mono); }
    .font-normal { font-weight: 400; }
    .font-medium { font-weight: 500; }
    .font-semibold { font-weight: 600; }

    .text-\[10px\] { font-size: 10px; line-height: 1.3; }
    .text-\[11px\] { font-size: 11px; line-height: 1.4; }
    .text-xs { font-size: 0.75rem; line-height: 1rem; }
    .text-sm { font-size: 0.875rem; line-height: 1.25rem; }
    .text-\[15px\] { font-size: 15px; line-height: 1.48; }
    .text-base { font-size: 1rem; line-height: 1.5rem; }
    .text-lg { font-size: 1.125rem; line-height: 1.75rem; }
    .text-xl { font-size: 1.25rem; line-height: 1.75rem; }
    .text-\[21px\] { font-size: 21px; line-height: 1.3; }
    .text-2xl { font-size: 1.5rem; line-height: 2rem; }
    .text-3xl { font-size: 1.875rem; line-height: 2.25rem; }
    .text-4xl { font-size: 2.25rem; line-height: 2.5rem; }

    .leading-tight { line-height: 1.25; }
    .leading-snug { line-height: 1.375; }
    .leading-relaxed { line-height: 1.625; }
    .leading-\[1\.48\] { line-height: 1.48; }
    .leading-\[1\.8\] { line-height: 1.8; }

    .tracking-\[-0\.01em\] { letter-spacing: -0.01em; }
    .tracking-wide { letter-spacing: 0.025em; }
    .tracking-widest { letter-spacing: 0.1em; }
    .tracking-\[0\.2em\] { letter-spacing: 0.2em; }
    .tracking-\[0\.22em\] { letter-spacing: 0.22em; }

    /* Text Colors */
    .text-white { color: #ffffff; }
    .text-espresso-950 { color: rgb(var(--c-espresso-950)); }
    .text-cream-50 { color: rgb(var(--c-cream-50)); }
    .text-cream-100 { color: rgb(var(--c-cream-100)); }
    .text-cream-100\/85 { color: rgb(var(--c-cream-100) / 0.85); }
    .text-cream-100\/90 { color: rgb(var(--c-cream-100) / 0.9); }
    .text-cream-100\/95 { color: rgb(var(--c-cream-100) / 0.95); }
    .text-cream-200 { color: rgb(var(--c-cream-200)); }
    .text-cream-300 { color: rgb(var(--c-cream-300)); }
    .text-cream-300\/90 { color: rgb(var(--c-cream-300) / 0.9); }
    .text-cream-400 { color: rgb(var(--c-cream-400)); }
    .text-cream-400\/75 { color: rgb(var(--c-cream-400) / 0.75); }
    .text-cream-400\/80 { color: rgb(var(--c-cream-400) / 0.8); }
    .text-copper-300 { color: rgb(var(--c-copper-400)); }
    .text-copper-400 { color: rgb(var(--c-copper-400)); }
    .text-copper-400\/90 { color: rgb(var(--c-copper-400) / 0.9); }
    .text-copper-500 { color: rgb(var(--c-copper-500)); }
    .text-red-200 { color: #fecaca; }
    .text-red-300 { color: #fca5a5; }
    .text-red-300\/90 { color: rgba(252, 165, 165, 0.9); }
    .text-emerald-300 { color: #6ee7b7; }
    .text-sky-300 { color: #7dd3fc; }
    .text-amber-300 { color: #fcd34d; }

    /* Background Colors */
    .bg-transparent { background-color: transparent; }
    .bg-black\/55 { background-color: rgba(0, 0, 0, 0.55); }
    .bg-black\/70 { background-color: rgba(0, 0, 0, 0.7); }
    .bg-black\/80 { background-color: rgba(0, 0, 0, 0.8); }
    .bg-white\/5 { background-color: rgba(255, 255, 255, 0.05); }
    .bg-white\/10 { background-color: rgba(255, 255, 255, 0.1); }
    .bg-white\/\[0\.04\] { background-color: rgba(255, 255, 255, 0.04); }
    .bg-espresso-800 { background-color: rgb(var(--c-espresso-800)); }
    .bg-espresso-800\/95 { background-color: rgb(var(--c-espresso-800) / 0.95); }
    .bg-espresso-900 { background-color: rgb(var(--c-espresso-900)); }
    .bg-espresso-900\/50 { background-color: rgb(var(--c-espresso-900) / 0.5); }
    .bg-espresso-900\/60 { background-color: rgb(var(--c-espresso-900) / 0.6); }
    .bg-espresso-900\/80 { background-color: rgb(var(--c-espresso-900) / 0.8); }
    .bg-espresso-900\/85 { background-color: rgb(var(--c-espresso-900) / 0.85); }
    .bg-espresso-900\/95 { background-color: rgb(var(--c-espresso-900) / 0.95); }
    .bg-espresso-950 { background-color: rgb(var(--c-espresso-950)); }
    .bg-espresso-950\/20 { background-color: rgb(var(--c-espresso-950) / 0.2); }
    .bg-espresso-950\/30 { background-color: rgb(var(--c-espresso-950) / 0.3); }
    .bg-espresso-950\/40 { background-color: rgb(var(--c-espresso-950) / 0.4); }
    .bg-espresso-950\/60 { background-color: rgb(var(--c-espresso-950) / 0.6); }
    .bg-espresso-950\/75 { background-color: rgb(var(--c-espresso-950) / 0.75); }
    .bg-espresso-950\/80 { background-color: rgb(var(--c-espresso-950) / 0.8); }
    .bg-espresso-950\/90 { background-color: rgb(var(--c-espresso-950) / 0.9); }
    .bg-copper-400 { background-color: rgb(var(--c-copper-400)); }
    .bg-copper-500 { background-color: rgb(var(--c-copper-500)); }
    .bg-copper-500\/15 { background-color: rgb(var(--c-copper-500) / 0.15); }
    .bg-copper-500\/20 { background-color: rgb(var(--c-copper-500) / 0.2); }
    .bg-emerald-500\/20 { background-color: rgba(16, 185, 129, 0.2); }
    .bg-red-500 { background-color: #ef4444; }
    .bg-red-500\/20 { background-color: rgba(239, 68, 68, 0.2); }
    .bg-\[\#4a3e33\] { background-color: var(--scrubber-track-bg); }

    /* Gradients */
    .bg-gradient-to-br {
      background-image: linear-gradient(to bottom right, var(--tw-gradient-from), var(--tw-gradient-via), var(--tw-gradient-to));
    }
    .from-espresso-850 { --tw-gradient-from: rgb(var(--c-espresso-850)); }
    .via-espresso-900 { --tw-gradient-via: rgb(var(--c-espresso-900)); }
    .to-espresso-950 { --tw-gradient-to: rgb(var(--c-espresso-950)); }

    /* Borders & Radius */
    .border { border-width: 1px; }
    .border-0 { border-width: 0; }
    .border-t { border-top-width: 1px; }
    .border-b { border-bottom-width: 1px; }
    .border-l { border-left-width: 1px; }
    .border-l-2 { border-left-width: 2px; }
    .border-\[1\.75px\] { border-width: 1.75px; }
    .border-transparent { border-color: transparent; }
    .border-white\/10 { border-color: rgba(255, 255, 255, 0.1); }
    .border-white\/15 { border-color: rgba(255, 255, 255, 0.15); }
    .border-white\/\[0\.06\] { border-color: rgba(255, 255, 255, 0.06); }
    .border-white\/\[0\.07\] { border-color: rgba(255, 255, 255, 0.07); }
    .border-white\/\[0\.08\] { border-color: rgba(255, 255, 255, 0.08); }
    .border-copper-500 { border-color: rgb(var(--c-copper-500)); }
    .border-copper-500\/20 { border-color: rgb(var(--c-copper-500) / 0.2); }
    .border-copper-500\/25 { border-color: rgb(var(--c-copper-500) / 0.25); }
    .border-copper-500\/30 { border-color: rgb(var(--c-copper-500) / 0.3); }
    .border-copper-500\/35 { border-color: rgb(var(--c-copper-500) / 0.35); }
    .border-copper-500\/40 { border-color: rgb(var(--c-copper-500) / 0.4); }
    .border-copper-500\/45 { border-color: rgb(var(--c-copper-500) / 0.45); }
    .border-copper-500\/50 { border-color: rgb(var(--c-copper-500) / 0.5); }
    .border-red-500\/35 { border-color: rgba(239, 68, 68, 0.35); }

    .rounded { border-radius: 0.25rem; }
    .rounded-lg { border-radius: 0.5rem; }
    .rounded-xl { border-radius: var(--radius-input); }
    .rounded-2xl { border-radius: var(--radius-card); }
    .rounded-full { border-radius: var(--radius-pill); }

    /* Effects */
    .shadow-md { box-shadow: 0 4px 6px -1px rgba(0, 0, 0, 0.3), 0 2px 4px -2px rgba(0, 0, 0, 0.2); }
    .shadow-lg { box-shadow: 0 10px 15px -3px rgba(0, 0, 0, 0.35), 0 4px 6px -4px rgba(0, 0, 0, 0.25); }
    .shadow-xl { box-shadow: 0 20px 25px -5px rgba(0, 0, 0, 0.42), 0 8px 10px -6px rgba(0, 0, 0, 0.32); }
    .shadow-2xl { box-shadow: var(--shadow-studio); }
    .backdrop-blur-sm { backdrop-filter: blur(4px); -webkit-backdrop-filter: blur(4px); }
    .backdrop-blur-md { backdrop-filter: blur(12px); -webkit-backdrop-filter: blur(12px); }
    .opacity-0 { opacity: 0; }
    .opacity-60 { opacity: 0.6; }
    .opacity-100 { opacity: 1; }

    /* Transforms (composable via CSS custom properties) */
    .-translate-x-1\/2,
    .-translate-y-1\/2,
    .-translate-y-20,
    .translate-x-full,
    .translate-y-0,
    .translate-y-24,
    .scale-110,
    .group:hover .group-hover\:scale-105 {
      transform: translate(var(--tw-translate-x), var(--tw-translate-y)) scaleX(var(--tw-scale-x)) scaleY(var(--tw-scale-y));
    }
    .-translate-x-1\/2 { --tw-translate-x: -50%; }
    .-translate-y-1\/2 { --tw-translate-y: -50%; }
    .-translate-y-20 { --tw-translate-y: -5rem; }
    .translate-x-full { --tw-translate-x: 100%; }
    .translate-y-0 { --tw-translate-y: 0px; }
    .translate-y-24 { --tw-translate-y: 6rem; }
    .scale-110 { --tw-scale-x: 1.1; --tw-scale-y: 1.1; }
    .group:hover .group-hover\:scale-105 { --tw-scale-x: 1.05; --tw-scale-y: 1.05; }

    /* Transitions */
    .transition-all { transition-property: all; transition-timing-function: var(--ease-default); transition-duration: 150ms; }
    .transition-colors { transition-property: color, background-color, border-color, text-decoration-color, fill, stroke; transition-timing-function: var(--ease-default); transition-duration: 150ms; }
    .transition-opacity { transition-property: opacity; transition-timing-function: var(--ease-default); transition-duration: 150ms; }
    .transition-transform { transition-property: transform; transition-timing-function: var(--ease-default); transition-duration: 150ms; }
    .transition-\[width\] { transition-property: width; transition-timing-function: var(--ease-default); transition-duration: 150ms; }
    .duration-100 { transition-duration: 100ms; }
    .duration-150 { transition-duration: 150ms; }
    .duration-200 { transition-duration: 200ms; }
    .duration-300 { transition-duration: 300ms; }

    /* Animations */
    @keyframes ccPulse {
      0%, 100% { opacity: 1; }
      50% { opacity: 0.45; }
    }
    @keyframes ccBounce {
      0%, 100% { transform: translateY(-18%); animation-timing-function: cubic-bezier(0.8, 0, 1, 1); }
      50% { transform: translateY(0); animation-timing-function: cubic-bezier(0, 0, 0.2, 1); }
    }
    .animate-pulse { animation: ccPulse 2s cubic-bezier(0.4, 0, 0.6, 1) infinite; }
    .animate-bounce { animation: ccBounce 1.15s infinite; }

    /* Hover, Focus & Selection States */
    .hover\:bg-white\/5:hover { background-color: rgba(255, 255, 255, 0.05); }
    .hover\:bg-white\/10:hover { background-color: rgba(255, 255, 255, 0.1); }
    .hover\:bg-espresso-800:hover { background-color: rgb(var(--c-espresso-800)); }
    .hover\:bg-espresso-950\/35:hover { background-color: rgb(var(--c-espresso-950) / 0.35); }
    .hover\:bg-copper-400:hover { background-color: rgb(var(--c-copper-400)); }
    .hover\:bg-copper-500\/15:hover { background-color: rgb(var(--c-copper-500) / 0.15); }
    .hover\:bg-copper-500\/20:hover { background-color: rgb(var(--c-copper-500) / 0.2); }
    .hover\:bg-copper-500\/25:hover { background-color: rgb(var(--c-copper-500) / 0.25); }
    .hover\:bg-copper-500\/30:hover { background-color: rgb(var(--c-copper-500) / 0.3); }
    .hover\:bg-red-500\/10:hover { background-color: rgba(239, 68, 68, 0.1); }
    .hover\:bg-red-500\/20:hover { background-color: rgba(239, 68, 68, 0.2); }

    .hover\:text-cream-50:hover { color: rgb(var(--c-cream-50)); }
    .hover\:text-cream-100:hover { color: rgb(var(--c-cream-100)); }
    .hover\:text-copper-300:hover { color: rgb(var(--c-copper-400)); }
    .hover\:text-copper-400:hover { color: rgb(var(--c-copper-400)); }
    .hover\:text-red-200:hover { color: #fecaca; }
    .group:hover .group-hover\:text-copper-400 { color: rgb(var(--c-copper-400)); }

    .hover\:border-copper-500\/45:hover { border-color: rgb(var(--c-copper-500) / 0.45); }
    .hover\:border-copper-500\/50:hover { border-color: rgb(var(--c-copper-500) / 0.5); }
    .hover\:opacity-100:hover { opacity: 1; }
    .hover\:underline:hover { text-decoration: underline; }

    .focus\:outline-none:focus { outline: 2px solid transparent; outline-offset: 2px; }
    .focus\:border-copper-500:focus { border-color: rgb(var(--c-copper-500)); }
    .placeholder\:text-cream-400::placeholder { color: rgb(var(--c-cream-400)); }
    .selection\:bg-copper-500\/30 ::selection { background-color: rgb(var(--c-copper-500) / 0.3); }
    .selection\:bg-copper-500\/30::selection { background-color: rgb(var(--c-copper-500) / 0.3); }
    .selection\:text-cream-50 ::selection { color: rgb(var(--c-cream-50)); }
    .selection\:text-cream-50::selection { color: rgb(var(--c-cream-50)); }

    /* Responsive Breakpoint: sm (>= 640px) */
    @media (min-width: 640px) {
      .sm\:inline { display: inline; }
      .sm\:inline-flex { display: inline-flex; }
      .sm\:flex-row { flex-direction: row; }
      .sm\:items-center { align-items: center; }
      .sm\:items-end { align-items: flex-end; }
      .sm\:grid-cols-2 { grid-template-columns: repeat(2, minmax(0, 1fr)); }
      .sm\:grid-cols-3 { grid-template-columns: repeat(3, minmax(0, 1fr)); }
      .sm\:col-span-1 { grid-column: span 1 / span 1; }
      .sm\:p-6 { padding: 1.5rem; }
      .sm\:p-10 { padding: 2.5rem; }
      .sm\:px-10 { padding-left: 2.5rem; padding-right: 2.5rem; }
      .sm\:py-4 { padding-top: 1rem; padding-bottom: 1rem; }
      .sm\:py-8 { padding-top: 2rem; padding-bottom: 2rem; }
      .sm\:py-24 { padding-top: 6rem; padding-bottom: 6rem; }
      .sm\:pb-4 { padding-bottom: 1rem; }
      .sm\:mt-4 { margin-top: 1rem; }
      .sm\:mb-4 { margin-bottom: 1rem; }
      .sm\:gap-8 { gap: 2rem; }
      .sm\:gap-9 { gap: 2.25rem; }
      .sm\:w-6 { width: 1.5rem; }
      .sm\:h-6 { height: 1.5rem; }
      .sm\:w-7 { width: 1.75rem; }
      .sm\:h-7 { height: 1.75rem; }
      .sm\:w-12 { width: 3rem; }
      .sm\:w-14 { width: 3.5rem; }
      .sm\:h-16 { height: 4rem; }
      .sm\:w-16 { width: 4rem; }
      .sm\:w-40 { width: 10rem; }
      .sm\:w-64 { width: 16rem; }
      .sm\:w-80 { width: 20rem; }
      .sm\:w-\[500px\] { width: 500px; }
      .sm\:h-72 { height: 18rem; }
      .sm\:max-w-\[490px\] { max-width: 490px; }
      .sm\:max-w-\[520px\] { max-width: 520px; }
      .sm\:max-w-\[540px\] { max-width: 540px; }
      .sm\:bottom-5 { bottom: 1.25rem; }
      .sm\:text-xs { font-size: 0.75rem; line-height: 1rem; }
      .sm\:text-sm { font-size: 0.875rem; line-height: 1.25rem; }
      .sm\:text-base { font-size: 1rem; line-height: 1.5rem; }
      .sm\:text-lg { font-size: 1.125rem; line-height: 1.75rem; }
      .sm\:text-\[19px\] { font-size: 19px; line-height: 1.48; }
      .sm\:text-2xl { font-size: 1.5rem; line-height: 2rem; }
      .sm\:text-\[27px\] { font-size: 27px; line-height: 1.3; }
      .sm\:text-3xl { font-size: 1.875rem; line-height: 2.25rem; }
      .sm\:text-4xl { font-size: 2.25rem; line-height: 2.5rem; }
    }

    /* Responsive Breakpoint: md (>= 768px) */
    @media (min-width: 768px) {
      .md\:flex-row { flex-direction: row; }
      .md\:items-end { align-items: flex-end; }
      .md\:grid-cols-2 { grid-template-columns: repeat(2, minmax(0, 1fr)); }
      .md\:col-span-2 { grid-column: span 2 / span 2; }
      .md\:w-64 { width: 16rem; }
      .md\:max-w-\[540px\] { max-width: 540px; }
      .md\:max-h-none { max-height: none; }
      .md\:border-b-0 { border-bottom-width: 0; }
      .md\:border-r { border-right-width: 1px; }
      .md\:text-\[21px\] { font-size: 21px; line-height: 1.48; }
      .md\:text-\[31px\] { font-size: 31px; line-height: 1.25; }
      .md\:text-\[42px\] { font-size: 42px; line-height: 1.15; }
    }

    /* Responsive Breakpoint: lg (>= 1024px) */
    @media (min-width: 1024px) {
      .lg\:flex-row { flex-direction: row; }
      .lg\:items-center { align-items: center; }
      .lg\:grid-cols-1 { grid-template-columns: repeat(1, minmax(0, 1fr)); }
      .lg\:grid-cols-12 { grid-template-columns: repeat(12, minmax(0, 1fr)); }
      .lg\:col-span-5 { grid-column: span 5 / span 5; }
      .lg\:col-span-7 { grid-column: span 7 / span 7; }
      .lg\:w-auto { width: auto; }
      .lg\:w-72 { width: 18rem; }
      .lg\:w-\[560px\] { width: 560px; }
    }
  </style>

  <!-- CSS 3: css/styles.css — Efectos de estudio, reproductor y panel admin -->
  <style id="app-styles" data-export-path="css/styles.css">
    /* Base background matching the warm dark studio tone of the reference */
    body {
      background-color: var(--bg-main);
      color: rgb(var(--c-cream-100));
      font-family: var(--font-sans);
      overflow-x: hidden;
    }

    /* Warm radial studio glow behind the hero centerpiece (supports custom uploaded background) */
    .hero-studio-bg {
      background-color: var(--bg-main);
      background-image:
        radial-gradient(circle at 50% 42%, rgb(var(--c-copper-600) / var(--hero-glow-opacity)) 0%, rgb(var(--c-espresso-900) / 0.72) 45%, rgb(var(--c-espresso-950) / 0.96) 86%),
        var(--hero-bg-image);
      background-size: cover;
      background-position: center;
    }

    /* Subtle analog film grain overlay for warm editorial depth */
    .studio-grain::before {
      content: "";
      position: fixed;
      inset: 0;
      pointer-events: none;
      z-index: var(--z-grain);
      opacity: var(--grain-opacity);
      background-image: url("data:image/svg+xml,%3Csvg viewBox='0 0 200 200' xmlns='http://www.w3.org/2000/svg'%3E%3Cfilter id='noiseFilter'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='0.85' numOctaves='3' stitchTiles='stitch'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23noiseFilter)'/%3E%3C/svg%3E");
    }

    /* Custom subtle scrollbar */
    ::-webkit-scrollbar {
      width: 8px;
      height: 8px;
    }
    ::-webkit-scrollbar-track {
      background: var(--scrollbar-track);
    }
    ::-webkit-scrollbar-thumb {
      background: var(--scrollbar-thumb);
      border-radius: var(--radius-pill);
    }
    ::-webkit-scrollbar-thumb:hover {
      background: rgb(var(--c-copper-500));
    }

    /* Interactive audio scrubber hover & active state */
    .scrubber-track:hover .scrubber-thumb {
      --tw-scale-x: 1.25;
      --tw-scale-y: 1.25;
      box-shadow: 0 0 14px var(--scrubber-glow);
    }

    /* Gentle breathing glow on active play button */
    @keyframes pulseRing {
      0%, 100% {
        box-shadow: 0 0 0 0 rgb(var(--c-copper-500) / 0.28);
      }
      50% {
        box-shadow: 0 0 0 8px rgb(var(--c-copper-500) / 0);
      }
    }
    .play-ring-active {
      animation: pulseRing 2.6s infinite ease-in-out;
    }

    /* Direct Click-to-Edit Highlight Mode */
    body.edit-mode-active [data-edit-tab] {
      position: relative;
      cursor: pointer !important;
      outline: 1.5px dashed rgb(var(--c-copper-500) / 0.65);
      outline-offset: 4px;
      border-radius: 6px;
      transition: outline-color 0.2s, background-color 0.2s;
    }
    body.edit-mode-active [data-edit-tab]:hover {
      outline-color: rgb(var(--c-copper-400));
      background-color: rgb(var(--c-copper-500) / 0.08);
    }

    /* Subtle pulse highlight when jumping to an input field inside Admin Panel */
    @keyframes fieldHighlight {
      0% { box-shadow: 0 0 0 3px rgb(var(--c-copper-400) / 0.85); }
      100% { box-shadow: 0 0 0 0 rgb(var(--c-copper-400) / 0); }
    }
    .admin-field-focus {
      animation: fieldHighlight 1.3s ease-out;
    }

    /* Styled inputs inside Admin Panel */
    .admin-input {
      width: 100%;
      border-radius: var(--radius-input);
      background-color: rgb(var(--c-espresso-950));
      border: 1px solid rgba(255, 255, 255, 0.14);
      padding: 0.6rem 0.85rem;
      font-size: 0.8125rem;
      color: rgb(var(--c-cream-50));
      transition: border-color 0.2s, box-shadow 0.2s;
    }
    .admin-input:focus {
      outline: none;
      border-color: rgb(var(--c-copper-500));
      box-shadow: 0 0 0 2px rgb(var(--c-copper-500) / 0.2);
    }
    .admin-label {
      display: block;
      font-size: 0.6875rem;
      font-weight: 500;
      text-transform: uppercase;
      letter-spacing: 0.1em;
      color: rgb(var(--c-cream-300));
      margin-bottom: 0.35rem;
    }

    /* Theme preset swatch buttons */
    .preset-chip {
      padding: 0.375rem 0.75rem;
      border-radius: var(--radius-pill);
      font-size: 11px;
      font-weight: 500;
      border: 1px solid rgba(255, 255, 255, 0.15);
      transition: border-color 0.2s, transform 0.15s;
    }
    .preset-chip:hover {
      border-color: currentColor;
      transform: translateY(-1px);
    }

    /* Hide all editor / admin UI from public visitors until unlocked */
    body:not(.admin-unlocked) .admin-only-ui {
      display: none !important;
    }
    body:not(.admin-unlocked) #admin-panel,
    body:not(.admin-unlocked) #code-explorer-modal {
      visibility: hidden;
      pointer-events: none;
    }
  </style>
</head>
<body class="studio-grain antialiased selection:bg-copper-500/30 selection:text-cream-50">

  <!-- ===================================================================== -->
  <!-- HERO SECTION: EXACT VISUAL REPLICA OF "CAPÍTULO CERO" PODCAST COVER   -->
  <!-- ===================================================================== -->
  <section id="hero-player" class="hero-studio-bg relative min-h-screen w-full flex flex-col justify-between px-5 sm:px-10 py-6 sm:py-8">

    <!-- Top Navigation Bar (Heart Left | Capítulo Cero Emblem Center | Dots Right) -->
    <header class="w-full max-w-5xl mx-auto flex items-start justify-between z-20">
      <!-- Left Heart / Favorite Button -->
      <button
        id="hero-like-btn"
        type="button"
        aria-label="Guardar en favoritos"
        class="p-2.5 -ml-2.5 rounded-full text-cream-100/90 hover:text-copper-400 hover:bg-white/5 transition-all duration-200 focus:outline-none"
      >
        <svg id="hero-heart-icon" class="w-6 h-6 sm:w-7 sm:h-7 transition-transform duration-200" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.6" stroke-linecap="round" stroke-linejoin="round">
          <path d="M20.84 4.61a5.5 5.5 0 0 0-7.78 0L12 5.67l-1.06-1.06a5.5 5.5 0 0 0-7.78 7.78l1.06 1.06L12 21.23l7.78-7.78 1.06-1.06a5.5 5.5 0 0 0 0-7.78z"></path>
        </svg>
      </button>

      <!-- Center Brand Logo: Oval "0" with Open Book Silhouette + "Capítulo Cero" -->
      <a id="brand-logo-link" href="#hero-player" data-edit-tab="hero" data-edit-focus="adm-brand-name" class="flex flex-col items-center group focus:outline-none select-none mt-0.5">
        <img id="brand-logo-img" src="" alt="Logotipo" class="hidden w-12 h-14 sm:w-14 sm:h-16 object-contain rounded-lg transition-transform duration-300 group-hover:scale-105" />
        <svg id="brand-logo-svg" class="w-11 h-14 sm:w-12 sm:h-16 transition-transform duration-300 group-hover:scale-105" viewBox="0 0 64 82" fill="none" xmlns="http://www.w3.org/2000/svg">
          <path
            id="brand-logo-outer-path"
            d="M32 4C16.2 4 6 18.6 6 41C6 63.4 16.2 78 32 78C47.8 78 58 63.4 58 41C58 18.6 47.8 4 32 4ZM32 74.2C22.4 74.2 16.5 60.8 16.5 41C16.5 21.2 22.4 7.8 32 7.8C41.6 7.8 47.5 21.2 47.5 41C47.5 60.8 41.6 74.2 32 74.2Z"
            fill="#df7e26"
          />
          <path
            id="brand-logo-page-left"
            d="M17.5 25.5C22.5 23.2 28.2 24.4 31.5 27.6V57.2C27.8 54.4 22.2 53.5 17.5 55.2V25.5Z"
            stroke="#df7e26"
            stroke-width="1.35"
            fill="none"
          />
          <path
            id="brand-logo-page-right"
            d="M46.5 25.5C41.5 23.2 35.8 24.4 32.5 27.6V57.2C36.2 54.4 41.8 53.5 46.5 55.2V25.5Z"
            stroke="#df7e26"
            stroke-width="1.35"
            fill="none"
          />
          <path
            id="brand-logo-leaves"
            d="M17.2 56.5C22.4 54.2 28.2 55.2 32 58.6C35.8 55.2 41.6 54.2 46.8 56.5L45.2 60.2C40.6 58.3 35.5 59.1 32 62C28.5 59.1 23.4 58.3 18.8 60.2L17.2 56.5Z"
            fill="#df7e26"
          />
        </svg>
        <span id="brand-logo-name" class="font-serif text-cream-100 text-base sm:text-lg tracking-wide mt-1">
          Capítulo Cero
        </span>
      </a>

      <!-- Right Three-Dots Menu Button -->
      <button
        id="menu-toggle-btn"
        type="button"
        aria-label="Abrir menú de navegación"
        class="p-2.5 -mr-2.5 rounded-full text-cream-100/90 hover:text-copper-400 hover:bg-white/5 transition-all duration-200 focus:outline-none"
      >
        <svg class="w-6 h-6 sm:w-7 sm:h-7" viewBox="0 0 24 24" fill="currentColor">
          <circle cx="5" cy="12" r="1.75" />
          <circle cx="12" cy="12" r="1.75" />
          <circle cx="19" cy="12" r="1.75" />
        </svg>
      </button>
    </header>

    <!-- Centerpiece Visual: Eyebrow + "POD CAST" + Vintage Studio Microphone + Subtitle -->
    <main class="w-full max-w-4xl mx-auto flex flex-col items-center text-center my-auto py-3 sm:py-4 z-10">

      <!-- Eyebrow Serif Headline -->
      <h1 id="hero-eyebrow" data-edit-tab="hero" data-edit-focus="adm-hero-eyebrow" class="font-serif text-cream-50 text-[21px] sm:text-[27px] md:text-[31px] font-normal tracking-[-0.01em] leading-snug mb-3 sm:mb-4 px-2">
        Empieza de nuevo escuchando nuestro
      </h1>

      <!-- Locked-Proportion Vector Composition: Offset Copper Outlines + Solid Bone "POD CAST" + Detailed Copper/Black Microphone -->
      <div data-edit-tab="hero" data-edit-focus="adm-hero-word1" class="w-full max-w-[360px] sm:max-w-[490px] md:max-w-[540px] mx-auto select-none my-1">
        <svg viewBox="0 0 640 420" class="w-full h-auto overflow-visible" role="img" aria-label="Podcast Capítulo Cero">
          <defs>
            <linearGradient id="copperHorizontal" x1="0%" y1="0%" x2="100%" y2="0%">
              <stop offset="0%" stop-color="#6b3410" />
              <stop offset="18%" stop-color="#d47628" />
              <stop offset="36%" stop-color="#f7b472" />
              <stop offset="52%" stop-color="#c4631b" />
              <stop offset="76%" stop-color="#f09d54" />
              <stop offset="92%" stop-color="#8a4414" />
              <stop offset="100%" stop-color="#4d2308" />
            </linearGradient>

            <linearGradient id="copperVertical" x1="0%" y1="0%" x2="0%" y2="100%">
              <stop offset="0%" stop-color="#f3a65d" />
              <stop offset="45%" stop-color="#c9681e" />
              <stop offset="80%" stop-color="#7c3b0e" />
              <stop offset="100%" stop-color="#e38838" />
            </linearGradient>

            <linearGradient id="matteBlackBody" x1="0%" y1="0%" x2="100%" y2="0%">
              <stop offset="0%" stop-color="#110f0e" />
              <stop offset="28%" stop-color="#2b2622" />
              <stop offset="48%" stop-color="#1c1916" />
              <stop offset="82%" stop-color="#14110f" />
              <stop offset="100%" stop-color="#0b0908" />
            </linearGradient>

            <linearGradient id="grilleBaseGrad" x1="0%" y1="0%" x2="100%" y2="0%">
              <stop offset="0%" stop-color="#14100d" />
              <stop offset="25%" stop-color="#3c2b1d" />
              <stop offset="44%" stop-color="#69482c" />
              <stop offset="62%" stop-color="#2b1f16" />
              <stop offset="88%" stop-color="#4a3320" />
              <stop offset="100%" stop-color="#120e0b" />
            </linearGradient>

            <pattern id="micMeshPattern" width="6" height="6" patternUnits="userSpaceOnUse">
              <rect width="6" height="6" fill="transparent" />
              <circle cx="1.6" cy="1.6" r="1.05" fill="#0d0a08" opacity="0.88" />
              <circle cx="4.6" cy="4.6" r="1.05" fill="#0d0a08" opacity="0.88" />
              <circle cx="4.6" cy="1.6" r="0.65" fill="#f3ad6b" opacity="0.35" />
              <circle cx="1.6" cy="4.6" r="0.65" fill="#f3ad6b" opacity="0.35" />
            </pattern>

            <filter id="micDropShadow" x="-30%" y="-20%" width="160%" height="150%">
              <feDropShadow dx="-8" dy="14" stdDeviation="12" flood-color="#090705" flood-opacity="0.72" />
            </filter>
          </defs>

          <!-- LAYER 1: Copper Offset Wireframe Outlines -->
          <g id="svg-copper-outline-group" transform="translate(-8, 7)" fill="none" stroke="#d97b24" stroke-width="1.65" stroke-linejoin="round">
            <text
              id="svg-outline-line1"
              x="316"
              y="186"
              text-anchor="middle"
              style="font-family: var(--font-display);"
              font-weight="900"
              font-size="188"
              letter-spacing="-6"
            >POD</text>
            <text
              id="svg-outline-line2"
              x="318"
              y="356"
              text-anchor="middle"
              style="font-family: var(--font-display);"
              font-weight="900"
              font-size="188"
              letter-spacing="-6"
            >CAST</text>
          </g>

          <!-- LAYER 2: Solid Warm Bone/Cream Foreground Typography -->
          <g id="svg-solid-fill-group" fill="#ece7df">
            <text
              id="svg-fill-line1"
              x="316"
              y="186"
              text-anchor="middle"
              style="font-family: var(--font-display);"
              font-weight="900"
              font-size="188"
              letter-spacing="-6"
            >POD</text>
            <text
              id="svg-fill-line2"
              x="318"
              y="356"
              text-anchor="middle"
              style="font-family: var(--font-display);"
              font-weight="900"
              font-size="188"
              letter-spacing="-6"
            >CAST</text>
          </g>

          <!-- LAYER 3: Vintage Studio Microphone -->
          <g id="svg-mic-group" transform="translate(322, 208) rotate(11.5)" filter="url(#micDropShadow)">
            <rect x="-15" y="161" width="30" height="34" rx="3" fill="url(#matteBlackBody)" />
            <rect x="-16" y="191" width="32" height="7" rx="2.5" fill="url(#copperHorizontal)" />
            <rect x="-13" y="198" width="26" height="8" rx="2" fill="#171412" />

            <path
              d="M -54 22 L -54 78 C -54 122, -32 140, 0 140 C 32 140, 54 122, 54 78 L 54 22"
              fill="none"
              stroke="url(#copperHorizontal)"
              stroke-width="11"
              stroke-linecap="round"
            />
            <path
              d="M -51 24 L -51 78 C -51 118, -30 136, 0 136 C 30 136, 51 118, 51 78 L 51 24"
              fill="none"
              stroke="#f8be82"
              stroke-width="1.5"
              opacity="0.55"
            />

            <rect x="-66" y="12" width="12" height="22" rx="3" fill="url(#copperVertical)" />
            <rect x="-69" y="16" width="4" height="14" rx="1.5" fill="#70360e" />
            <rect x="54" y="12" width="12" height="22" rx="3" fill="url(#copperVertical)" />
            <rect x="65" y="16" width="4" height="14" rx="1.5" fill="#70360e" />

            <path d="M -44 -128 C -44 -166, 44 -166, 44 -128 Z" fill="url(#matteBlackBody)" />
            <path d="M -36 -134 C -30 -156, 22 -158, 36 -134" fill="none" stroke="#52463c" stroke-width="1.4" opacity="0.45" />

            <rect x="-44.5" y="-128" width="89" height="12" rx="2" fill="url(#copperHorizontal)" />
            <line x1="-44" y1="-124" x2="44" y2="-124" stroke="#5e2d0c" stroke-width="0.9" opacity="0.6" />
            <line x1="-44" y1="-120" x2="44" y2="-120" stroke="#ffd19e" stroke-width="0.8" opacity="0.5" />

            <rect x="-44" y="-116" width="88" height="120" fill="url(#grilleBaseGrad)" />
            <rect x="-44" y="-116" width="88" height="120" fill="url(#micMeshPattern)" />
            <rect x="-44" y="-116" width="4" height="120" fill="url(#copperHorizontal)" opacity="0.85" />
            <rect x="40" y="-116" width="4" height="120" fill="url(#copperHorizontal)" opacity="0.85" />

            <rect x="-45.5" y="4" width="91" height="34" rx="2.5" fill="url(#copperHorizontal)" />
            <g stroke="#4a2107" stroke-width="1.6" opacity="0.72">
              <line x1="-2" y1="10" x2="44" y2="10" />
              <line x1="-2" y1="15.5" x2="44" y2="15.5" />
              <line x1="-2" y1="21" x2="44" y2="21" />
              <line x1="-2" y1="26.5" x2="44" y2="26.5" />
              <line x1="-2" y1="32" x2="44" y2="32" />
            </g>
            <g stroke="#ffd3a1" stroke-width="0.8" opacity="0.45">
              <line x1="-2" y1="11.5" x2="44" y2="11.5" />
              <line x1="-2" y1="17" x2="44" y2="17" />
              <line x1="-2" y1="22.5" x2="44" y2="22.5" />
              <line x1="-2" y1="28" x2="44" y2="28" />
            </g>

            <circle cx="-21" cy="21" r="12.5" fill="url(#copperVertical)" stroke="#522508" stroke-width="1.4" />
            <circle cx="-21" cy="21" r="9.5" fill="none" stroke="#f7be83" stroke-width="0.9" opacity="0.7" />
            <path d="M -25 24 L -21 15 L -17 24 M -24 21 L -18 21" stroke="#4a2107" stroke-width="1.5" fill="none" stroke-linecap="round" />

            <path d="M -44 38 L 44 38 L 44 68 C 44 106, -44 106, -44 68 Z" fill="url(#matteBlackBody)" />
            <path d="M -36 74 C -28 96, 28 96, 36 74" fill="none" stroke="#8c5227" stroke-width="1.2" opacity="0.35" />
          </g>
        </svg>
      </div>

      <!-- Editorial Description Paragraph -->
      <p id="hero-description" data-edit-tab="hero" data-edit-focus="adm-hero-desc" class="font-sans text-cream-100/95 text-[15px] sm:text-[19px] md:text-[21px] font-normal leading-[1.48] max-w-[340px] sm:max-w-[540px] mx-auto mt-3 sm:mt-4">
        Libros reales, pausas necesarias y una conversación cercana para acompañarte cuando toca empezar un nuevo capítulo.
      </p>

      <!-- Active Episode Subtle Pill Indicator -->
      <div id="active-episode-badge" class="mt-3 inline-flex items-center gap-2 px-3 py-1 rounded-full bg-white/[0.04] border border-white/[0.07] text-[11px] sm:text-xs text-cream-300 transition-opacity duration-300">
        <span class="w-1.5 h-1.5 rounded-full bg-copper-500 animate-pulse"></span>
        <span id="hero-episode-label">Ep. 01 · El arte de volver a la página uno</span>
      </div>
    </main>

    <!-- Bottom Interactive Podcast Audio Player Controls -->
    <footer class="w-full max-w-[460px] sm:max-w-[520px] mx-auto pb-2 sm:pb-4 z-20">
      <div class="w-full">
        <div
          id="hero-scrubber"
          role="slider"
          aria-label="Progreso del episodio"
          aria-valuemin="0"
          aria-valuemax="1725"
          aria-valuenow="252"
          tabindex="0"
          class="scrubber-track relative w-full h-5 flex items-center cursor-pointer group"
        >
          <div class="w-full h-[3.5px] bg-[#4a3e33] rounded-full overflow-hidden">
            <div id="hero-progress-fill" class="h-full bg-copper-500 rounded-full transition-[width] duration-100" style="width: 14.6%;"></div>
          </div>
          <div
            id="hero-scrubber-thumb"
            class="scrubber-thumb absolute top-1/2 -translate-y-1/2 -translate-x-1/2 w-3.5 h-3.5 rounded-full bg-copper-400 shadow-md transition-transform duration-150"
            style="left: 14.6%;"
          ></div>
        </div>

        <div class="flex items-center justify-between text-[11px] sm:text-xs font-sans tabular-nums text-cream-300/90 mt-0.5 select-none">
          <span id="hero-current-time">04:12</span>
          <span id="hero-total-time">28:45</span>
        </div>
      </div>

      <div class="flex items-center justify-center gap-7 sm:gap-9 mt-3 sm:mt-4">
        <button
          id="btn-shuffle"
          type="button"
          aria-label="Modo aleatorio"
          class="p-2 text-cream-100/85 hover:text-copper-400 transition-colors focus:outline-none"
        >
          <svg class="w-5 h-5" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round">
            <polyline points="16 3 21 3 21 8"></polyline>
            <line x1="4" y1="20" x2="21" y2="3"></line>
            <polyline points="21 16 21 21 16 21"></polyline>
            <line x1="15" y1="15" x2="21" y2="21"></line>
            <line x1="4" y1="4" x2="9" y2="9"></line>
          </svg>
        </button>

        <button
          id="btn-prev"
          type="button"
          aria-label="Episodio anterior"
          class="p-2 text-cream-100 hover:text-copper-400 transition-colors focus:outline-none"
        >
          <svg class="w-5 h-5 sm:w-6 sm:h-6" viewBox="0 0 24 24" fill="currentColor">
            <rect x="4" y="5" width="2.6" height="14" rx="1" />
            <polygon points="19,5 9,12 19,19" />
          </svg>
        </button>

        <button
          id="btn-play-pause"
          type="button"
          aria-label="Reproducir o pausar"
          class="w-14 h-14 sm:w-16 sm:h-16 rounded-full border-[1.75px] border-copper-500 bg-espresso-900/60 hover:bg-copper-500/15 flex items-center justify-center text-cream-50 transition-all duration-200 focus:outline-none shadow-lg"
        >
          <svg id="icon-pause" class="w-6 h-6 sm:w-7 sm:h-7" viewBox="0 0 24 24" fill="currentColor">
            <rect x="6.5" y="5" width="3.8" height="14" rx="1.2" />
            <rect x="13.7" y="5" width="3.8" height="14" rx="1.2" />
          </svg>
          <svg id="icon-play" class="w-6 h-6 sm:w-7 sm:h-7 ml-0.5 hidden" viewBox="0 0 24 24" fill="currentColor">
            <polygon points="7,4.5 20,12 7,19.5" />
          </svg>
        </button>

        <button
          id="btn-next"
          type="button"
          aria-label="Siguiente episodio"
          class="p-2 text-cream-100 hover:text-copper-400 transition-colors focus:outline-none"
        >
          <svg class="w-5 h-5 sm:w-6 sm:h-6" viewBox="0 0 24 24" fill="currentColor">
            <polygon points="5,5 15,12 5,19" />
            <rect x="17.4" y="5" width="2.6" height="14" rx="1" />
          </svg>
        </button>

        <button
          id="btn-repeat"
          type="button"
          aria-label="Repetir episodio"
          class="p-2 text-cream-100/85 hover:text-copper-400 transition-colors focus:outline-none"
        >
          <svg class="w-5 h-5" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round">
            <polyline points="17 1 21 5 17 9"></polyline>
            <path d="M3 11V9a4 4 0 0 1 4-4h14"></path>
            <polyline points="7 23 3 19 7 15"></polyline>
            <path d="M21 13v2a4 4 0 0 1-4 4H3"></path>
          </svg>
        </button>
      </div>

      <div class="mt-5 flex justify-center">
        <a
          href="#blog-section"
          data-edit-tab="hero"
          data-edit-focus="adm-hero-scroll"
          class="inline-flex items-center gap-1.5 text-[11px] uppercase tracking-[0.2em] text-cream-400/75 hover:text-copper-400 transition-colors py-1 px-3 rounded-full"
        >
          <span id="hero-scroll-label">Notas &amp; Blog</span>
          <svg class="w-3.5 h-3.5 animate-bounce" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
            <polyline points="6 9 12 15 18 9"></polyline>
          </svg>
        </a>
      </div>
    </footer>
  </section>

  <!-- ===================================================================== -->
  <!-- EDITORIAL BLOG SECTION: "CUADERNO DE CAPÍTULO CERO"                   -->
  <!-- ===================================================================== -->
  <section id="blog-section" class="relative border-t border-white/[0.06] bg-espresso-950 py-16 sm:py-24 px-5 sm:px-10">
    <div class="max-w-5xl mx-auto">

      <div class="flex flex-col md:flex-row md:items-end justify-between gap-6 pb-10 border-b border-white/[0.07]">
        <div>
          <div data-edit-tab="blog" data-edit-focus="adm-blog-eyebrow" class="inline-flex items-center gap-2 text-copper-500 text-xs font-medium uppercase tracking-[0.22em] mb-3">
            <span class="w-6 h-[1px] bg-copper-500"></span>
            <span id="blog-eyebrow">Bitácora Literaria &amp; Ensayos</span>
          </div>
          <h2 data-edit-tab="blog" data-edit-focus="adm-blog-title" class="font-serif text-3xl sm:text-4xl md:text-[42px] text-cream-50 leading-tight">
            <span id="blog-title-prefix">Cuaderno de</span> <span id="blog-title-accent" class="italic text-copper-400">Capítulo Cero</span>
          </h2>
          <p id="blog-description" data-edit-tab="blog" data-edit-focus="adm-blog-desc" class="text-cream-300 text-sm sm:text-base mt-3 max-w-xl leading-relaxed">
            Ensayos breves, reseñas honestas y notas de cada episodio para leer con calma mientras suena la conversación.
          </p>
        </div>

        <div id="category-filters" data-edit-tab="blog" data-edit-focus="adm-blog-categories" class="flex flex-wrap gap-2"></div>
      </div>

      <article id="featured-article-container" data-edit-tab="episodes" class="mt-10 rounded-2xl bg-gradient-to-br from-espresso-850 via-espresso-900 to-espresso-950 border border-copper-500/25 p-6 sm:p-10 shadow-2xl relative overflow-hidden">
      </article>

      <div id="blog-grid" class="grid grid-cols-1 md:grid-cols-2 gap-6 sm:gap-8 mt-10">
      </div>

      <div id="bookshelf-section" class="mt-20 pt-14 border-t border-white/[0.07]">
        <div class="flex flex-col sm:flex-row sm:items-end justify-between gap-4 mb-8">
          <div data-edit-tab="blog" data-edit-focus="adm-shelf-title">
            <span id="bookshelf-eyebrow" class="text-copper-500 text-xs font-medium uppercase tracking-[0.22em]">Libros Reales</span>
            <h3 id="bookshelf-title" class="font-serif text-2xl sm:text-3xl text-cream-50 mt-1">La mesa de noche de Capítulo Cero</h3>
          </div>
          <p id="bookshelf-description" data-edit-tab="blog" data-edit-focus="adm-shelf-desc" class="text-xs sm:text-sm text-cream-400 max-w-md">
            Obras subrayadas que inspiraron nuestras conversaciones recientes. Haz clic en cualquiera para ir al capítulo correspondiente.
          </p>
        </div>

        <div id="bookshelf-grid" class="grid grid-cols-1 sm:grid-cols-3 gap-5">
        </div>
      </div>

      <div data-edit-tab="blog" data-edit-focus="adm-news-title" class="mt-16 rounded-2xl bg-espresso-900 border border-copper-500/20 p-6 sm:p-10 flex flex-col lg:flex-row items-start lg:items-center justify-between gap-6">
        <div class="max-w-lg">
          <span id="newsletter-eyebrow" class="text-copper-400 text-xs uppercase tracking-[0.2em] font-medium">Carta Dominical</span>
          <h3 id="newsletter-title" class="font-serif text-2xl sm:text-3xl text-cream-50 mt-1">Recibe cada nuevo capítulo en tu correo</h3>
          <p id="newsletter-description" class="text-xs sm:text-sm text-cream-300 mt-2 leading-relaxed">
            Sin ruido ni algoritmos. Una carta cada domingo con el nuevo episodio, tres fragmentos subrayados y una pregunta para tu semana.
          </p>
        </div>

        <form id="newsletter-form" class="w-full lg:w-auto flex flex-col sm:flex-row gap-3">
          <input
            id="newsletter-email"
            type="email"
            required
            placeholder="tu@correo.com"
            class="w-full sm:w-64 px-4 py-3 rounded-full bg-espresso-950 border border-white/15 text-sm text-cream-100 placeholder:text-cream-400 focus:outline-none focus:border-copper-500"
          />
          <button
            id="newsletter-submit-btn"
            type="submit"
            class="px-6 py-3 rounded-full bg-copper-500 hover:bg-copper-400 text-espresso-950 font-semibold text-sm transition-colors whitespace-nowrap"
          >
            Suscribirme
          </button>
        </form>
      </div>

      <footer class="mt-16 pt-8 border-t border-white/[0.06] flex flex-col sm:flex-row items-center justify-between gap-4 text-xs text-cream-400">
        <div data-edit-tab="blog" data-edit-focus="adm-footer-tagline" class="flex items-center gap-2.5">
          <span id="footer-secret-emblem" class="w-5 h-5 rounded-full border border-copper-500 text-copper-500 flex items-center justify-center font-serif text-[11px] select-none">0</span>
          <span id="footer-brand-name" class="font-serif text-cream-200 text-sm">Capítulo Cero</span>
          <span id="footer-tagline">— Libros reales y pausas necesarias.</span>
        </div>
        <div class="flex items-center gap-5">
          <a href="#hero-player" class="hover:text-copper-400 transition-colors">Reproductor</a>
          <a href="#blog-section" class="hover:text-copper-400 transition-colors">Artículos</a>
          <a href="#bookshelf-section" class="hover:text-copper-400 transition-colors">Libros</a>
          <button type="button" onclick="copyShareLink()" class="hover:text-copper-400 transition-colors">Compartir</button>
          <button type="button" onclick="openCodeExplorer()" class="admin-only-ui hover:text-copper-400 transition-colors">Archivos</button>
          <button type="button" onclick="openAdminPanel('hero')" class="admin-only-ui text-copper-400 hover:text-copper-300 transition-colors font-medium">Administrar</button>
        </div>
      </footer>
    </div>
  </section>

  <!-- ===================================================================== -->
  <!-- FLOATING MINI-PLAYER                                                  -->
  <!-- ===================================================================== -->
  <div
    id="mini-player"
    class="fixed bottom-4 left-1/2 -translate-x-1/2 z-30 w-[92%] max-w-xl rounded-full bg-espresso-900/95 backdrop-blur-md border border-copper-500/35 px-4 py-2.5 shadow-2xl flex items-center justify-between gap-3 transition-all duration-300 translate-y-24 opacity-0 pointer-events-none"
  >
    <div class="flex items-center gap-3 min-w-0">
      <button
        id="mini-play-btn"
        type="button"
        aria-label="Reproducir o pausar mini reproductor"
        class="w-9 h-9 rounded-full border border-copper-500 flex items-center justify-center text-cream-50 hover:bg-copper-500/20 flex-shrink-0 transition-colors"
      >
        <svg id="mini-icon-pause" class="w-4 h-4" viewBox="0 0 24 24" fill="currentColor">
          <rect x="6.5" y="5" width="3.8" height="14" rx="1" />
          <rect x="13.7" y="5" width="3.8" height="14" rx="1" />
        </svg>
        <svg id="mini-icon-play" class="w-4 h-4 ml-0.5 hidden" viewBox="0 0 24 24" fill="currentColor">
          <polygon points="7,4.5 20,12 7,19.5" />
        </svg>
      </button>
      <div class="min-w-0">
        <p id="mini-title" class="text-xs font-medium text-cream-100 truncate">Ep. 01 · El arte de volver a la página uno</p>
        <p class="text-[11px] text-cream-400 tabular-nums"><span id="mini-current-time">04:12</span> / <span id="mini-total-time">28:45</span></p>
      </div>
    </div>

    <a href="#hero-player" class="text-[11px] text-copper-400 hover:text-copper-300 font-medium whitespace-nowrap px-2">
      Subir ↑
    </a>
  </div>

  <!-- ===================================================================== -->
  <!-- SLIDE-OVER MENU DRAWER                                                -->
  <!-- ===================================================================== -->
  <div id="nav-drawer-backdrop" class="fixed inset-0 bg-black/70 backdrop-blur-sm z-40 hidden opacity-0 transition-opacity duration-200"></div>
  <aside
    id="nav-drawer"
    class="fixed top-0 right-0 h-full w-72 sm:w-80 bg-espresso-900 border-l border-white/10 z-50 p-6 flex flex-col justify-between translate-x-full transition-transform duration-300"
  >
    <div>
      <div class="flex items-center justify-between pb-6 border-b border-white/10">
        <span id="drawer-brand-name" class="font-serif text-lg text-cream-50">Capítulo Cero</span>
        <button id="close-drawer-btn" type="button" aria-label="Cerrar menú" class="p-2 rounded-full text-cream-300 hover:text-cream-50 hover:bg-white/5">
          <svg class="w-5 h-5" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><line x1="18" y1="6" x2="6" y2="18"></line><line x1="6" y1="6" x2="18" y2="18"></line></svg>
        </button>
      </div>

      <nav class="mt-6 flex flex-col gap-2">
        <button type="button" onclick="closeDrawer(); openAdminPanel('hero');" class="admin-only-ui flex items-center gap-2.5 text-left px-3.5 py-2.5 rounded-xl text-sm font-medium bg-copper-500/15 text-copper-400 border border-copper-500/35 hover:bg-copper-500/25 transition-colors mb-2">
          <svg class="w-4 h-4 flex-shrink-0" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
            <path d="M12 20h9"></path><path d="M16.5 3.5a2.121 2.121 0 0 1 3 3L7 19l-4 1 1-4L16.5 3.5z"></path>
          </svg>
          <span>Panel de Administrador</span>
        </button>
        <button type="button" onclick="closeDrawer(); openCodeExplorer();" class="admin-only-ui flex items-center gap-2.5 text-left px-3.5 py-2.5 rounded-xl text-sm text-cream-100 hover:bg-white/5 hover:text-copper-400 transition-colors">
          <svg class="w-4 h-4 flex-shrink-0 text-copper-400" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
            <path d="M22 19a2 2 0 0 1-2 2H4a2 2 0 0 1-2-2V5a2 2 0 0 1 2-2h5l2 3h9a2 2 0 0 1 2 2z"></path>
          </svg>
          <span>Archivos separados (.zip)</span>
        </button>
        <a href="#hero-player" onclick="closeDrawer()" class="px-3.5 py-2.5 rounded-xl text-sm text-cream-100 hover:bg-white/5 hover:text-copper-400 transition-colors">
          Reproductor Principal
        </a>
        <a href="#blog-section" onclick="closeDrawer()" class="px-3.5 py-2.5 rounded-xl text-sm text-cream-100 hover:bg-white/5 hover:text-copper-400 transition-colors">
          Ensayos &amp; Blog Literario
        </a>
        <a href="#bookshelf-section" onclick="closeDrawer()" class="px-3.5 py-2.5 rounded-xl text-sm text-cream-100 hover:bg-white/5 hover:text-copper-400 transition-colors">
          Libros Recomendados
        </a>
        <button type="button" onclick="closeDrawer(); openArticleModal(0);" class="text-left px-3.5 py-2.5 rounded-xl text-sm text-cream-100 hover:bg-white/5 hover:text-copper-400 transition-colors">
          Leer Episodio 01
        </button>
        <button type="button" onclick="closeDrawer(); copyShareLink();" class="text-left px-3.5 py-2.5 rounded-xl text-sm text-cream-100 hover:bg-white/5 hover:text-copper-400 transition-colors">
          Copiar enlace del podcast
        </button>
      </nav>
    </div>

    <div class="pt-6 border-t border-white/10 text-xs text-cream-400 leading-relaxed">
      <p id="drawer-quote" class="font-serif italic text-cream-200 mb-1">“Una conversación cercana para acompañarte cuando toca empezar un nuevo capítulo.”</p>
      <p id="drawer-season">Temporada 01 · desde la Ciudad de México</p>
    </div>
  </aside>

  <!-- ===================================================================== -->
  <!-- FULL BLOG ARTICLE READER MODAL                                        -->
  <!-- ===================================================================== -->
  <div id="article-modal" class="fixed inset-0 z-50 hidden items-center justify-center p-3 sm:p-6 bg-black/80 backdrop-blur-md">
    <div class="relative w-full max-w-3xl max-h-[90vh] overflow-y-auto rounded-2xl bg-espresso-900 border border-copper-500/30 p-6 sm:p-10 shadow-2xl">
      <div class="flex items-center justify-between gap-4 pb-5 border-b border-white/10">
        <div class="flex items-center gap-2 text-xs text-copper-400 font-medium">
          <span id="modal-ep-badge">Episodio 01</span>
          <span>•</span>
          <span id="modal-category" class="text-cream-300">Nuevos comienzos</span>
        </div>

        <div class="flex items-center gap-2">
          <button
            id="modal-listen-btn"
            type="button"
            class="inline-flex items-center gap-1.5 px-3.5 py-1.5 rounded-full bg-copper-500/15 hover:bg-copper-500/25 border border-copper-500/40 text-copper-400 text-xs font-medium transition-colors"
          >
            <svg class="w-3.5 h-3.5" viewBox="0 0 24 24" fill="currentColor"><polygon points="6,4 20,12 6,20" /></svg>
            <span>Escuchar capítulo</span>
          </button>

          <button
            id="close-modal-btn"
            type="button"
            aria-label="Cerrar artículo"
            class="p-2 rounded-full text-cream-300 hover:text-cream-50 hover:bg-white/10 transition-colors"
          >
            <svg class="w-5 h-5" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><line x1="18" y1="6" x2="6" y2="18"></line><line x1="6" y1="6" x2="18" y2="18"></line></svg>
          </button>
        </div>
      </div>

      <div class="mt-6">
        <p id="modal-meta" class="text-xs text-cream-400 mb-2">18 Dic, 2026 · 6 min de lectura</p>
        <h2 id="modal-title" class="font-serif text-2xl sm:text-4xl text-cream-50 leading-tight"></h2>
      </div>

      <div class="mt-6 p-4 rounded-xl bg-espresso-950/90 border border-white/[0.07]">
        <p class="text-[11px] uppercase tracking-widest text-cream-400 mb-2.5">Marcadores del episodio (haz clic para saltar al minuto)</p>
        <div id="modal-timestamps" class="flex flex-wrap gap-2"></div>
      </div>

      <div id="modal-body" class="mt-7 space-y-5 text-cream-100/90 text-base leading-[1.8] font-sans"></div>

      <div class="mt-10 pt-8 border-t border-white/10">
        <h4 class="font-serif text-xl text-cream-50 mb-4">Notas de los lectores</h4>
        <div id="modal-comments-list" class="space-y-3 mb-5"></div>

        <form id="comment-form" class="flex flex-col sm:flex-row gap-3">
          <input
            id="comment-author"
            type="text"
            placeholder="Tu nombre"
            required
            class="sm:w-40 px-3.5 py-2.5 rounded-xl bg-espresso-950 border border-white/15 text-xs text-cream-100 placeholder:text-cream-400 focus:outline-none focus:border-copper-500"
          />
          <input
            id="comment-text"
            type="text"
            placeholder="Comparte una reflexión sobre este capítulo..."
            required
            class="flex-1 px-3.5 py-2.5 rounded-xl bg-espresso-950 border border-white/15 text-xs text-cream-100 placeholder:text-cream-400 focus:outline-none focus:border-copper-500"
          />
          <button
            type="submit"
            class="px-5 py-2.5 rounded-xl bg-copper-500 hover:bg-copper-400 text-espresso-950 font-semibold text-xs transition-colors"
          >
            Publicar nota
          </button>
        </form>
      </div>
    </div>
  </div>

  <!-- Custom Toast Notification Banner -->
  <div
    id="toast-banner"
    class="fixed top-6 left-1/2 -translate-x-1/2 z-50 px-5 py-2.5 rounded-full bg-espresso-800/95 border border-copper-500/50 text-cream-50 text-xs sm:text-sm shadow-2xl backdrop-blur-md transition-all duration-300 -translate-y-20 opacity-0 pointer-events-none flex items-center gap-2"
  >
    <span class="w-2 h-2 rounded-full bg-copper-500"></span>
    <span id="toast-message">Guardado en tus favoritos</span>
  </div>

  <audio id="real-audio-player" class="hidden" preload="metadata"></audio>

  <!-- Discreet Owner Access Modal -->
  <div id="admin-auth-modal" class="fixed inset-0 z-50 hidden items-center justify-center p-4 bg-black/80 backdrop-blur-md">
    <div class="w-full max-w-sm rounded-2xl bg-espresso-900 border border-copper-500/35 p-6 shadow-2xl">
      <div class="flex items-center justify-between gap-3 mb-4">
        <div class="flex items-center gap-2.5">
          <span class="w-8 h-8 rounded-lg bg-copper-500/15 border border-copper-500/35 flex items-center justify-center text-copper-400">
            <svg class="w-4 h-4" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
              <rect x="3" y="11" width="18" height="11" rx="2" ry="2"></rect>
              <path d="M7 11V7a5 5 0 0 1 10 0v4"></path>
            </svg>
          </span>
          <div>
            <h2 class="text-sm font-semibold text-cream-50">Acceso privado</h2>
            <p class="text-[11px] text-cream-400">Área reservada de administración</p>
          </div>
        </div>
        <button type="button" onclick="closeAdminAuthModal()" aria-label="Cerrar acceso privado" class="p-1.5 rounded-full text-cream-400 hover:text-cream-100 hover:bg-white/10 transition-colors">
          <svg class="w-4 h-4" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><line x1="18" y1="6" x2="6" y2="18"></line><line x1="6" y1="6" x2="18" y2="18"></line></svg>
        </button>
      </div>

      <form id="admin-auth-form" class="space-y-3">
        <div>
          <label for="admin-auth-input" class="admin-label">Clave de editor</label>
          <input
            id="admin-auth-input"
            type="password"
            autocomplete="current-password"
            required
            placeholder="Introduce tu clave..."
            class="admin-input"
          />
        </div>
        <p id="admin-auth-error" class="hidden text-[11px] text-red-300">Clave incorrecta. Intenta de nuevo.</p>
        <div class="flex items-center justify-end gap-2 pt-1">
          <button type="button" onclick="closeAdminAuthModal()" class="px-4 py-2 rounded-full border border-white/15 text-xs text-cream-200 hover:bg-white/5 transition-colors">
            Cancelar
          </button>
          <button type="submit" class="px-5 py-2 rounded-full bg-copper-500 hover:bg-copper-400 text-espresso-950 text-xs font-semibold transition-colors">
            Desbloquear
          </button>
        </div>
      </form>
    </div>
  </div>

  <!-- Direct Edit Active Banner & FAB -->
  <div id="direct-edit-banner" class="hidden fixed top-4 left-1/2 -translate-x-1/2 z-40 px-4 py-2 rounded-full bg-copper-500 text-espresso-950 text-xs font-semibold shadow-2xl items-center gap-3">
    <span>Modo clic para editar activo — selecciona cualquier elemento</span>
    <button type="button" onclick="toggleDirectEditMode(false)" class="px-2.5 py-0.5 rounded-full bg-espresso-950/20 hover:bg-espresso-950/35 text-[11px]">
      Salir
    </button>
  </div>

  <button
    id="admin-fab"
    type="button"
    onclick="openAdminPanel()"
    aria-label="Abrir panel de administrador"
    title="Editar sitio y cargar contenido (Ctrl+Shift+E)"
    class="admin-only-ui fixed bottom-20 sm:bottom-5 right-4 z-30 inline-flex items-center gap-2 px-3.5 py-2.5 rounded-full bg-espresso-900/85 hover:bg-espresso-800 text-cream-200 hover:text-copper-400 border border-white/15 hover:border-copper-500/50 shadow-xl backdrop-blur-md opacity-60 hover:opacity-100 transition-all duration-200 text-xs font-medium"
  >
    <svg class="w-4 h-4 text-copper-400" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.9" stroke-linecap="round" stroke-linejoin="round">
      <circle cx="12" cy="12" r="3"></circle>
      <path d="M19.4 15a1.65 1.65 0 0 0 .33 1.82l.06.06a2 2 0 1 1-2.83 2.83l-.06-.06a1.65 1.65 0 0 0-1.82-.33 1.65 1.65 0 0 0-1 1.51V21a2 2 0 1 1-4 0v-.09A1.65 1.65 0 0 0 9 19.4a1.65 1.65 0 0 0-1.82.33l-.06.06a2 2 0 1 1-2.83-2.83l.06-.06a1.65 1.65 0 0 0 .33-1.82 1.65 1.65 0 0 0-1.51-1H3a2 2 0 1 1 0-4h.09A1.65 1.65 0 0 0 4.6 9a1.65 1.65 0 0 0-.33-1.82l-.06-.06a2 2 0 1 1 2.83-2.83l.06.06a1.65 1.65 0 0 0 1.82.33H9a1.65 1.65 0 0 0 1-1.51V3a2 2 0 1 1 4 0v.09a1.65 1.65 0 0 0 1 1.51 1.65 1.65 0 0 0 1.82-.33l.06-.06a2 2 0 1 1 2.83 2.83l-.06.06a1.65 1.65 0 0 0-.33 1.82V9c.26.6.77 1.02 1.41 1.09H21a2 2 0 1 1 0 4h-.09c-.64.07-1.15.49-1.51 1.09z"></path>
    </svg>
    <span class="hidden sm:inline">Editar blog</span>
  </button>

  <!-- ===================================================================== -->
  <!-- ADMIN PANEL STUDIO DRAWER                                             -->
  <!-- ===================================================================== -->
  <div id="admin-panel-backdrop" class="fixed inset-0 bg-black/55 z-40 hidden opacity-0 transition-opacity duration-200"></div>
  <aside
    id="admin-panel"
    aria-label="Panel de administrador"
    class="fixed top-0 right-0 h-full w-full sm:w-[500px] lg:w-[560px] bg-espresso-900 border-l border-copper-500/35 z-50 flex flex-col shadow-2xl translate-x-full transition-transform duration-300"
  >
    <div class="px-5 py-4 border-b border-white/10 flex items-center justify-between gap-3 bg-espresso-950/75">
      <div class="flex items-center gap-2.5 min-w-0">
        <span class="w-8 h-8 rounded-lg bg-copper-500/20 border border-copper-500/40 flex items-center justify-center text-copper-400 font-serif font-semibold">0</span>
        <div class="min-w-0">
          <h2 class="text-sm font-semibold text-cream-50 truncate">Panel de Administrador</h2>
          <p class="text-[11px] text-cream-400 truncate">Edición en vivo · Capítulo Cero</p>
        </div>
      </div>

      <div class="flex items-center gap-2 flex-shrink-0">
        <button
          id="admin-direct-edit-btn"
          type="button"
          onclick="toggleDirectEditMode()"
          title="Resaltar elementos en la página para editarlos con un clic"
          class="px-2.5 py-1.5 rounded-lg border border-white/15 hover:border-copper-500/50 text-[11px] font-medium text-cream-200 hover:text-copper-400 transition-colors"
        >
          Clic en página
        </button>
        <button
          id="admin-split-toggle-btn"
          type="button"
          onclick="toggleBackdropPeek()"
          title="Ocultar o mostrar el velo oscuro para ver los cambios en vivo"
          class="hidden sm:inline-flex px-2.5 py-1.5 rounded-lg border border-white/15 hover:border-copper-500/50 text-[11px] font-medium text-cream-200 hover:text-copper-400 transition-colors"
        >
          Ver vivo
        </button>
        <button
          type="button"
          onclick="closeAdminPanel()"
          aria-label="Cerrar panel de administrador"
          class="p-2 rounded-full text-cream-300 hover:text-cream-50 hover:bg-white/10 transition-colors"
        >
          <svg class="w-5 h-5" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><line x1="18" y1="6" x2="6" y2="18"></line><line x1="6" y1="6" x2="18" y2="18"></line></svg>
        </button>
      </div>
    </div>

    <div class="px-4 py-2.5 border-b border-white/10 bg-espresso-950/40 flex items-center gap-1.5 overflow-x-auto">
      <button type="button" data-admin-tab="hero" class="admin-tab-btn px-3 py-1.5 rounded-lg text-xs font-medium whitespace-nowrap bg-copper-500 text-espresso-950 transition-colors">
        Portada
      </button>
      <button type="button" data-admin-tab="blog" class="admin-tab-btn px-3 py-1.5 rounded-lg text-xs font-medium whitespace-nowrap text-cream-300 hover:bg-white/5 transition-colors">
        Blog y textos
      </button>
      <button type="button" data-admin-tab="episodes" class="admin-tab-btn px-3 py-1.5 rounded-lg text-xs font-medium whitespace-nowrap text-cream-300 hover:bg-white/5 transition-colors">
        Episodios y audio
      </button>
      <button type="button" data-admin-tab="bookshelf" class="admin-tab-btn px-3 py-1.5 rounded-lg text-xs font-medium whitespace-nowrap text-cream-300 hover:bg-white/5 transition-colors">
        Estantería
      </button>
      <button type="button" data-admin-tab="theme" class="admin-tab-btn px-3 py-1.5 rounded-lg text-xs font-medium whitespace-nowrap text-cream-300 hover:bg-white/5 transition-colors">
        Tema y respaldo
      </button>
    </div>

    <div class="flex-1 overflow-y-auto p-5 space-y-6">

      <!-- TAB 1: PORTADA -->
      <div id="admin-pane-hero" class="admin-pane space-y-4">
        <p class="text-xs text-cream-400">Edita la portada principal y sube tu logotipo o fondo de estudio (admite URLs y rutas locales como <code class="text-cream-200">assets/img/logo.png</code>).</p>

        <div class="grid grid-cols-1 sm:grid-cols-2 gap-3.5">
          <div>
            <label for="adm-brand-name" class="admin-label">Nombre de la marca</label>
            <input id="adm-brand-name" type="text" class="admin-input" />
          </div>
          <div>
            <label for="adm-hero-scroll" class="admin-label">Botón de desplazamiento</label>
            <input id="adm-hero-scroll" type="text" class="admin-input" />
          </div>
        </div>

        <div>
          <label for="adm-hero-eyebrow" class="admin-label">Titular superior (serif)</label>
          <input id="adm-hero-eyebrow" type="text" class="admin-input" />
        </div>

        <div class="grid grid-cols-2 gap-3.5">
          <div>
            <label for="adm-hero-word1" class="admin-label">Palabra gigante línea 1</label>
            <input id="adm-hero-word1" type="text" maxlength="8" class="admin-input uppercase font-semibold" />
          </div>
          <div>
            <label for="adm-hero-word2" class="admin-label">Palabra gigante línea 2</label>
            <input id="adm-hero-word2" type="text" maxlength="8" class="admin-input uppercase font-semibold" />
          </div>
        </div>

        <label class="flex items-center justify-between p-3 rounded-xl bg-espresso-950 border border-white/10 cursor-pointer">
          <span class="text-xs text-cream-100">Mostrar micrófono central vintage</span>
          <input id="adm-hero-show-mic" type="checkbox" checked class="w-4 h-4 accent-[#df7e26]" />
        </label>

        <div>
          <label for="adm-hero-desc" class="admin-label">Párrafo descriptivo</label>
          <textarea id="adm-hero-desc" rows="3" class="admin-input resize-y"></textarea>
        </div>

        <div class="p-4 rounded-xl bg-espresso-950 border border-white/10 space-y-3">
          <div class="flex items-center justify-between">
            <span class="admin-label !mb-0">Logotipo personalizado</span>
            <button type="button" onclick="clearCustomLogo()" class="text-[11px] text-copper-400 hover:underline">Usar emblema original</button>
          </div>
          <div class="flex flex-col sm:flex-row gap-2.5">
            <label class="inline-flex items-center justify-center gap-2 px-3.5 py-2 rounded-lg bg-copper-500/15 hover:bg-copper-500/25 border border-copper-500/40 text-copper-400 text-xs font-medium cursor-pointer whitespace-nowrap">
              <svg class="w-4 h-4" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M21 15v4a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2v-4"></path><polyline points="17 8 12 3 7 8"></polyline><line x1="12" y1="3" x2="12" y2="15"></line></svg>
              <span>Subir imagen</span>
              <input id="adm-logo-upload" type="file" accept="image/*" class="hidden" />
            </label>
            <input id="adm-logo-url" type="text" placeholder="URL o ruta (ej: assets/img/logo.png)" class="admin-input" />
          </div>
        </div>

        <div class="p-4 rounded-xl bg-espresso-950 border border-white/10 space-y-3">
          <div class="flex items-center justify-between">
            <span class="admin-label !mb-0">Fondo de la portada</span>
            <button type="button" onclick="clearHeroBg()" class="text-[11px] text-copper-400 hover:underline">Restaurar luz de estudio</button>
          </div>
          <div class="flex flex-col sm:flex-row gap-2.5">
            <label class="inline-flex items-center justify-center gap-2 px-3.5 py-2 rounded-lg bg-copper-500/15 hover:bg-copper-500/25 border border-copper-500/40 text-copper-400 text-xs font-medium cursor-pointer whitespace-nowrap">
              <svg class="w-4 h-4" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><rect x="3" y="3" width="18" height="18" rx="2" ry="2"></rect><circle cx="8.5" cy="8.5" r="1.5"></circle><polyline points="21 15 16 10 5 21"></polyline></svg>
              <span>Subir foto</span>
              <input id="adm-bg-upload" type="file" accept="image/*" class="hidden" />
            </label>
            <input id="adm-bg-url" type="text" placeholder="URL o ruta (ej: assets/img/fondo.jpg)" class="admin-input" />
          </div>
        </div>

        <div class="pt-3 border-t border-white/10 space-y-3.5">
          <h3 class="text-xs font-semibold text-copper-400 uppercase tracking-widest">Menú lateral</h3>
          <div>
            <label for="adm-drawer-quote" class="admin-label">Cita al pie del menú</label>
            <textarea id="adm-drawer-quote" rows="2" class="admin-input resize-y"></textarea>
          </div>
          <div>
            <label for="adm-drawer-season" class="admin-label">Temporada y ubicación</label>
            <input id="adm-drawer-season" type="text" class="admin-input" />
          </div>
        </div>
      </div>

      <!-- TAB 2: BLOG & SECCIONES -->
      <div id="admin-pane-blog" class="admin-pane hidden space-y-5">
        <div class="space-y-3.5">
          <h3 class="text-xs font-semibold text-copper-400 uppercase tracking-widest">Encabezado del Blog</h3>
          <div>
            <label for="adm-blog-eyebrow" class="admin-label">Etiqueta superior</label>
            <input id="adm-blog-eyebrow" type="text" class="admin-input" />
          </div>
          <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
            <div>
              <label for="adm-blog-title" class="admin-label">Título (texto normal)</label>
              <input id="adm-blog-title" type="text" class="admin-input" />
            </div>
            <div>
              <label for="adm-blog-accent" class="admin-label">Título (cursiva color acento)</label>
              <input id="adm-blog-accent" type="text" class="admin-input" />
            </div>
          </div>
          <div>
            <label for="adm-blog-desc" class="admin-label">Descripción del blog</label>
            <textarea id="adm-blog-desc" rows="2" class="admin-input resize-y"></textarea>
          </div>
          <div>
            <label for="adm-blog-categories" class="admin-label">Categorías de filtro (separadas por coma)</label>
            <input id="adm-blog-categories" type="text" placeholder="Nuevos comienzos, Libros reales, Pausas necesarias" class="admin-input" />
          </div>
        </div>

        <div class="pt-4 border-t border-white/10 space-y-3.5">
          <h3 class="text-xs font-semibold text-copper-400 uppercase tracking-widest">Sección Estantería</h3>
          <div>
            <label for="adm-shelf-eyebrow" class="admin-label">Etiqueta superior</label>
            <input id="adm-shelf-eyebrow" type="text" class="admin-input" />
          </div>
          <div>
            <label for="adm-shelf-title" class="admin-label">Título de estantería</label>
            <input id="adm-shelf-title" type="text" class="admin-input" />
          </div>
          <div>
            <label for="adm-shelf-desc" class="admin-label">Descripción de estantería</label>
            <textarea id="adm-shelf-desc" rows="2" class="admin-input resize-y"></textarea>
          </div>
        </div>

        <div class="pt-4 border-t border-white/10 space-y-3.5">
          <h3 class="text-xs font-semibold text-copper-400 uppercase tracking-widest">Boletín (Newsletter)</h3>
          <div>
            <label for="adm-news-eyebrow" class="admin-label">Etiqueta</label>
            <input id="adm-news-eyebrow" type="text" class="admin-input" />
          </div>
          <div>
            <label for="adm-news-title" class="admin-label">Título</label>
            <input id="adm-news-title" type="text" class="admin-input" />
          </div>
          <div>
            <label for="adm-news-desc" class="admin-label">Descripción</label>
            <textarea id="adm-news-desc" rows="2" class="admin-input resize-y"></textarea>
          </div>
          <div>
            <label for="adm-news-btn" class="admin-label">Texto del botón</label>
            <input id="adm-news-btn" type="text" class="admin-input" />
          </div>
        </div>

        <div class="pt-4 border-t border-white/10 space-y-3.5">
          <h3 class="text-xs font-semibold text-copper-400 uppercase tracking-widest">Pie de página</h3>
          <div>
            <label for="adm-footer-tagline" class="admin-label">Lema del pie de página</label>
            <input id="adm-footer-tagline" type="text" class="admin-input" />
          </div>
        </div>
      </div>

      <!-- TAB 3: EPISODIOS & AUDIO -->
      <div id="admin-pane-episodes" class="admin-pane hidden space-y-4">
        <div class="flex items-center justify-between gap-2">
          <div>
            <h3 class="text-sm font-semibold text-cream-50">Episodios y artículos</h3>
            <p class="text-[11px] text-cream-400">Sube audios MP3/WAV o usa rutas locales en <code class="text-cream-200">assets/audio/</code>.</p>
          </div>
          <button
            type="button"
            onclick="openEpisodeForm(null)"
            class="px-3.5 py-2 rounded-full bg-copper-500 hover:bg-copper-400 text-espresso-950 text-xs font-semibold transition-colors whitespace-nowrap"
          >
            + Nuevo episodio
          </button>
        </div>

        <div id="adm-episodes-list" class="space-y-2.5"></div>

        <form id="adm-episode-form" class="hidden space-y-4 p-4 rounded-2xl bg-espresso-950/90 border border-copper-500/35">
          <div class="flex items-center justify-between pb-2 border-b border-white/10">
            <h4 id="adm-ep-form-heading" class="text-xs font-semibold text-copper-400 uppercase tracking-widest">Editar episodio</h4>
            <button type="button" onclick="cancelEpisodeForm()" class="text-xs text-cream-400 hover:text-cream-100">Volver a la lista</button>
          </div>

          <input id="adm-ep-id" type="hidden" />

          <div class="grid grid-cols-2 sm:grid-cols-3 gap-3">
            <div>
              <label for="adm-ep-number" class="admin-label">Número</label>
              <input id="adm-ep-number" type="text" required placeholder="Ep. 05" class="admin-input" />
            </div>
            <div>
              <label for="adm-ep-category" class="admin-label">Categoría</label>
              <select id="adm-ep-category" class="admin-input"></select>
            </div>
            <div class="col-span-2 sm:col-span-1">
              <label for="adm-ep-date" class="admin-label">Fecha</label>
              <input id="adm-ep-date" type="text" placeholder="21 Dic, 2026" class="admin-input" />
            </div>
          </div>

          <div>
            <label for="adm-ep-title" class="admin-label">Título del artículo / episodio</label>
            <input id="adm-ep-title" type="text" required class="admin-input" />
          </div>

          <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
            <div>
              <label for="adm-ep-short" class="admin-label">Etiqueta corta del reproductor</label>
              <input id="adm-ep-short" type="text" required placeholder="Ep. 05 · Título breve" class="admin-input" />
            </div>
            <div class="grid grid-cols-2 gap-2">
              <div>
                <label for="adm-ep-duration" class="admin-label">Duración (MM:SS)</label>
                <input id="adm-ep-duration" type="text" placeholder="25:00" class="admin-input tabular-nums" />
              </div>
              <div>
                <label for="adm-ep-readtime" class="admin-label">Lectura</label>
                <input id="adm-ep-readtime" type="text" placeholder="5 min de lectura" class="admin-input" />
              </div>
            </div>
          </div>

          <div class="p-3.5 rounded-xl bg-espresso-900 border border-white/10 space-y-2.5">
            <div class="flex items-center justify-between">
              <span class="admin-label !mb-0 text-copper-400">Archivo de audio real</span>
              <span id="adm-ep-audio-status" class="text-[11px] text-cream-400 truncate max-w-[180px]">Sin audio (usa ambiente)</span>
            </div>
            <div class="flex flex-col sm:flex-row gap-2">
              <label class="inline-flex items-center justify-center gap-1.5 px-3 py-2 rounded-lg bg-copper-500/20 hover:bg-copper-500/30 border border-copper-500/40 text-copper-400 text-xs font-medium cursor-pointer whitespace-nowrap">
                <svg class="w-4 h-4" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M9 18V5l12-2v13"></path><circle cx="6" cy="18" r="3"></circle><circle cx="18" cy="16" r="3"></circle></svg>
                <span>Cargar MP3/WAV</span>
                <input id="adm-ep-audio-upload" type="file" accept="audio/*" class="hidden" />
              </label>
              <input id="adm-ep-audio-url" type="text" placeholder="URL o ruta (ej: assets/audio/ep01.mp3)" class="admin-input" />
              <button type="button" onclick="clearEpisodeAudioField()" class="px-2.5 py-2 rounded-lg border border-white/15 text-[11px] text-cream-300 hover:text-copper-400 whitespace-nowrap">Quitar</button>
            </div>
          </div>

          <div class="p-3.5 rounded-xl bg-espresso-900 border border-white/10 space-y-2.5">
            <div class="flex items-center justify-between">
              <span class="admin-label !mb-0">Imagen de portada del artículo (opcional)</span>
              <button type="button" onclick="clearEpisodeCoverField()" class="text-[11px] text-copper-400 hover:underline">Quitar</button>
            </div>
            <div class="flex flex-col sm:flex-row gap-2 items-center">
              <img id="adm-ep-cover-preview" src="" alt="Vista previa" class="hidden w-12 h-12 rounded-lg object-cover border border-white/15 flex-shrink-0" />
              <label class="inline-flex items-center justify-center gap-1.5 px-3 py-2 rounded-lg bg-white/5 hover:bg-white/10 border border-white/15 text-cream-200 text-xs font-medium cursor-pointer whitespace-nowrap">
                <span>Subir portada</span>
                <input id="adm-ep-cover-upload" type="file" accept="image/*" class="hidden" />
              </label>
              <input id="adm-ep-cover-url" type="text" placeholder="URL o ruta (ej: assets/img/ep01.jpg)" class="admin-input" />
            </div>
          </div>

          <div>
            <label for="adm-ep-book" class="admin-label">Libro recomendado</label>
            <input id="adm-ep-book" type="text" placeholder="Título — Autor" class="admin-input" />
          </div>

          <div>
            <label for="adm-ep-excerpt" class="admin-label">Resumen (aparece en la tarjeta)</label>
            <textarea id="adm-ep-excerpt" rows="2" required class="admin-input resize-y"></textarea>
          </div>

          <div>
            <label for="adm-ep-quote" class="admin-label">Cita destacada</label>
            <textarea id="adm-ep-quote" rows="2" class="admin-input resize-y"></textarea>
          </div>

          <div>
            <label for="adm-ep-body" class="admin-label">Texto completo del ensayo (separa párrafos con una línea en blanco)</label>
            <textarea id="adm-ep-body" rows="6" class="admin-input resize-y font-sans leading-relaxed"></textarea>
          </div>

          <div>
            <label for="adm-ep-timestamps" class="admin-label">Marcadores de audio (uno por línea: MM:SS | Título)</label>
            <textarea id="adm-ep-timestamps" rows="3" placeholder="01:15 | Inicio de la conversación&#10;12:40 | Lectura comentada" class="admin-input font-mono text-xs resize-y"></textarea>
          </div>

          <div id="adm-ep-comments-box" class="p-3 rounded-xl bg-espresso-900 border border-white/10 space-y-2 hidden">
            <span class="admin-label !mb-1">Moderar comentarios del episodio</span>
            <div id="adm-ep-comments-list" class="space-y-1.5"></div>
          </div>

          <div class="flex items-center justify-end gap-2.5 pt-2">
            <button type="button" onclick="cancelEpisodeForm()" class="px-4 py-2 rounded-full border border-white/15 text-xs text-cream-200 hover:bg-white/5">
              Cancelar
            </button>
            <button type="submit" class="px-5 py-2 rounded-full bg-copper-500 hover:bg-copper-400 text-espresso-950 text-xs font-semibold">
              Guardar episodio
            </button>
          </div>
        </form>
      </div>

      <!-- TAB 4: ESTANTERÍA -->
      <div id="admin-pane-bookshelf" class="admin-pane hidden space-y-4">
        <div class="flex items-center justify-between gap-2">
          <div>
            <h3 class="text-sm font-semibold text-cream-50">Mesa de noche (Libros)</h3>
            <p class="text-[11px] text-cream-400">Agrega o edita los libros recomendados en la estantería.</p>
          </div>
          <button
            type="button"
            onclick="openBookForm(null)"
            class="px-3.5 py-2 rounded-full bg-copper-500 hover:bg-copper-400 text-espresso-950 text-xs font-semibold transition-colors whitespace-nowrap"
          >
            + Nuevo libro
          </button>
        </div>

        <div id="adm-books-list" class="space-y-2.5"></div>

        <form id="adm-book-form" class="hidden space-y-3.5 p-4 rounded-2xl bg-espresso-950/90 border border-copper-500/35">
          <div class="flex items-center justify-between pb-2 border-b border-white/10">
            <h4 id="adm-book-form-heading" class="text-xs font-semibold text-copper-400 uppercase tracking-widest">Editar libro</h4>
            <button type="button" onclick="cancelBookForm()" class="text-xs text-cream-400 hover:text-cream-100">Volver</button>
          </div>
          <input id="adm-book-id" type="hidden" />
          <div class="grid grid-cols-2 gap-3">
            <div>
              <label for="adm-book-tag" class="admin-label">Etiqueta</label>
              <input id="adm-book-tag" type="text" placeholder="Episodio 01" class="admin-input" />
            </div>
            <div>
              <label for="adm-book-year" class="admin-label">Año</label>
              <input id="adm-book-year" type="text" placeholder="1929" class="admin-input" />
            </div>
          </div>
          <div>
            <label for="adm-book-title" class="admin-label">Título del libro</label>
            <input id="adm-book-title" type="text" required class="admin-input" />
          </div>
          <div>
            <label for="adm-book-author" class="admin-label">Autor(a)</label>
            <input id="adm-book-author" type="text" required class="admin-input" />
          </div>
          <div>
            <label for="adm-book-desc" class="admin-label">Reseña breve</label>
            <textarea id="adm-book-desc" rows="2" required class="admin-input resize-y"></textarea>
          </div>
          <div>
            <label for="adm-book-episode" class="admin-label">Enlazar al episodio</label>
            <select id="adm-book-episode" class="admin-input"></select>
          </div>
          <div class="p-3 rounded-xl bg-espresso-900 border border-white/10 space-y-2">
            <div class="flex items-center justify-between">
              <span class="admin-label !mb-0">Portada del libro (opcional)</span>
              <button type="button" onclick="clearBookCoverField()" class="text-[11px] text-copper-400 hover:underline">Quitar</button>
            </div>
            <div class="flex gap-2 items-center">
              <label class="px-3 py-1.5 rounded-lg bg-white/5 hover:bg-white/10 border border-white/15 text-xs text-cream-200 cursor-pointer whitespace-nowrap">
                Subir imagen
                <input id="adm-book-cover-upload" type="file" accept="image/*" class="hidden" />
              </label>
              <input id="adm-book-cover-url" type="text" placeholder="URL o ruta (ej: assets/img/libro.jpg)" class="admin-input" />
            </div>
          </div>
          <div class="flex justify-end gap-2 pt-2">
            <button type="button" onclick="cancelBookForm()" class="px-4 py-2 rounded-full border border-white/15 text-xs text-cream-200">Cancelar</button>
            <button type="submit" class="px-5 py-2 rounded-full bg-copper-500 hover:bg-copper-400 text-espresso-950 text-xs font-semibold">Guardar libro</button>
          </div>
        </form>
      </div>

      <!-- TAB 5: TEMA, RESPALDO & ACCESO -->
      <div id="admin-pane-theme" class="admin-pane hidden space-y-5">
        <div class="space-y-3.5">
          <h3 class="text-xs font-semibold text-copper-400 uppercase tracking-widest">Paleta de colores</h3>
          <!-- Botones generados dinámicamente desde THEME_PRESETS (js/variables.js) -->
          <div id="adm-theme-presets" class="flex flex-wrap gap-2"></div>

          <div class="grid grid-cols-3 gap-3">
            <label class="p-3 rounded-xl bg-espresso-950 border border-white/10 flex flex-col items-center gap-2 cursor-pointer">
              <span class="text-[11px] text-cream-300">Acento</span>
              <input id="adm-theme-accent" type="color" value="#df7e26" class="w-10 h-8 rounded cursor-pointer bg-transparent border-0" />
            </label>
            <label class="p-3 rounded-xl bg-espresso-950 border border-white/10 flex flex-col items-center gap-2 cursor-pointer">
              <span class="text-[11px] text-cream-300">Fondo</span>
              <input id="adm-theme-bg" type="color" value="#161310" class="w-10 h-8 rounded cursor-pointer bg-transparent border-0" />
            </label>
            <label class="p-3 rounded-xl bg-espresso-950 border border-white/10 flex flex-col items-center gap-2 cursor-pointer">
              <span class="text-[11px] text-cream-300">Texto</span>
              <input id="adm-theme-text" type="color" value="#ece7df" class="w-10 h-8 rounded cursor-pointer bg-transparent border-0" />
            </label>
          </div>
        </div>

        <div class="pt-4 border-t border-white/10 space-y-3">
          <h3 class="text-xs font-semibold text-copper-400 uppercase tracking-widest">Respaldo y archivos separados</h3>
          <p class="text-[11px] text-cream-400 leading-relaxed">
            Descarga tu contenido en JSON, guarda un HTML listo para publicar o explora y baja el proyecto dividido en <code class="text-cream-200">index.html</code>, <code class="text-cream-200">css/variables.css</code>, <code class="text-cream-200">css/utilities.css</code>, <code class="text-cream-200">css/styles.css</code>, <code class="text-cream-200">js/variables.js</code> y los demás módulos.
          </p>

          <div class="grid grid-cols-2 gap-2.5">
            <button
              type="button"
              onclick="exportBackupJson()"
              class="px-3 py-2.5 rounded-xl bg-espresso-950 hover:bg-espresso-800 border border-white/15 text-xs font-medium text-cream-100 transition-colors"
            >
              Exportar JSON
            </button>
            <label class="flex items-center justify-center px-3 py-2.5 rounded-xl bg-espresso-950 hover:bg-espresso-800 border border-white/15 text-xs font-medium text-cream-100 cursor-pointer transition-colors">
              <span>Importar JSON</span>
              <input id="adm-import-json" type="file" accept="application/json,.json" class="hidden" />
            </label>
          </div>

          <button
            type="button"
            onclick="exportStandaloneHtml()"
            class="w-full px-4 py-2.5 rounded-xl bg-copper-500 hover:bg-copper-400 text-espresso-950 text-xs font-semibold transition-colors"
          >
            Descargar HTML actualizado
          </button>

          <div class="grid grid-cols-2 gap-2.5">
            <button
              type="button"
              onclick="openCodeExplorer()"
              class="px-3 py-2.5 rounded-xl bg-copper-500/15 hover:bg-copper-500/25 border border-copper-500/40 text-xs font-medium text-copper-400 transition-colors"
            >
              Ver archivos
            </button>
            <button
              type="button"
              onclick="downloadModularZip()"
              class="px-3 py-2.5 rounded-xl bg-copper-500/15 hover:bg-copper-500/25 border border-copper-500/40 text-xs font-medium text-copper-400 transition-colors"
            >
              Descargar .zip
            </button>
          </div>
        </div>

        <div class="pt-4 border-t border-white/10 space-y-3">
          <h3 class="text-xs font-semibold text-copper-400 uppercase tracking-widest">Acceso privado al editor</h3>
          <p class="text-[11px] text-cream-400 leading-relaxed">
            Todos los botones de edición están ocultos para el público. Para abrir este panel usa <strong class="text-cream-200">Ctrl+Shift+E</strong> (o <strong class="text-cream-200">Cmd+Shift+E</strong>), haz <strong class="text-cream-200">5 clics</strong> en el logotipo o el <strong class="text-cream-200">0</strong> del pie, o agrega <code class="text-cream-200">?admin</code> a la URL.
          </p>

          <form id="adm-pin-form" class="flex flex-col sm:flex-row gap-2">
            <input
              id="adm-new-pin"
              type="password"
              minlength="4"
              placeholder="Nueva clave (mín. 4 caracteres)"
              class="admin-input"
            />
            <button type="submit" class="px-4 py-2 rounded-xl bg-espresso-950 hover:bg-espresso-800 border border-copper-500/40 text-xs font-medium text-copper-400 whitespace-nowrap transition-colors">
              Guardar clave
            </button>
          </form>

          <button
            type="button"
            onclick="lockAdminSession()"
            class="w-full px-4 py-2.5 rounded-xl bg-white/5 hover:bg-white/10 border border-white/15 text-xs font-medium text-cream-100 transition-colors"
          >
            Ocultar editor y ver como público
          </button>

          <p class="text-[10px] text-cream-400/80 leading-relaxed">
            Nota: al ser un sitio estático sin servidor, esta clave oculta y bloquea el editor frente a visitantes casuales. Para seguridad real con usuarios y sesiones, se requiere un backend o CMS.
          </p>
        </div>

        <div class="pt-4 border-t border-white/10">
          <button
            id="adm-reset-btn"
            type="button"
            onclick="handleResetSiteClick()"
            class="w-full px-4 py-2.5 rounded-xl border border-red-500/35 text-red-300 hover:bg-red-500/10 text-xs font-medium transition-colors"
          >
            Restaurar valores originales
          </button>
          <p id="adm-reset-hint" class="hidden text-[11px] text-red-300/90 text-center mt-2">
            Vuelve a hacer clic para confirmar la restauración completa.
          </p>
        </div>
      </div>
    </div>

    <div class="px-5 py-3 border-t border-white/10 bg-espresso-950/80 flex items-center justify-between text-[11px] text-cream-400">
      <span class="inline-flex items-center gap-1.5">
        <span class="w-1.5 h-1.5 rounded-full bg-copper-500"></span>
        <span>Modo offline activo · sin CDN</span>
      </span>
      <div class="flex items-center gap-3">
        <button type="button" onclick="lockAdminSession()" class="text-cream-300 hover:text-cream-100 transition-colors">
          Ocultar editor
        </button>
        <button type="button" onclick="closeAdminPanel()" class="text-copper-400 hover:text-copper-300 font-medium">
          Listo ✓
        </button>
      </div>
    </div>
  </aside>

  <!-- ===================================================================== -->
  <!-- MODULAR CODE EXPLORER MODAL                                           -->
  <!-- ===================================================================== -->
  <div id="code-explorer-modal" class="fixed inset-0 z-50 hidden items-center justify-center p-3 sm:p-6 bg-black/80 backdrop-blur-md">
    <div class="relative w-full max-w-5xl max-h-[90vh] flex flex-col rounded-2xl bg-espresso-900 border border-copper-500/35 shadow-2xl overflow-hidden">
      <div class="px-5 py-4 border-b border-white/10 bg-espresso-950/80 flex flex-wrap items-center justify-between gap-3">
        <div class="flex items-center gap-2.5 min-w-0">
          <span class="w-8 h-8 rounded-lg bg-copper-500/20 border border-copper-500/40 flex items-center justify-center text-copper-400 flex-shrink-0">
            <svg class="w-4 h-4" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M22 19a2 2 0 0 1-2 2H4a2 2 0 0 1-2-2V5a2 2 0 0 1 2-2h5l2 3h9a2 2 0 0 1 2 2z"></path></svg>
          </span>
          <div class="min-w-0">
            <h2 class="text-sm font-semibold text-cream-50 truncate">Arquitectura modular — Offline &amp; Variables</h2>
            <p class="text-[11px] text-cream-400 truncate">HTML, CSS (variables + utilidades locales) y módulos JS listos para Acode / Termux</p>
          </div>
        </div>

        <div class="flex items-center gap-2">
          <button
            type="button"
            onclick="downloadModularZip()"
            class="inline-flex items-center gap-1.5 px-3.5 py-2 rounded-full bg-copper-500 hover:bg-copper-400 text-espresso-950 text-xs font-semibold transition-colors whitespace-nowrap"
          >
            <svg class="w-3.5 h-3.5" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M21 15v4a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2v-4"></path><polyline points="7 10 12 15 17 10"></polyline><line x1="12" y1="15" x2="12" y2="3"></line></svg>
            <span>Descargar proyecto (.zip)</span>
          </button>
          <button
            type="button"
            onclick="closeCodeExplorer()"
            aria-label="Cerrar explorador de archivos"
            class="p-2 rounded-full text-cream-300 hover:text-cream-50 hover:bg-white/10 transition-colors"
          >
            <svg class="w-5 h-5" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><line x1="18" y1="6" x2="6" y2="18"></line><line x1="6" y1="6" x2="18" y2="18"></line></svg>
          </button>
        </div>
      </div>

      <div class="flex-1 min-h-0 flex flex-col md:flex-row overflow-hidden">
        <aside class="w-full md:w-64 lg:w-72 border-b md:border-b-0 md:border-r border-white/10 bg-espresso-950/60 overflow-y-auto max-h-44 md:max-h-none p-3">
          <p class="px-2 pb-2 text-[10px] font-semibold uppercase tracking-widest text-cream-400">capitulo-cero/</p>
          <div id="explorer-file-list" class="space-y-1"></div>
        </aside>

        <div class="flex-1 min-w-0 min-h-0 flex flex-col bg-espresso-950/30">
          <div class="px-4 py-2.5 border-b border-white/10 flex flex-wrap items-center justify-between gap-2 bg-espresso-900/80">
            <div class="min-w-0">
              <p id="explorer-active-path" class="text-xs font-mono font-semibold text-copper-400 truncate">index.html</p>
              <p id="explorer-active-desc" class="text-[11px] text-cream-400 truncate">Estructura HTML limpia</p>
            </div>
            <div class="flex items-center gap-2 flex-shrink-0">
              <button
                type="button"
                onclick="copyActiveExplorerFile()"
                class="px-3 py-1.5 rounded-lg bg-white/5 hover:bg-white/10 border border-white/15 text-[11px] font-medium text-cream-100 transition-colors"
              >
                Copiar código
              </button>
              <button
                type="button"
                onclick="downloadActiveExplorerFile()"
                class="px-3 py-1.5 rounded-lg bg-copper-500/15 hover:bg-copper-500/25 border border-copper-500/40 text-[11px] font-medium text-copper-400 transition-colors"
              >
                Descargar archivo
              </button>
            </div>
          </div>

          <pre class="flex-1 overflow-auto p-4 text-[11px] sm:text-xs font-mono text-cream-100/90 leading-relaxed whitespace-pre selection:bg-copper-500/30"><code id="explorer-code-view"></code></pre>
        </div>
      </div>

      <div class="px-5 py-2.5 border-t border-white/10 bg-espresso-950/80 flex flex-wrap items-center justify-between gap-2 text-[11px] text-cream-400">
        <span>Incluye .nojekyll para GitHub Pages y rutas locales assets/ listas.</span>
        <span class="text-cream-300">Descomprime el .zip y ábrelo en Acode + Termux o VS Code.</span>
      </div>
    </div>
  </div>

  <!-- ===================================================================== -->
  <!-- APPLICATION LOGIC: SEPARATED MODULES                                  -->
  <!-- ===================================================================== -->

  <!-- MODULE 0: js/variables.js — Centralized app config, paths, presets & constants -->
  <script id="mod-variables-js" data-export-path="js/variables.js">
    // -----------------------------------------------------------------------
    // 0. CENTRALIZED VARIABLES & SYSTEM CONFIGURATION (js/variables.js)
    // Ajusta aquí rutas locales, comportamiento del reproductor,
    // acceso privado y paletas rápidas del panel de administrador.
    // -----------------------------------------------------------------------
    const APP_CONFIG = {
      projectFolder: "capitulo-cero",
      zipFilename: "capitulo-cero-proyecto.zip",
      backupFilename: "capitulo-cero-respaldo.json",

      // Rutas locales sugeridas para Acode + Termux
      paths: {
        audioDir: "assets/audio/",
        imgDir: "assets/img/",
        fontsDir: "assets/fonts/"
      },

      // Almacenamiento: déjalo en false mientras editas js/data.js desde Acode
      // para evitar que datos guardados en el navegador oculten tus cambios.
      autoSaveLocal: false,
      storageKeys: {
        adminUnlocked: "cc_admin_unlocked",
        siteSnapshot: "cc_site_snapshot_v1"
      },

      // Acceso privado al editor (clave inicial: "0000" -> Base64 "MDAwMA==")
      admin: {
        defaultKeyEncoded: "MDAwMA==",
        minKeyLength: 4,
        unlockTaps: 5,
        tapWindowMs: 2200,
        queryParam: "admin"
      },

      // Parámetros del reproductor y sintetizador ambiental de respaldo
      audio: {
        seekStepSeconds: 10,
        prevRestartThresholdSec: 8,
        ambientFreq1: 110,       // Nota La (Hz)
        ambientFreq2: 164.81,    // Quinta Mi (Hz)
        ambientLowpassHz: 380,
        ambientVolume: 0.018
      },

      // Tiempos de interfaz (milisegundos)
      ui: {
        toastDurationMs: 2900,
        drawerTransitionMs: 280,
        resetConfirmTimeoutMs: 4500,
        miniPlayerMinScrollPx: 320,
        miniPlayerHeroRatio: 0.72
      }
    };

    // Paletas rápidas mostradas en Tema y respaldo
    const THEME_PRESETS = [
      { id: "copper", label: "Cobre clásico", accent: "#df7e26", bg: "#161310", text: "#ece7df" },
      { id: "amber", label: "Ámbar editorial", accent: "#d4a348", bg: "#141210", text: "#f3ece0" },
      { id: "terracotta", label: "Terracota", accent: "#c86446", bg: "#171110", text: "#f1e7e2" },
      { id: "sage", label: "Salvia", accent: "#7ba37e", bg: "#111512", text: "#e8ede9" },
      { id: "wine", label: "Vino tenue", accent: "#b85c6b", bg: "#161113", text: "#efe6e8" }
    ];
  </script>

  <!-- MODULE 1: js/data.js — Editable defaults, schema & snapshot hydration -->
  <script id="mod-data" data-export-path="js/data.js">
    // -----------------------------------------------------------------------
    // 1. DEFAULT & EDITABLE SITE CONFIGURATION, EPISODES & BOOKSHELF DATA
    // -----------------------------------------------------------------------
    const defaultSiteConfig = {
      brandName: "Capítulo Cero",
      logoUrl: "",
      heroBgUrl: "",
      heroEyebrow: "Empieza de nuevo escuchando nuestro",
      heroWord1: "POD",
      heroWord2: "CAST",
      heroShowMic: true,
      heroDescription: "Libros reales, pausas necesarias y una conversación cercana para acompañarte cuando toca empezar un nuevo capítulo.",
      heroScrollLabel: "Notas & Blog",
      drawerQuote: "“Una conversación cercana para acompañarte cuando toca empezar un nuevo capítulo.”",
      drawerSeason: "Temporada 01 · Ciudad de México",
      blogEyebrow: "Bitácora Literaria & Ensayos",
      blogTitlePrefix: "Cuaderno de",
      blogTitleAccent: "Capítulo Cero",
      blogDescription: "Ensayos breves, reseñas honestas y notas de cada episodio para leer con calma mientras suena la conversación.",
      categories: ["Nuevos comienzos", "Libros reales", "Pausas necesarias"],
      featuredEpisodeId: 0,
      bookshelfEyebrow: "Libros Reales",
      bookshelfTitle: "La mesa de noche de Capítulo Cero",
      bookshelfDescription: "Obras subrayadas que inspiraron nuestras conversaciones recientes. Haz clic en cualquiera para ir al capítulo correspondiente.",
      newsletterEyebrow: "Carta Dominical",
      newsletterTitle: "Recibe cada nuevo capítulo en tu correo",
      newsletterDescription: "Sin ruido ni algoritmos. Una carta cada domingo con el nuevo episodio, tres fragmentos subrayados y una pregunta para tu semana.",
      newsletterBtnText: "Suscribirme",
      footerTagline: "— Libros reales y pausas necesarias.",
      adminKeyEncoded: APP_CONFIG.admin.defaultKeyEncoded
    };

    const defaultThemeConfig = {
      accentHex: THEME_PRESETS[0].accent,
      bgHex: THEME_PRESETS[0].bg,
      textHex: THEME_PRESETS[0].text
    };

    const defaultEpisodes = [
      {
        id: 0,
        number: "Ep. 01",
        category: "Nuevos comienzos",
        date: "18 Dic, 2026",
        readTime: "6 min de lectura",
        durationSec: 1725,
        initialSec: 252,
        title: "El arte de volver a la página uno sin miedo al borrón",
        shortLabel: "Ep. 01 · El arte de volver a la página uno",
        book: "Una habitación propia — Virginia Woolf",
        audioUrl: "",
        audioName: "",
        coverUrl: "",
        excerpt: "Hay etapas en las que insistir en un párrafo mal escrito solo agota la voz. Hablamos sobre cerrar el cuaderno a tiempo y abrir una hoja limpia con más oficio.",
        quote: "Empezar de nuevo no borra el camino: te entrega el mapa que no tenías la primera vez.",
        paragraphs: [
          "Solemos imaginar los reinicios como grandes rupturas teatrales, cuando en la vida real casi siempre empiezan en silencio: una taza tibia sobre la mesa, un cajón que finalmente se ordena o un libro abandonado que volvemos a abrir en el capítulo uno.",
          "En este primer episodio conversamos sobre la culpa que acompaña al cambio de rumbo. La cultura de la productividad nos exige sostener cada decisión para siempre, pero la literatura nos enseña algo distinto: los mejores personajes evolucionan precisamente cuando aceptan que la historia tomó un giro inesperado.",
          "Virginia Woolf escribía sobre la necesidad de contar con espacio propio y tiempo sin interrupciones para pensar con honestidad. Hoy ese cuarto propio también puede ser una pausa semanal donde te permites revisar qué párrafos ya no te representan y cuáles merecen ser reescritos con calma."
        ],
        timestamps: [
          { timeSec: 45, label: "00:45 · Por qué nos cuesta soltar el borrador" },
          { timeSec: 252, label: "04:12 · La diferencia entre rendirse y empezar de nuevo" },
          { timeSec: 710, label: "11:50 · Lectura comentada de Virginia Woolf" },
          { timeSec: 1290, label: "21:30 · Tres preguntas para tu capítulo cero" }
        ],
        comments: [
          { author: "Mariana G.", text: "Me acompañó camino a casa justo en una semana de muchos cambios. Gracias por la calma." },
          { author: "Diego R.", text: "Subrayé la frase del mapa que no tenías la primera vez." }
        ]
      },
      {
        id: 1,
        number: "Ep. 02",
        category: "Libros reales",
        date: "11 Dic, 2026",
        readTime: "5 min de lectura",
        durationSec: 1580,
        initialSec: 0,
        title: "Subrayar con lápiz: la conversación secreta con los libros que nos salvan",
        shortLabel: "Ep. 02 · Subrayar con lápiz",
        book: "El infinito en un junco — Irene Vallejo",
        audioUrl: "",
        audioName: "",
        coverUrl: "",
        excerpt: "Los márgenes anotados guardan la memoria de quiénes fuimos al leer una frase. Un ensayo sobre bibliotecas vivas, préstamos generosos y relecturas honestas.",
        quote: "Un libro prestado con notas a lápiz es una carta que se contesta años después.",
        paragraphs: [
          "Existe un debate antiguo entre quienes mantienen sus ejemplares impecables y quienes doblan esquinas y llenan los márgenes de fechas. En Capítulo Cero nos inclinamos por el papel vivido: las marcas discretas convierten una edición en un diario compartido.",
          "Repasamos algunos pasajes de Irene Vallejo para recordar que la lectura nació como un gesto colectivo y resistente. Volver a un libro que leíste hace cinco años revela cuánto cambiaron tus preguntas, incluso cuando las palabras permanecen idénticas.",
          "Al final del episodio te proponemos elegir un libro de tu repisa, buscar un párrafo subrayado y escribir en una hoja aparte por qué hoy te suena diferente."
        ],
        timestamps: [
          { timeSec: 30, label: "00:30 · Rituales de lectura nocturna" },
          { timeSec: 420, label: "07:00 · Los libros como refugio portátil" },
          { timeSec: 980, label: "16:20 · Qué revela una relectura después de años" }
        ],
        comments: [
          { author: "Sofía L.", text: "Siempre anoto la ciudad donde estoy terminando cada libro." }
        ]
      },
      {
        id: 2,
        number: "Ep. 03",
        category: "Pausas necesarias",
        date: "04 Dic, 2026",
        readTime: "4 min de lectura",
        durationSec: 1395,
        initialSec: 0,
        title: "El peso del silencio entre dos capítulos importantes",
        shortLabel: "Ep. 03 · El peso del silencio",
        book: "El libro del desasosiego — Fernando Pessoa",
        audioUrl: "",
        audioName: "",
        coverUrl: "",
        excerpt: "No todo momento de quietud es estancamiento. Aprendemos a habitar los intermedios antes de llenar la agenda con respuestas apresuradas.",
        quote: "La pausa no detiene la música: le da forma para que puedas escucharla.",
        paragraphs: [
          "Vivimos rodeados de pantallas que confunden el descanso con el desplazamiento infinito. Cuando finalmente apagamos el ruido, aparece un silencio incómodo que en realidad es el espacio donde decantan las ideas.",
          "En este episodio leemos fragmentos breves de Fernando Pessoa y exploramos pequeñas rutinas de desconexión: caminar sin audífonos una cuadra, escribir tres líneas a mano al despertar y aceptar que no todas las decisiones tienen que cerrarse hoy.",
          "Las transiciones piden paciencia. Igual que en la narración literaria, el espacio en blanco antes del siguiente título prepara al lector para recibir lo que viene."
        ],
        timestamps: [
          { timeSec: 60, label: "01:00 · Por qué le tememos al tiempo sin agenda" },
          { timeSec: 540, label: "09:00 · Lectura breve de Pessoa" },
          { timeSec: 1080, label: "18:00 · Una pausa práctica para esta semana" }
        ],
        comments: [
          { author: "Tomás P.", text: "Perfecto para escucharlo un domingo por la mañana con café." }
        ]
      },
      {
        id: 3,
        number: "Ep. 04",
        category: "Libros reales",
        date: "27 Nov, 2026",
        readTime: "5 min de lectura",
        durationSec: 1460,
        initialSec: 0,
        title: "Cartas que nunca enviamos: escribir para ordenar el caos",
        shortLabel: "Ep. 04 · Cartas que nunca enviamos",
        book: "Cartas a un joven poeta — Rainer Maria Rilke",
        audioUrl: "",
        audioName: "",
        coverUrl: "",
        excerpt: "La correspondencia íntima como herramienta de claridad mental y compañía. Una charla sobre preguntas que se habitan con el tiempo.",
        quote: "Vive ahora las preguntas; quizá poco a poco, sin advertirlo, vayas viviendo la respuesta.",
        paragraphs: [
          "Escribir una carta que nadie va a recibir tiene una libertad particular: no necesitas convencer, impresionar ni sonar resuelto. Solo poner sobre el papel la verdad tal como se siente en ese instante.",
          "Revisamos la correspondencia entre Rilke y Franz Xaver Kappus para subrayar la paciencia que exige cualquier proceso creativo o personal. A veces una conversación honesta contigo mismo vale más que diez consejos externos.",
          "Antes de cerrar el capítulo, te dejamos una consigna sencilla: redactar media página dirigida a la versión de ti que estaba empezando el año."
        ],
        timestamps: [
          { timeSec: 50, label: "00:50 · El valor de escribir sin audiencia" },
          { timeSec: 495, label: "08:15 · Rilke y el arte de esperar respuestas" },
          { timeSec: 1120, label: "18:40 · Ejercicio de carta al cierre de ciclo" }
        ],
        comments: []
      }
    ];

    const defaultBookshelf = [
      {
        id: 0,
        tag: "Episodio 01",
        year: "1929",
        title: "Una habitación propia",
        author: "Virginia Woolf",
        description: "Un ensayo luminoso sobre el espacio mental y material necesario para crear y empezar de nuevo.",
        coverUrl: "",
        linkedEpisodeId: 0
      },
      {
        id: 1,
        tag: "Episodio 02",
        year: "2019",
        title: "El infinito en un junco",
        author: "Irene Vallejo",
        description: "Un recorrido cálido por la historia del libro y las personas que lo protegieron a lo largo de los siglos.",
        coverUrl: "",
        linkedEpisodeId: 1
      },
      {
        id: 2,
        tag: "Episodio 03",
        year: "1982",
        title: "El libro del desasosiego",
        author: "Fernando Pessoa",
        description: "Fragmentos íntimos para leer despacio en tardes lluviosas y hacer las paces con la incertidumbre.",
        coverUrl: "",
        linkedEpisodeId: 2
      }
    ];

    function deepClone(obj) {
      return JSON.parse(JSON.stringify(obj));
    }

    let siteConfig = deepClone(defaultSiteConfig);
    let themeConfig = deepClone(defaultThemeConfig);
    let episodes = deepClone(defaultEpisodes);
    let bookshelf = deepClone(defaultBookshelf);

    function applySnapshotObject(snap) {
      if (!snap || typeof snap !== "object") return;
      if (snap.siteConfig) siteConfig = { ...siteConfig, ...snap.siteConfig };
      if (snap.themeConfig) themeConfig = { ...themeConfig, ...snap.themeConfig };
      if (Array.isArray(snap.episodes) && snap.episodes.length) episodes = snap.episodes;
      if (Array.isArray(snap.bookshelf)) bookshelf = snap.bookshelf;
    }

    // 1) Snapshot embebido en HTML exportado
    if (window.__CAPITULO_CERO_SNAPSHOT__) {
      applySnapshotObject(window.__CAPITULO_CERO_SNAPSHOT__);
    } else if (APP_CONFIG.autoSaveLocal) {
      // 2) Persistencia local opcional (activable en js/variables.js)
      try {
        const stored = localStorage.getItem(APP_CONFIG.storageKeys.siteSnapshot);
        if (stored) applySnapshotObject(JSON.parse(stored));
      } catch (e) {}
    }
  </script>

  <!-- MODULE 2: js/state.js — Centralized runtime UI & playback state -->
  <script id="mod-state" data-export-path="js/state.js">
    // -----------------------------------------------------------------------
    // 2. CENTRALIZED APPLICATION STATE
    // -----------------------------------------------------------------------
    let currentEpisodeIndex = 0;
    let currentSeconds = episodes[0]?.initialSec ?? 0;
    let isPlaying = true;
    let isAudioActive = false;
    let isLiked = false;
    let isShuffle = false;
    let isRepeat = false;
    let activeCategory = "Todos";
    let currentModalEpisodeId = null;

    let toastTimer = null;
    let playbackTimer = null;
    let isScrubbing = false;

    let isDirectEditMode = false;
    let isPeekingLive = false;
    let pendingDeleteEpisodeId = null;
    let pendingDeleteBookId = null;
    let resetConfirmTimer = null;

    let tempEpisodeAudioUrl = "";
    let tempEpisodeAudioName = "";
    let tempEpisodeCoverUrl = "";
    let tempBookCoverUrl = "";

    let activeExplorerFilePath = "index.html";
    let cachedModularFiles = [];
    let drawerCloseTimer = null;
    let isAdminUnlocked = false;
    let pendingAdminAction = null;
    let secretTapCount = 0;
    let secretTapTimer = null;
    let adminLockTimer = null;
  </script>

  <!-- MODULE 3: js/utils.js — Pure helpers, color math, local paths & toasts -->
  <script id="mod-utils" data-export-path="js/utils.js">
    // -----------------------------------------------------------------------
    // 3. UTILITY & FORMATTING HELPERS
    // -----------------------------------------------------------------------
    function escapeHtml(value) {
      return String(value ?? "")
        .replace(/&/g, "&amp;")
        .replace(/</g, "&lt;")
        .replace(/>/g, "&gt;")
        .replace(/"/g, "&quot;")
        .replace(/'/g, "&#39;");
    }

    // Permite URLs seguras (http/https/blob/data:) y rutas relativas locales (assets/img/..., ./assets/audio/...)
    function sanitizeMediaUrl(url, kind = "image") {
      const trimmed = String(url ?? "").trim();
      if (!trimmed) return "";
      if (/^(https?:\/\/|blob:)/i.test(trimmed)) return trimmed;
      if (kind === "image" && /^data:image\/(?!svg\+xml)/i.test(trimmed)) return trimmed;
      if (kind === "audio" && /^data:audio\//i.test(trimmed)) return trimmed;
      if (!/^[a-zA-Z][a-zA-Z0-9+.-]*:/.test(trimmed) && !trimmed.startsWith("//") && !/[<>]/.test(trimmed)) {
        return trimmed;
      }
      return "";
    }

    function normalizeHex(hex, fallback = "#df7e26") {
      const clean = String(hex ?? "").trim().replace("#", "");
      if (/^[0-9a-f]{3}$/i.test(clean)) {
        return "#" + clean.split("").map(c => c + c).join("");
      }
      if (/^[0-9a-f]{6}$/i.test(clean)) {
        return "#" + clean.toLowerCase();
      }
      return fallback;
    }

    function adjustHexColor(hex, delta) {
      const norm = normalizeHex(hex).slice(1);
      const r = Math.max(0, Math.min(255, parseInt(norm.slice(0, 2), 16) + delta));
      const g = Math.max(0, Math.min(255, parseInt(norm.slice(2, 4), 16) + delta));
      const b = Math.max(0, Math.min(255, parseInt(norm.slice(4, 6), 16) + delta));
      return "#" + [r, g, b].map(v => v.toString(16).padStart(2, "0")).join("");
    }

    function hexToRgbTriplet(hex, fallback = "223 126 38") {
      const norm = normalizeHex(hex, "").slice(1);
      if (norm.length !== 6) return fallback;
      const r = parseInt(norm.slice(0, 2), 16);
      const g = parseInt(norm.slice(2, 4), 16);
      const b = parseInt(norm.slice(4, 6), 16);
      return `${r} ${g} ${b}`;
    }

    function formatTime(totalSec) {
      const safe = Math.max(0, Math.floor(Number(totalSec) || 0));
      const mins = Math.floor(safe / 60);
      const secs = safe % 60;
      return `${String(mins).padStart(2, "0")}:${String(secs).padStart(2, "0")}`;
    }

    function parseDurationToSeconds(text) {
      const parts = String(text ?? "").trim().split(":").map(n => parseInt(n, 10));
      if (parts.length === 2 && !isNaN(parts[0]) && !isNaN(parts[1])) {
        return Math.max(0, parts[0] * 60 + parts[1]);
      }
      if (parts.length === 3 && parts.every(n => !isNaN(n))) {
        return Math.max(0, parts[0] * 3600 + parts[1] * 60 + parts[2]);
      }
      const single = parseInt(String(text ?? ""), 10);
      return isNaN(single) ? 900 : Math.max(0, single);
    }

    function formatBytes(bytes) {
      const safe = Math.max(0, Number(bytes) || 0);
      if (safe < 1024) return `${safe} B`;
      const kb = safe / 1024;
      if (kb < 1024) return `${kb.toFixed(1)} KB`;
      return `${(kb / 1024).toFixed(2)} MB`;
    }

    function showToast(message) {
      const banner = document.getElementById("toast-banner");
      const msgEl = document.getElementById("toast-message");
      if (!banner || !msgEl) return;
      msgEl.textContent = message;
      banner.classList.remove("-translate-y-20", "opacity-0");
      banner.classList.add("translate-y-0", "opacity-100");
      clearTimeout(toastTimer);
      toastTimer = setTimeout(() => {
        banner.classList.add("-translate-y-20", "opacity-0");
        banner.classList.remove("translate-y-0", "opacity-100");
      }, APP_CONFIG.ui.toastDurationMs);
    }

    function copyTextToClipboard(text, successMessage, fallbackMessage) {
      try {
        const temp = document.createElement("textarea");
        temp.value = text;
        temp.setAttribute("readonly", "");
        temp.style.position = "fixed";
        temp.style.left = "-9999px";
        document.body.appendChild(temp);
        temp.select();
        const ok = document.execCommand("copy");
        document.body.removeChild(temp);
        showToast(ok ? successMessage : fallbackMessage);
      } catch (e) {
        showToast(fallbackMessage);
      }
    }

    function copyShareLink() {
      copyTextToClipboard(
        window.location.href,
        "Enlace de Capítulo Cero copiado al portapapeles",
        "Comparte Capítulo Cero con tus amigos lectores"
      );
    }

    function encodeAccessKey(rawKey) {
      try {
        return btoa(unescape(encodeURIComponent(String(rawKey ?? ""))));
      } catch (e) {
        return String(rawKey ?? "");
      }
    }

    function persistIfEnabled() {
      if (!APP_CONFIG.autoSaveLocal || typeof buildCleanSnapshot !== "function") return;
      try {
        localStorage.setItem(APP_CONFIG.storageKeys.siteSnapshot, JSON.stringify(buildCleanSnapshot()));
      } catch (e) {}
    }
  </script>

  <!-- MODULE 4: js/audio.js — Ambient Web Audio fallback, MP3/WAV & scrubber -->
  <script id="mod-audio" data-export-path="js/audio.js">
    // -----------------------------------------------------------------------
    // 4. AUDIO ENGINE (REAL MP3/WAV + WARM AMBIENT SYNTH FALLBACK) & SCRUBBER
    // -----------------------------------------------------------------------
    const realAudio = document.getElementById("real-audio-player");
    let audioCtx = null;
    let ambientNodes = null;
    let loadedAudioSrc = "";

    function ensureAudioContext() {
      const Ctx = window.AudioContext || window.webkitAudioContext;
      if (!Ctx) return null;
      if (!audioCtx) {
        audioCtx = new Ctx();
      }
      if (audioCtx.state === "suspended") {
        audioCtx.resume().catch(() => {});
      }
      return audioCtx;
    }

    function startAmbientSound() {
      try {
        const ctx = ensureAudioContext();
        if (!ctx || ambientNodes) return;

        const gain = ctx.createGain();
        const filter = ctx.createBiquadFilter();
        filter.type = "lowpass";
        filter.frequency.value = APP_CONFIG.audio.ambientLowpassHz;

        const osc1 = ctx.createOscillator();
        const osc2 = ctx.createOscillator();
        osc1.type = "sine";
        osc2.type = "triangle";
        osc1.frequency.value = APP_CONFIG.audio.ambientFreq1;
        osc2.frequency.value = APP_CONFIG.audio.ambientFreq2;

        gain.gain.setValueAtTime(0.0001, ctx.currentTime);
        gain.gain.exponentialRampToValueAtTime(APP_CONFIG.audio.ambientVolume, ctx.currentTime + 0.6);

        osc1.connect(filter);
        osc2.connect(filter);
        filter.connect(gain);
        gain.connect(ctx.destination);

        osc1.start();
        osc2.start();
        ambientNodes = { osc1, osc2, gain };
      } catch (e) {
        ambientNodes = null;
      }
    }

    function stopAmbientSound() {
      if (!ambientNodes) return;
      try {
        const { osc1, osc2, gain } = ambientNodes;
        if (audioCtx) {
          gain.gain.setTargetAtTime(0.0001, audioCtx.currentTime, 0.08);
          setTimeout(() => {
            try { osc1.stop(); osc2.stop(); } catch (err) {}
          }, 180);
        } else {
          osc1.stop();
          osc2.stop();
        }
      } catch (e) {}
      ambientNodes = null;
    }

    function syncEpisodeAudioSource(ep) {
      if (!realAudio) return;
      const src = ep ? sanitizeMediaUrl(ep.audioUrl, "audio") : "";
      if (!src) {
        realAudio.pause();
        if (loadedAudioSrc) {
          realAudio.removeAttribute("src");
          realAudio.load();
          loadedAudioSrc = "";
        }
        return;
      }
      if (loadedAudioSrc !== src) {
        stopAmbientSound();
        realAudio.src = src;
        realAudio.currentTime = Math.min(currentSeconds, ep.durationSec || currentSeconds);
        loadedAudioSrc = src;
      }
    }

    function startProgressTicker() {
      clearInterval(playbackTimer);
      playbackTimer = setInterval(() => {
        if (!isPlaying || isScrubbing) return;
        const ep = episodes[currentEpisodeIndex];
        if (!ep) return;
        if (sanitizeMediaUrl(ep.audioUrl, "audio")) return;

        currentSeconds += 1;
        if (currentSeconds >= ep.durationSec) {
          if (isRepeat) {
            currentSeconds = 0;
          } else {
            nextEpisode();
            return;
          }
        }
        updatePlayerUI();
      }, 1000);
    }

    function updatePlayerUI() {
      const ep = episodes[currentEpisodeIndex];
      if (!ep) return;

      const total = Math.max(1, Number(ep.durationSec) || 1);
      const safeCurrent = Math.max(0, Math.min(total, Number(currentSeconds) || 0));
      currentSeconds = safeCurrent;
      const pct = Math.max(0, Math.min(100, (safeCurrent / total) * 100));

      const setTxt = (id, txt) => {
        const el = document.getElementById(id);
        if (el) el.textContent = txt;
      };

      setTxt("hero-episode-label", ep.shortLabel || `${ep.number} · ${ep.title}`);
      setTxt("mini-title", ep.shortLabel || `${ep.number} · ${ep.title}`);
      setTxt("hero-current-time", formatTime(safeCurrent));
      setTxt("hero-total-time", formatTime(total));
      setTxt("mini-current-time", formatTime(safeCurrent));
      setTxt("mini-total-time", formatTime(total));

      const fill = document.getElementById("hero-progress-fill");
      const thumb = document.getElementById("hero-scrubber-thumb");
      const scrubber = document.getElementById("hero-scrubber");
      if (fill) fill.style.width = `${pct.toFixed(2)}%`;
      if (thumb) thumb.style.left = `${pct.toFixed(2)}%`;
      if (scrubber) {
        scrubber.setAttribute("aria-valuemax", String(Math.floor(total)));
        scrubber.setAttribute("aria-valuenow", String(Math.floor(safeCurrent)));
      }

      const iconPause = document.getElementById("icon-pause");
      const iconPlay = document.getElementById("icon-play");
      const miniPause = document.getElementById("mini-icon-pause");
      const miniPlay = document.getElementById("mini-icon-play");
      const heroPlayBtn = document.getElementById("btn-play-pause");

      if (iconPause) iconPause.classList.toggle("hidden", !isPlaying);
      if (iconPlay) iconPlay.classList.toggle("hidden", isPlaying);
      if (miniPause) miniPause.classList.toggle("hidden", !isPlaying);
      if (miniPlay) miniPlay.classList.toggle("hidden", isPlaying);
      if (heroPlayBtn) heroPlayBtn.classList.toggle("play-ring-active", isPlaying && isAudioActive);
    }

    function togglePlayback() {
      const ep = episodes[currentEpisodeIndex];
      if (!ep) return;

      isPlaying = !isPlaying;
      syncEpisodeAudioSource(ep);
      const validAudio = sanitizeMediaUrl(ep.audioUrl, "audio");

      if (isPlaying) {
        isAudioActive = true;
        if (validAudio && realAudio) {
          stopAmbientSound();
          realAudio.currentTime = Math.min(currentSeconds, ep.durationSec || currentSeconds);
          realAudio.play().catch(() => {
            showToast("Haz clic de nuevo para permitir la reproducción de audio");
          });
        } else {
          startAmbientSound();
        }
        startProgressTicker();
        showToast(`Reproduciendo ${ep.number}`);
      } else {
        if (realAudio) realAudio.pause();
        stopAmbientSound();
        clearInterval(playbackTimer);
        showToast("Reproducción en pausa");
      }
      updatePlayerUI();
    }

    function playEpisodeById(episodeId, startSec = null, scrollToHero = false) {
      const idx = episodes.findIndex(e => e.id === episodeId);
      if (idx === -1) return;
      currentEpisodeIndex = idx;
      const ep = episodes[idx];
      currentSeconds = startSec !== null
        ? Math.max(0, Math.min(ep.durationSec || startSec, startSec))
        : 0;
      isPlaying = true;
      isAudioActive = true;

      syncEpisodeAudioSource(ep);
      if (sanitizeMediaUrl(ep.audioUrl, "audio") && realAudio) {
        stopAmbientSound();
        realAudio.currentTime = currentSeconds;
        realAudio.play().catch(() => {});
      } else {
        startAmbientSound();
      }
      startProgressTicker();
      updatePlayerUI();

      if (scrollToHero) {
        const hero = document.getElementById("hero-player");
        if (hero) hero.scrollIntoView({ behavior: "smooth" });
      }
      showToast(`${ep.number} · ${formatTime(currentSeconds)}`);
    }

    function seekToSeconds(sec) {
      const ep = episodes[currentEpisodeIndex];
      if (!ep) return;
      const total = Math.max(1, Number(ep.durationSec) || 1);
      currentSeconds = Math.max(0, Math.min(total, Math.floor(sec)));
      if (sanitizeMediaUrl(ep.audioUrl, "audio") && realAudio && isFinite(realAudio.duration)) {
        realAudio.currentTime = currentSeconds;
      }
      updatePlayerUI();
    }

    function prevEpisode() {
      if (!episodes.length) return;
      if (currentSeconds > APP_CONFIG.audio.prevRestartThresholdSec) {
        seekToSeconds(0);
        return;
      }
      if (isShuffle && episodes.length > 1) {
        let next = currentEpisodeIndex;
        while (next === currentEpisodeIndex) {
          next = Math.floor(Math.random() * episodes.length);
        }
        currentEpisodeIndex = next;
      } else {
        currentEpisodeIndex = (currentEpisodeIndex - 1 + episodes.length) % episodes.length;
      }
      const ep = episodes[currentEpisodeIndex];
      currentSeconds = 0;
      syncEpisodeAudioSource(ep);
      if (isPlaying && isAudioActive && sanitizeMediaUrl(ep.audioUrl, "audio") && realAudio) {
        realAudio.play().catch(() => {});
      }
      updatePlayerUI();
      showToast(`${ep.number} seleccionado`);
    }

    function nextEpisode() {
      if (!episodes.length) return;
      if (isShuffle && episodes.length > 1) {
        let next = currentEpisodeIndex;
        while (next === currentEpisodeIndex) {
          next = Math.floor(Math.random() * episodes.length);
        }
        currentEpisodeIndex = next;
      } else {
        currentEpisodeIndex = (currentEpisodeIndex + 1) % episodes.length;
      }
      const ep = episodes[currentEpisodeIndex];
      currentSeconds = 0;
      syncEpisodeAudioSource(ep);
      if (isPlaying && isAudioActive && sanitizeMediaUrl(ep.audioUrl, "audio") && realAudio) {
        realAudio.play().catch(() => {});
      }
      updatePlayerUI();
      showToast(`${ep.number} seleccionado`);
    }

    function initScrubberEvents() {
      const scrubber = document.getElementById("hero-scrubber");
      if (!scrubber) return;

      const calcSecondsFromClientX = (clientX) => {
        const ep = episodes[currentEpisodeIndex];
        if (!ep) return 0;
        const rect = scrubber.getBoundingClientRect();
        if (rect.width <= 0) return 0;
        const ratio = Math.max(0, Math.min(1, (clientX - rect.left) / rect.width));
        return ratio * (Number(ep.durationSec) || 1);
      };

      const startScrub = (clientX) => {
        isScrubbing = true;
        seekToSeconds(calcSecondsFromClientX(clientX));
      };

      const moveScrub = (clientX) => {
        if (!isScrubbing) return;
        seekToSeconds(calcSecondsFromClientX(clientX));
      };

      const endScrub = () => {
        isScrubbing = false;
      };

      scrubber.addEventListener("mousedown", (e) => {
        e.preventDefault();
        startScrub(e.clientX);
      });
      window.addEventListener("mousemove", (e) => moveScrub(e.clientX));
      window.addEventListener("mouseup", endScrub);

      scrubber.addEventListener("touchstart", (e) => {
        if (e.touches.length) startScrub(e.touches[0].clientX);
      }, { passive: true });
      window.addEventListener("touchmove", (e) => {
        if (isScrubbing && e.touches.length) moveScrub(e.touches[0].clientX);
      }, { passive: true });
      window.addEventListener("touchend", endScrub);

      scrubber.addEventListener("keydown", (e) => {
        if (e.key === "ArrowLeft") {
          e.preventDefault();
          seekToSeconds(currentSeconds - APP_CONFIG.audio.seekStepSeconds);
        } else if (e.key === "ArrowRight") {
          e.preventDefault();
          seekToSeconds(currentSeconds + APP_CONFIG.audio.seekStepSeconds);
        }
      });
    }
  </script>

  <!-- MODULE 5: js/render.js — Theme tokens, presets, blog, modals & drawer -->
  <script id="mod-render" data-export-path="js/render.js">
    // -----------------------------------------------------------------------
    // 5. DYNAMIC THEME, SITE CONFIG, BLOG, BOOKSHELF, READER MODAL & DRAWER
    // -----------------------------------------------------------------------
    function applyTheme() {
      const root = document.documentElement;
      const accent = normalizeHex(themeConfig.accentHex, defaultThemeConfig.accentHex);
      const bg = normalizeHex(themeConfig.bgHex, defaultThemeConfig.bgHex);
      const text = normalizeHex(themeConfig.textHex, defaultThemeConfig.textHex);

      root.style.setProperty("--bg-main", bg);
      root.style.setProperty("--c-espresso-950", hexToRgbTriplet(adjustHexColor(bg, -3)));
      root.style.setProperty("--c-espresso-900", hexToRgbTriplet(adjustHexColor(bg, 4)));
      root.style.setProperty("--c-espresso-850", hexToRgbTriplet(adjustHexColor(bg, 11)));
      root.style.setProperty("--c-espresso-800", hexToRgbTriplet(adjustHexColor(bg, 19)));
      root.style.setProperty("--c-espresso-700", hexToRgbTriplet(adjustHexColor(bg, 34)));

      root.style.setProperty("--c-copper-400", hexToRgbTriplet(adjustHexColor(accent, 18)));
      root.style.setProperty("--c-copper-500", hexToRgbTriplet(accent));
      root.style.setProperty("--c-copper-600", hexToRgbTriplet(adjustHexColor(accent, -24)));
      root.style.setProperty("--c-copper-700", hexToRgbTriplet(adjustHexColor(accent, -56)));

      root.style.setProperty("--c-cream-50", hexToRgbTriplet(adjustHexColor(text, 10)));
      root.style.setProperty("--c-cream-100", hexToRgbTriplet(text));
      root.style.setProperty("--c-cream-200", hexToRgbTriplet(adjustHexColor(text, -16)));
      root.style.setProperty("--c-cream-300", hexToRgbTriplet(adjustHexColor(text, -44)));
      root.style.setProperty("--c-cream-400", hexToRgbTriplet(adjustHexColor(text, -80)));

      root.style.setProperty("--scrubber-glow", `rgba(${hexToRgbTriplet(accent).replace(/ /g, ", ")}, 0.75)`);

      const themeMeta = document.querySelector('meta[name="theme-color"]');
      if (themeMeta) themeMeta.setAttribute("content", bg);

      const outerPath = document.getElementById("brand-logo-outer-path");
      const pageLeft = document.getElementById("brand-logo-page-left");
      const pageRight = document.getElementById("brand-logo-page-right");
      const leaves = document.getElementById("brand-logo-leaves");
      const outlineGroup = document.getElementById("svg-copper-outline-group");
      const fillGroup = document.getElementById("svg-solid-fill-group");
      const heartIcon = document.getElementById("hero-heart-icon");

      if (outerPath) outerPath.setAttribute("fill", accent);
      if (pageLeft) pageLeft.setAttribute("stroke", accent);
      if (pageRight) pageRight.setAttribute("stroke", accent);
      if (leaves) leaves.setAttribute("fill", accent);
      if (outlineGroup) outlineGroup.setAttribute("stroke", accent);
      if (fillGroup) fillGroup.setAttribute("fill", text);
      if (heartIcon && isLiked) {
        heartIcon.setAttribute("fill", accent);
        heartIcon.setAttribute("stroke", accent);
      }
      persistIfEnabled();
    }

    function renderThemePresets() {
      const container = document.getElementById("adm-theme-presets");
      if (!container) return;
      container.innerHTML = THEME_PRESETS.map(p => `
        <button
          type="button"
          class="preset-chip"
          style="background-color: ${escapeHtml(p.bg)}; color: ${escapeHtml(p.accent)};"
          onclick="applyThemePreset('${escapeHtml(p.accent)}', '${escapeHtml(p.bg)}', '${escapeHtml(p.text)}')"
        >${escapeHtml(p.label)}</button>
      `).join("");
    }

    function applySiteConfig() {
      const setTxt = (id, val) => {
        const el = document.getElementById(id);
        if (el) el.textContent = val ?? "";
      };

      document.title = `${siteConfig.brandName} — Podcast & Blog Literario`;

      setTxt("brand-logo-name", siteConfig.brandName);
      setTxt("drawer-brand-name", siteConfig.brandName);
      setTxt("footer-brand-name", siteConfig.brandName);

      const safeLogo = sanitizeMediaUrl(siteConfig.logoUrl, "image");
      const logoImg = document.getElementById("brand-logo-img");
      const logoSvg = document.getElementById("brand-logo-svg");
      if (logoImg && logoSvg) {
        if (safeLogo) {
          logoImg.src = safeLogo;
          logoImg.classList.remove("hidden");
          logoSvg.classList.add("hidden");
        } else {
          logoImg.removeAttribute("src");
          logoImg.classList.add("hidden");
          logoSvg.classList.remove("hidden");
        }
      }

      const safeBg = sanitizeMediaUrl(siteConfig.heroBgUrl, "image");
      document.documentElement.style.setProperty(
        "--hero-bg-image",
        safeBg ? `url("${safeBg.replace(/"/g, '\\"')}")` : "none"
      );

      setTxt("hero-eyebrow", siteConfig.heroEyebrow);
      setTxt("hero-description", siteConfig.heroDescription);
      setTxt("hero-scroll-label", siteConfig.heroScrollLabel);

      const w1 = String(siteConfig.heroWord1 || "POD").toUpperCase();
      const w2 = String(siteConfig.heroWord2 || "CAST").toUpperCase();
      setTxt("svg-outline-line1", w1);
      setTxt("svg-fill-line1", w1);
      setTxt("svg-outline-line2", w2);
      setTxt("svg-fill-line2", w2);

      const micGroup = document.getElementById("svg-mic-group");
      if (micGroup) micGroup.style.display = siteConfig.heroShowMic ? "" : "none";

      setTxt("drawer-quote", siteConfig.drawerQuote);
      setTxt("drawer-season", siteConfig.drawerSeason);

      setTxt("blog-eyebrow", siteConfig.blogEyebrow);
      setTxt("blog-title-prefix", siteConfig.blogTitlePrefix);
      setTxt("blog-title-accent", siteConfig.blogTitleAccent);
      setTxt("blog-description", siteConfig.blogDescription);

      setTxt("bookshelf-eyebrow", siteConfig.bookshelfEyebrow);
      setTxt("bookshelf-title", siteConfig.bookshelfTitle);
      setTxt("bookshelf-description", siteConfig.bookshelfDescription);

      setTxt("newsletter-eyebrow", siteConfig.newsletterEyebrow);
      setTxt("newsletter-title", siteConfig.newsletterTitle);
      setTxt("newsletter-description", siteConfig.newsletterDescription);
      setTxt("newsletter-submit-btn", siteConfig.newsletterBtnText);
      setTxt("footer-tagline", siteConfig.footerTagline);

      if (activeCategory !== "Todos" && !siteConfig.categories.includes(activeCategory)) {
        activeCategory = "Todos";
      }

      renderCategoryFilters();
      renderFeaturedArticle();
      renderBlogGrid();
      renderBookshelf();
      persistIfEnabled();
    }

    function setCategoryFilter(category) {
      activeCategory = category;
      renderCategoryFilters();
      renderBlogGrid();
    }

    function renderCategoryFilters() {
      const container = document.getElementById("category-filters");
      if (!container) return;
      const cats = ["Todos", ...(siteConfig.categories || [])];
      container.innerHTML = "";
      cats.forEach(cat => {
        const btn = document.createElement("button");
        btn.type = "button";
        const active = cat === activeCategory;
        btn.className = active
          ? "px-3.5 py-1.5 rounded-full text-xs font-medium bg-copper-500 text-espresso-950 transition-colors"
          : "px-3.5 py-1.5 rounded-full text-xs font-medium bg-espresso-900 border border-white/10 text-cream-300 hover:border-copper-500/50 hover:text-cream-100 transition-colors";
        btn.textContent = cat;
        btn.addEventListener("click", () => setCategoryFilter(cat));
        container.appendChild(btn);
      });
    }

    function renderFeaturedArticle() {
      const container = document.getElementById("featured-article-container");
      if (!container) return;
      const ep = episodes.find(e => e.id === siteConfig.featuredEpisodeId) || episodes[0];
      if (!ep) {
        container.innerHTML = "";
        return;
      }
      const cover = sanitizeMediaUrl(ep.coverUrl, "image");
      container.innerHTML = `
        <div class="relative z-10 grid grid-cols-1 ${cover ? "lg:grid-cols-12" : "lg:grid-cols-1"} gap-8 items-center">
          <div class="${cover ? "lg:col-span-7" : ""} space-y-4">
            <div class="flex flex-wrap items-center gap-2.5 text-xs">
              <span class="px-2.5 py-1 rounded-full bg-copper-500/20 border border-copper-500/35 text-copper-400 font-medium">${escapeHtml(ep.number)} · Destacado</span>
              <span class="text-cream-400">${escapeHtml(ep.category)}</span>
              <span class="text-cream-400">•</span>
              <span class="text-cream-400">${escapeHtml(ep.date)}</span>
              <span class="text-cream-400">•</span>
              <span class="text-cream-400">${escapeHtml(ep.readTime)}</span>
            </div>

            <h3 class="font-serif text-2xl sm:text-4xl text-cream-50 leading-tight">${escapeHtml(ep.title)}</h3>
            <p class="text-sm sm:text-base text-cream-300 leading-relaxed max-w-2xl">${escapeHtml(ep.excerpt)}</p>

            ${ep.quote ? `<blockquote class="border-l-2 border-copper-500 pl-4 font-serif italic text-cream-100/90 text-sm sm:text-base">“${escapeHtml(ep.quote)}”</blockquote>` : ""}

            ${ep.book ? `<p class="text-xs text-cream-400"><span class="text-copper-400 font-medium">Lectura base:</span> ${escapeHtml(ep.book)}</p>` : ""}

            <div class="flex flex-wrap items-center gap-3 pt-2">
              <button type="button" onclick="openArticleModal(${ep.id})" class="px-5 py-2.5 rounded-full bg-copper-500 hover:bg-copper-400 text-espresso-950 font-semibold text-xs sm:text-sm transition-colors">
                Leer ensayo completo
              </button>
              <button type="button" onclick="playEpisodeById(${ep.id}, 0, true)" class="inline-flex items-center gap-2 px-5 py-2.5 rounded-full border border-copper-500/40 bg-espresso-950/60 hover:bg-copper-500/15 text-copper-400 text-xs sm:text-sm font-medium transition-colors">
                <svg class="w-3.5 h-3.5" viewBox="0 0 24 24" fill="currentColor"><polygon points="6,4 20,12 6,20" /></svg>
                <span>Escuchar (${formatTime(ep.durationSec)})</span>
              </button>
            </div>
          </div>

          ${cover ? `
          <div class="lg:col-span-5">
            <img src="${escapeHtml(cover)}" alt="${escapeHtml(ep.title)}" onerror="this.style.display='none'" class="w-full h-56 sm:h-72 object-cover rounded-xl border border-white/10 shadow-xl" />
          </div>` : ""}
        </div>
      `;
    }

    function renderBlogGrid() {
      const grid = document.getElementById("blog-grid");
      if (!grid) return;
      const featured = episodes.find(e => e.id === siteConfig.featuredEpisodeId) || episodes[0];
      const filtered = episodes.filter(ep => {
        if (activeCategory === "Todos") {
          return episodes.length <= 1 ? true : ep.id !== (featured ? featured.id : -1);
        }
        return ep.category === activeCategory;
      });

      if (!filtered.length) {
        grid.innerHTML = `
          <div class="md:col-span-2 p-8 rounded-2xl border border-white/10 bg-espresso-900/50 text-center text-sm text-cream-400">
            No hay artículos publicados en la categoría “${escapeHtml(activeCategory)}”.
          </div>
        `;
        return;
      }

      grid.innerHTML = filtered.map(ep => {
        const cover = sanitizeMediaUrl(ep.coverUrl, "image");
        return `
          <article class="group rounded-2xl bg-espresso-900 border border-white/[0.08] hover:border-copper-500/40 p-6 flex flex-col justify-between transition-all duration-300 shadow-lg">
            <div>
              ${cover ? `<img src="${escapeHtml(cover)}" alt="${escapeHtml(ep.title)}" onerror="this.style.display='none'" class="w-full h-44 object-cover rounded-xl mb-4 border border-white/10" />` : ""}
              <div class="flex flex-wrap items-center gap-2 text-[11px] mb-3">
                <span class="text-copper-400 font-semibold">${escapeHtml(ep.number)}</span>
                <span class="text-cream-400">•</span>
                <span class="text-cream-300">${escapeHtml(ep.category)}</span>
                <span class="text-cream-400">•</span>
                <span class="text-cream-400">${escapeHtml(ep.readTime)}</span>
              </div>

              <h3 class="font-serif text-xl sm:text-2xl text-cream-50 group-hover:text-copper-400 transition-colors leading-snug">
                ${escapeHtml(ep.title)}
              </h3>
              <p class="text-xs sm:text-sm text-cream-300 mt-3 leading-relaxed">${escapeHtml(ep.excerpt)}</p>
              ${ep.book ? `<p class="text-[11px] text-cream-400 mt-3"><span class="text-copper-400/90">Libro:</span> ${escapeHtml(ep.book)}</p>` : ""}
            </div>

            <div class="mt-6 pt-4 border-t border-white/[0.07] flex items-center justify-between gap-3">
              <button type="button" onclick="openArticleModal(${ep.id})" class="text-xs font-medium text-cream-100 hover:text-copper-400 transition-colors">
                Leer artículo →
              </button>
              <button type="button" onclick="playEpisodeById(${ep.id}, 0, true)" class="inline-flex items-center gap-1.5 px-3 py-1.5 rounded-full bg-white/5 hover:bg-copper-500/20 text-[11px] text-copper-400 transition-colors">
                <svg class="w-3 h-3" viewBox="0 0 24 24" fill="currentColor"><polygon points="6,4 20,12 6,20" /></svg>
                <span>${formatTime(ep.durationSec)}</span>
              </button>
            </div>
          </article>
        `;
      }).join("");
    }

    function renderBookshelf() {
      const grid = document.getElementById("bookshelf-grid");
      if (!grid) return;
      grid.innerHTML = bookshelf.map(book => {
        const cover = sanitizeMediaUrl(book.coverUrl, "image");
        return `
          <button
            type="button"
            onclick="openArticleModal(${Number(book.linkedEpisodeId) || 0})"
            class="group text-left rounded-2xl bg-espresso-900 border border-white/[0.08] hover:border-copper-500/45 p-5 transition-all duration-300 flex flex-col justify-between gap-4"
          >
            <div>
              ${cover ? `<img src="${escapeHtml(cover)}" alt="${escapeHtml(book.title)}" onerror="this.style.display='none'" class="w-full h-36 object-cover rounded-xl mb-3.5 border border-white/10" />` : ""}
              <div class="flex items-center justify-between text-[11px] text-copper-400 mb-2">
                <span>${escapeHtml(book.tag)}</span>
                <span class="text-cream-400">${escapeHtml(book.year)}</span>
              </div>
              <h4 class="font-serif text-lg text-cream-50 group-hover:text-copper-400 transition-colors leading-snug">${escapeHtml(book.title)}</h4>
              <p class="text-xs text-cream-400 mt-1">${escapeHtml(book.author)}</p>
              <p class="text-xs text-cream-300 mt-3 leading-relaxed">${escapeHtml(book.description)}</p>
            </div>
            <span class="text-[11px] text-copper-400/90 font-medium">Ir al capítulo →</span>
          </button>
        `;
      }).join("");
    }

    function renderModalComments(ep) {
      const list = document.getElementById("modal-comments-list");
      if (!list) return;
      if (!ep.comments || !ep.comments.length) {
        list.innerHTML = `<p class="text-xs text-cream-400 italic">Aún no hay notas en este capítulo. Sé el primero en compartir una reflexión.</p>`;
        return;
      }
      list.innerHTML = ep.comments.map(c => `
        <div class="p-3.5 rounded-xl bg-espresso-950 border border-white/[0.07]">
          <p class="text-xs font-medium text-copper-400 mb-1">${escapeHtml(c.author)}</p>
          <p class="text-xs sm:text-sm text-cream-200 leading-relaxed">${escapeHtml(c.text)}</p>
        </div>
      `).join("");
    }

    function openArticleModal(episodeId) {
      const ep = episodes.find(e => e.id === episodeId) || episodes[0];
      if (!ep) return;
      currentModalEpisodeId = ep.id;

      document.getElementById("modal-ep-badge").textContent = ep.number;
      document.getElementById("modal-category").textContent = ep.category;
      document.getElementById("modal-meta").textContent = `${ep.date} · ${ep.readTime} · ${formatTime(ep.durationSec)}`;
      document.getElementById("modal-title").textContent = ep.title;

      const listenBtn = document.getElementById("modal-listen-btn");
      listenBtn.onclick = () => {
        closeArticleModal();
        playEpisodeById(ep.id, 0, true);
      };

      const tsContainer = document.getElementById("modal-timestamps");
      if (ep.timestamps && ep.timestamps.length) {
        tsContainer.innerHTML = ep.timestamps.map(t => `
          <button
            type="button"
            onclick="closeArticleModal(); playEpisodeById(${ep.id}, ${Number(t.timeSec) || 0}, true);"
            class="px-3 py-1.5 rounded-full bg-espresso-900 hover:bg-copper-500/20 border border-white/10 hover:border-copper-500/45 text-[11px] text-cream-200 hover:text-copper-400 transition-colors"
          >
            ${escapeHtml(t.label)}
          </button>
        `).join("");
      } else {
        tsContainer.innerHTML = `<span class="text-xs text-cream-400">Sin marcadores aún.</span>`;
      }

      const cover = sanitizeMediaUrl(ep.coverUrl, "image");
      const bodyParts = [];
      if (cover) {
        bodyParts.push(`<img src="${escapeHtml(cover)}" alt="${escapeHtml(ep.title)}" onerror="this.style.display='none'" class="w-full max-h-80 object-cover rounded-xl border border-white/10" />`);
      }
      if (ep.quote) {
        bodyParts.push(`<blockquote class="border-l-2 border-copper-500 pl-4 py-1 font-serif italic text-cream-100 text-lg">“${escapeHtml(ep.quote)}”</blockquote>`);
      }
      (ep.paragraphs || []).forEach(p => {
        bodyParts.push(`<p>${escapeHtml(p)}</p>`);
      });
      if (ep.book) {
        bodyParts.push(`<div class="p-4 rounded-xl bg-espresso-950/90 border border-copper-500/25 text-xs text-cream-300"><strong class="text-copper-400">Lectura recomendada en este episodio:</strong> ${escapeHtml(ep.book)}</div>`);
      }
      document.getElementById("modal-body").innerHTML = bodyParts.join("");

      renderModalComments(ep);

      const modal = document.getElementById("article-modal");
      modal.classList.remove("hidden");
      modal.classList.add("flex");
      document.body.style.overflow = "hidden";
    }

    function closeArticleModal() {
      const modal = document.getElementById("article-modal");
      if (!modal) return;
      modal.classList.add("hidden");
      modal.classList.remove("flex");
      document.body.style.overflow = "";
    }

    function openDrawer() {
      clearTimeout(drawerCloseTimer);
      const backdrop = document.getElementById("nav-drawer-backdrop");
      const drawer = document.getElementById("nav-drawer");
      if (!backdrop || !drawer) return;
      backdrop.classList.remove("hidden");
      requestAnimationFrame(() => {
        backdrop.classList.remove("opacity-0");
        drawer.classList.remove("translate-x-full");
      });
    }

    function closeDrawer() {
      clearTimeout(drawerCloseTimer);
      const backdrop = document.getElementById("nav-drawer-backdrop");
      const drawer = document.getElementById("nav-drawer");
      if (!backdrop || !drawer) return;
      backdrop.classList.add("opacity-0");
      drawer.classList.add("translate-x-full");
      drawerCloseTimer = setTimeout(() => {
        backdrop.classList.add("hidden");
      }, APP_CONFIG.ui.drawerTransitionMs);
    }

    function handleScrollMiniPlayer() {
      const hero = document.getElementById("hero-player");
      const mini = document.getElementById("mini-player");
      if (!hero || !mini) return;
      const threshold = Math.max(APP_CONFIG.ui.miniPlayerMinScrollPx, hero.offsetHeight * APP_CONFIG.ui.miniPlayerHeroRatio);
      const shouldShow = window.scrollY > threshold;
      mini.classList.toggle("translate-y-24", !shouldShow);
      mini.classList.toggle("opacity-0", !shouldShow);
      mini.classList.toggle("pointer-events-none", !shouldShow);
    }
  </script>

  <!-- MODULE 6: js/admin.js — Visual admin studio, private access & CRUD -->
  <script id="mod-admin" data-export-path="js/admin.js">
    // -----------------------------------------------------------------------
    // 6. ADMIN PANEL STUDIO: PRIVATE ACCESS, TABS, LIVE EDITING & CRUD
    // -----------------------------------------------------------------------
    function openAdminAuthModal(afterUnlock = null) {
      if (isAdminUnlocked) {
        if (typeof afterUnlock === "function") afterUnlock();
        return;
      }
      pendingAdminAction = afterUnlock;
      const modal = document.getElementById("admin-auth-modal");
      const input = document.getElementById("admin-auth-input");
      const err = document.getElementById("admin-auth-error");
      if (!modal || !input || !err) return;
      input.value = "";
      err.classList.add("hidden");
      modal.classList.remove("hidden");
      modal.classList.add("flex");
      setTimeout(() => input.focus(), 80);
    }

    function closeAdminAuthModal() {
      const modal = document.getElementById("admin-auth-modal");
      const input = document.getElementById("admin-auth-input");
      const err = document.getElementById("admin-auth-error");
      pendingAdminAction = null;
      if (input) input.value = "";
      if (err) err.classList.add("hidden");
      if (modal) {
        modal.classList.add("hidden");
        modal.classList.remove("flex");
      }
    }

    function attemptAdminUnlock(rawKey) {
      const expected = siteConfig.adminKeyEncoded || APP_CONFIG.admin.defaultKeyEncoded;
      const err = document.getElementById("admin-auth-error");
      if (encodeAccessKey(rawKey.trim()) !== expected) {
        if (err) err.classList.remove("hidden");
        const input = document.getElementById("admin-auth-input");
        if (input) {
          input.select();
          input.classList.remove("admin-field-focus");
          void input.offsetWidth;
          input.classList.add("admin-field-focus");
        }
        return false;
      }

      clearTimeout(adminLockTimer);
      isAdminUnlocked = true;
      document.body.classList.add("admin-unlocked");
      try { sessionStorage.setItem(APP_CONFIG.storageKeys.adminUnlocked, "1"); } catch (e) {}

      const nextAction = pendingAdminAction;
      closeAdminAuthModal();
      showToast("Modo editor desbloqueado");
      if (typeof nextAction === "function") {
        nextAction();
      }
      return true;
    }

    function lockAdminSession() {
      closeAdminPanel();
      closeCodeExplorer();
      toggleDirectEditMode(false);
      isAdminUnlocked = false;
      try { sessionStorage.removeItem(APP_CONFIG.storageKeys.adminUnlocked); } catch (e) {}
      clearTimeout(adminLockTimer);
      adminLockTimer = setTimeout(() => {
        if (!isAdminUnlocked) {
          document.body.classList.remove("admin-unlocked");
        }
      }, APP_CONFIG.ui.drawerTransitionMs + 20);
      showToast("Editor oculto: ahora ves el sitio como el público");
    }

    function handleSecretUnlockTap() {
      if (isDirectEditMode) return;
      secretTapCount += 1;
      clearTimeout(secretTapTimer);
      secretTapTimer = setTimeout(() => {
        secretTapCount = 0;
      }, APP_CONFIG.admin.tapWindowMs);
      if (secretTapCount >= APP_CONFIG.admin.unlockTaps) {
        secretTapCount = 0;
        clearTimeout(secretTapTimer);
        openAdminPanel("hero");
      }
    }

    function updateAdminAccessKey(newRawKey) {
      const cleaned = String(newRawKey ?? "").trim();
      if (cleaned.length < APP_CONFIG.admin.minKeyLength) {
        showToast(`La clave debe tener al menos ${APP_CONFIG.admin.minKeyLength} caracteres`);
        return false;
      }
      siteConfig.adminKeyEncoded = encodeAccessKey(cleaned);
      const input = document.getElementById("adm-new-pin");
      if (input) input.value = "";
      persistIfEnabled();
      showToast("Clave de acceso actualizada (descarga el respaldo para conservarla)");
      return true;
    }

    function openAdminPanel(tab = "hero", focusInputId = null) {
      if (!isAdminUnlocked) {
        openAdminAuthModal(() => openAdminPanel(tab, focusInputId));
        return;
      }
      populateAdminFields();
      switchAdminTab(tab);
      const panel = document.getElementById("admin-panel");
      const backdrop = document.getElementById("admin-panel-backdrop");

      backdrop.classList.remove("hidden");
      requestAnimationFrame(() => {
        backdrop.classList.toggle("opacity-0", isPeekingLive);
        panel.classList.remove("translate-x-full");
      });

      if (focusInputId) {
        setTimeout(() => {
          const el = document.getElementById(focusInputId);
          if (el) {
            el.scrollIntoView({ behavior: "smooth", block: "center" });
            el.focus();
            el.classList.remove("admin-field-focus");
            void el.offsetWidth;
            el.classList.add("admin-field-focus");
          }
        }, 320);
      }
    }

    function closeAdminPanel() {
      const panel = document.getElementById("admin-panel");
      const backdrop = document.getElementById("admin-panel-backdrop");
      backdrop.classList.add("opacity-0");
      panel.classList.add("translate-x-full");
      setTimeout(() => {
        backdrop.classList.add("hidden");
      }, APP_CONFIG.ui.drawerTransitionMs);
    }

    function toggleBackdropPeek() {
      isPeekingLive = !isPeekingLive;
      const backdrop = document.getElementById("admin-panel-backdrop");
      const btn = document.getElementById("admin-split-toggle-btn");
      backdrop.classList.toggle("opacity-0", isPeekingLive);
      backdrop.style.pointerEvents = isPeekingLive ? "none" : "auto";
      btn.textContent = isPeekingLive ? "Fondo normal" : "Ver vivo";
    }

    function toggleDirectEditMode(forceState = null) {
      if (forceState === false) {
        isDirectEditMode = false;
      } else if (!isAdminUnlocked) {
        return;
      } else {
        isDirectEditMode = forceState !== null ? forceState : !isDirectEditMode;
      }
      document.body.classList.toggle("edit-mode-active", isDirectEditMode);
      const banner = document.getElementById("direct-edit-banner");
      const btn = document.getElementById("admin-direct-edit-btn");
      banner.classList.toggle("hidden", !isDirectEditMode);
      banner.classList.toggle("flex", isDirectEditMode);
      btn.classList.toggle("bg-copper-500", isDirectEditMode);
      btn.classList.toggle("text-espresso-950", isDirectEditMode);
      if (isDirectEditMode) {
        closeAdminPanel();
        showToast("Haz clic en cualquier título, texto o sección para editarlo");
      }
    }

    function switchAdminTab(tabName) {
      document.querySelectorAll(".admin-pane").forEach(p => p.classList.add("hidden"));
      const targetPane = document.getElementById(`admin-pane-${tabName}`);
      if (targetPane) targetPane.classList.remove("hidden");

      document.querySelectorAll(".admin-tab-btn").forEach(b => {
        const active = b.getAttribute("data-admin-tab") === tabName;
        b.classList.toggle("bg-copper-500", active);
        b.classList.toggle("text-espresso-950", active);
        b.classList.toggle("text-cream-300", !active);
      });

      if (tabName === "episodes") renderAdminEpisodesList();
      if (tabName === "bookshelf") renderAdminBooksList();
      if (tabName === "theme") renderThemePresets();
    }

    function populateAdminFields() {
      const set = (id, val) => {
        const el = document.getElementById(id);
        if (el) el.value = val ?? "";
      };

      set("adm-brand-name", siteConfig.brandName);
      set("adm-hero-scroll", siteConfig.heroScrollLabel);
      set("adm-hero-eyebrow", siteConfig.heroEyebrow);
      set("adm-hero-word1", siteConfig.heroWord1);
      set("adm-hero-word2", siteConfig.heroWord2);
      set("adm-hero-desc", siteConfig.heroDescription);
      document.getElementById("adm-hero-show-mic").checked = !!siteConfig.heroShowMic;
      set("adm-logo-url", siteConfig.logoUrl.startsWith("blob:") ? "" : siteConfig.logoUrl);
      set("adm-bg-url", siteConfig.heroBgUrl.startsWith("blob:") ? "" : siteConfig.heroBgUrl);
      set("adm-drawer-quote", siteConfig.drawerQuote);
      set("adm-drawer-season", siteConfig.drawerSeason);

      set("adm-blog-eyebrow", siteConfig.blogEyebrow);
      set("adm-blog-title", siteConfig.blogTitlePrefix);
      set("adm-blog-accent", siteConfig.blogTitleAccent);
      set("adm-blog-desc", siteConfig.blogDescription);
      set("adm-blog-categories", siteConfig.categories.join(", "));
      set("adm-shelf-eyebrow", siteConfig.bookshelfEyebrow);
      set("adm-shelf-title", siteConfig.bookshelfTitle);
      set("adm-shelf-desc", siteConfig.bookshelfDescription);
      set("adm-news-eyebrow", siteConfig.newsletterEyebrow);
      set("adm-news-title", siteConfig.newsletterTitle);
      set("adm-news-desc", siteConfig.newsletterDescription);
      set("adm-news-btn", siteConfig.newsletterBtnText);
      set("adm-footer-tagline", siteConfig.footerTagline);

      set("adm-theme-accent", themeConfig.accentHex);
      set("adm-theme-bg", themeConfig.bgHex);
      set("adm-theme-text", themeConfig.textHex);
      renderThemePresets();
    }

    function clearCustomLogo() {
      siteConfig.logoUrl = "";
      document.getElementById("adm-logo-url").value = "";
      document.getElementById("adm-logo-upload").value = "";
      applySiteConfig();
      showToast("Logotipo original restaurado");
    }

    function clearHeroBg() {
      siteConfig.heroBgUrl = "";
      document.getElementById("adm-bg-url").value = "";
      document.getElementById("adm-bg-upload").value = "";
      applySiteConfig();
      showToast("Fondo de estudio restaurado");
    }

    function renderAdminEpisodesList() {
      const list = document.getElementById("adm-episodes-list");
      list.innerHTML = episodes.map(ep => {
        const isFeatured = ep.id === siteConfig.featuredEpisodeId;
        const confirmDel = pendingDeleteEpisodeId === ep.id;
        return `
          <div class="p-3.5 rounded-xl bg-espresso-950 border ${isFeatured ? "border-copper-500/50" : "border-white/10"} flex items-start justify-between gap-3">
            <div class="min-w-0">
              <div class="flex items-center gap-2 flex-wrap">
                <span class="text-[11px] font-semibold text-copper-400">${escapeHtml(ep.number)}</span>
                <span class="text-[11px] text-cream-400">${escapeHtml(ep.category)}</span>
                ${isFeatured ? '<span class="px-2 py-0.5 rounded-full bg-copper-500/20 text-copper-400 text-[10px]">Destacado</span>' : ""}
                ${ep.audioUrl ? '<span class="px-2 py-0.5 rounded-full bg-emerald-500/20 text-emerald-300 text-[10px]">Audio listo</span>' : ""}
              </div>
              <p class="text-xs font-medium text-cream-50 truncate mt-1">${escapeHtml(ep.title)}</p>
              <p class="text-[11px] text-cream-400 mt-0.5">${formatTime(ep.durationSec)} · ${ep.comments.length} notas</p>
            </div>
            <div class="flex flex-col sm:flex-row items-end sm:items-center gap-1.5 flex-shrink-0">
              ${!isFeatured ? `<button type="button" onclick="setFeaturedEpisode(${ep.id})" class="px-2.5 py-1 rounded-lg bg-white/5 hover:bg-copper-500/20 text-[11px] text-cream-200 hover:text-copper-400">Destacar</button>` : ""}
              <button type="button" onclick="openEpisodeForm(${ep.id})" class="px-2.5 py-1 rounded-lg bg-copper-500/15 hover:bg-copper-500/30 text-[11px] text-copper-400 font-medium">Editar</button>
              <button type="button" onclick="requestDeleteEpisode(${ep.id})" class="px-2.5 py-1 rounded-lg ${confirmDel ? "bg-red-500 text-white" : "bg-white/5 text-red-300 hover:bg-red-500/20"} text-[11px]">
                ${confirmDel ? "¿Confirmar?" : "Borrar"}
              </button>
            </div>
          </div>
        `;
      }).join("");
    }

    function setFeaturedEpisode(id) {
      siteConfig.featuredEpisodeId = id;
      renderFeaturedArticle();
      renderAdminEpisodesList();
      persistIfEnabled();
      showToast("Episodio destacado actualizado");
    }

    function requestDeleteEpisode(id) {
      if (episodes.length <= 1) {
        showToast("Debe existir al menos un episodio en el blog");
        return;
      }
      if (pendingDeleteEpisodeId !== id) {
        pendingDeleteEpisodeId = id;
        renderAdminEpisodesList();
        return;
      }
      episodes = episodes.filter(e => e.id !== id);
      pendingDeleteEpisodeId = null;
      if (siteConfig.featuredEpisodeId === id) {
        siteConfig.featuredEpisodeId = episodes[0].id;
      }
      if (currentEpisodeIndex >= episodes.length) currentEpisodeIndex = 0;
      renderFeaturedArticle();
      renderBlogGrid();
      updatePlayerUI();
      renderAdminEpisodesList();
      persistIfEnabled();
      showToast("Episodio eliminado");
    }

    function openEpisodeForm(episodeId) {
      document.getElementById("adm-episodes-list").classList.add("hidden");
      const form = document.getElementById("adm-episode-form");
      form.classList.remove("hidden");

      const catSelect = document.getElementById("adm-ep-category");
      catSelect.innerHTML = siteConfig.categories.map(c => `<option value="${escapeHtml(c)}">${escapeHtml(c)}</option>`).join("");

      tempEpisodeAudioUrl = "";
      tempEpisodeAudioName = "";
      tempEpisodeCoverUrl = "";
      document.getElementById("adm-ep-audio-upload").value = "";
      document.getElementById("adm-ep-cover-upload").value = "";

      const coverPrev = document.getElementById("adm-ep-cover-preview");
      const commentsBox = document.getElementById("adm-ep-comments-box");

      if (episodeId === null) {
        document.getElementById("adm-ep-form-heading").textContent = "Nuevo episodio / entrada";
        document.getElementById("adm-ep-id").value = "";
        document.getElementById("adm-ep-number").value = `Ep. ${String(episodes.length + 1).padStart(2, "0")}`;
        document.getElementById("adm-ep-date").value = new Date().toLocaleDateString("es-MX", { day: "2-digit", month: "short", year: "numeric" });
        document.getElementById("adm-ep-title").value = "";
        document.getElementById("adm-ep-short").value = "";
        document.getElementById("adm-ep-duration").value = "15:00";
        document.getElementById("adm-ep-readtime").value = "5 min de lectura";
        document.getElementById("adm-ep-audio-url").value = "";
        document.getElementById("adm-ep-audio-status").textContent = "Sin audio (usa ambiente)";
        document.getElementById("adm-ep-cover-url").value = "";
        coverPrev.classList.add("hidden");
        document.getElementById("adm-ep-book").value = "";
        document.getElementById("adm-ep-excerpt").value = "";
        document.getElementById("adm-ep-quote").value = "";
        document.getElementById("adm-ep-body").value = "";
        document.getElementById("adm-ep-timestamps").value = "00:30 | Inicio de la conversación";
        commentsBox.classList.add("hidden");
      } else {
        const ep = episodes.find(e => e.id === episodeId);
        if (!ep) return;
        document.getElementById("adm-ep-form-heading").textContent = `Editando ${ep.number}`;
        document.getElementById("adm-ep-id").value = ep.id;
        document.getElementById("adm-ep-number").value = ep.number;
        catSelect.value = ep.category;
        document.getElementById("adm-ep-date").value = ep.date;
        document.getElementById("adm-ep-title").value = ep.title;
        document.getElementById("adm-ep-short").value = ep.shortLabel;
        document.getElementById("adm-ep-duration").value = formatTime(ep.durationSec);
        document.getElementById("adm-ep-readtime").value = ep.readTime;
        tempEpisodeAudioUrl = ep.audioUrl || "";
        tempEpisodeAudioName = ep.audioName || "";
        document.getElementById("adm-ep-audio-url").value = tempEpisodeAudioUrl.startsWith("blob:") ? "" : tempEpisodeAudioUrl;
        document.getElementById("adm-ep-audio-status").textContent = tempEpisodeAudioUrl
          ? (tempEpisodeAudioName || "Audio enlazado listo")
          : "Sin audio (usa ambiente)";
        tempEpisodeCoverUrl = ep.coverUrl || "";
        document.getElementById("adm-ep-cover-url").value = tempEpisodeCoverUrl.startsWith("blob:") ? "" : tempEpisodeCoverUrl;
        if (tempEpisodeCoverUrl) {
          coverPrev.src = tempEpisodeCoverUrl;
          coverPrev.classList.remove("hidden");
        } else {
          coverPrev.classList.add("hidden");
        }
        document.getElementById("adm-ep-book").value = ep.book || "";
        document.getElementById("adm-ep-excerpt").value = ep.excerpt || "";
        document.getElementById("adm-ep-quote").value = ep.quote || "";
        document.getElementById("adm-ep-body").value = (ep.paragraphs || []).join("\n\n");
        document.getElementById("adm-ep-timestamps").value = (ep.timestamps || [])
          .map(t => `${formatTime(t.timeSec)} | ${t.label.replace(/^\d{2}:\d{2}\s*·\s*/, "")}`)
          .join("\n");

        renderAdminCommentsModeration(ep);
      }
    }

    function renderAdminCommentsModeration(ep) {
      const box = document.getElementById("adm-ep-comments-box");
      const list = document.getElementById("adm-ep-comments-list");
      if (!ep.comments.length) {
        box.classList.add("hidden");
        return;
      }
      box.classList.remove("hidden");
      list.innerHTML = ep.comments.map((c, idx) => `
        <div class="flex items-start justify-between gap-2 p-2 rounded-lg bg-espresso-950 text-[11px]">
          <p class="text-cream-200"><strong class="text-copper-400">${escapeHtml(c.author)}:</strong> ${escapeHtml(c.text)}</p>
          <button type="button" onclick="deleteComment(${ep.id}, ${idx})" class="text-red-300 hover:text-red-200 flex-shrink-0">Quitar</button>
        </div>
      `).join("");
    }

    function deleteComment(epId, commentIndex) {
      const ep = episodes.find(e => e.id === epId);
      if (!ep) return;
      ep.comments.splice(commentIndex, 1);
      renderAdminCommentsModeration(ep);
      if (currentModalEpisodeId === epId) renderModalComments(ep);
      persistIfEnabled();
      showToast("Comentario eliminado");
    }

    function cancelEpisodeForm() {
      document.getElementById("adm-episode-form").classList.add("hidden");
      document.getElementById("adm-episodes-list").classList.remove("hidden");
      renderAdminEpisodesList();
    }

    function clearEpisodeAudioField() {
      tempEpisodeAudioUrl = "";
      tempEpisodeAudioName = "";
      document.getElementById("adm-ep-audio-url").value = "";
      document.getElementById("adm-ep-audio-upload").value = "";
      document.getElementById("adm-ep-audio-status").textContent = "Sin audio (usa ambiente)";
    }

    function clearEpisodeCoverField() {
      tempEpisodeCoverUrl = "";
      document.getElementById("adm-ep-cover-url").value = "";
      document.getElementById("adm-ep-cover-upload").value = "";
      document.getElementById("adm-ep-cover-preview").classList.add("hidden");
    }

    function renderAdminBooksList() {
      const list = document.getElementById("adm-books-list");
      list.innerHTML = bookshelf.map(book => {
        const confirmDel = pendingDeleteBookId === book.id;
        return `
          <div class="p-3.5 rounded-xl bg-espresso-950 border border-white/10 flex items-center justify-between gap-3">
            <div class="min-w-0">
              <p class="text-[11px] text-copper-400">${escapeHtml(book.tag)} · ${escapeHtml(book.year)}</p>
              <p class="text-xs font-medium text-cream-50 truncate">${escapeHtml(book.title)}</p>
              <p class="text-[11px] text-cream-400 truncate">${escapeHtml(book.author)}</p>
            </div>
            <div class="flex items-center gap-1.5 flex-shrink-0">
              <button type="button" onclick="openBookForm(${book.id})" class="px-2.5 py-1 rounded-lg bg-copper-500/15 hover:bg-copper-500/30 text-[11px] text-copper-400 font-medium">Editar</button>
              <button type="button" onclick="requestDeleteBook(${book.id})" class="px-2.5 py-1 rounded-lg ${confirmDel ? "bg-red-500 text-white" : "bg-white/5 text-red-300 hover:bg-red-500/20"} text-[11px]">
                ${confirmDel ? "¿Confirmar?" : "Borrar"}
              </button>
            </div>
          </div>
        `;
      }).join("");
    }

    function openBookForm(bookId) {
      document.getElementById("adm-books-list").classList.add("hidden");
      const form = document.getElementById("adm-book-form");
      form.classList.remove("hidden");

      const epSelect = document.getElementById("adm-book-episode");
      epSelect.innerHTML = episodes.map(e => `<option value="${e.id}">${escapeHtml(e.shortLabel)}</option>`).join("");

      tempBookCoverUrl = "";
      document.getElementById("adm-book-cover-upload").value = "";

      if (bookId === null) {
        document.getElementById("adm-book-form-heading").textContent = "Nuevo libro";
        document.getElementById("adm-book-id").value = "";
        document.getElementById("adm-book-tag").value = `Episodio ${String(bookshelf.length + 1).padStart(2, "0")}`;
        document.getElementById("adm-book-year").value = "2026";
        document.getElementById("adm-book-title").value = "";
        document.getElementById("adm-book-author").value = "";
        document.getElementById("adm-book-desc").value = "";
        document.getElementById("adm-book-cover-url").value = "";
      } else {
        const b = bookshelf.find(item => item.id === bookId);
        if (!b) return;
        document.getElementById("adm-book-form-heading").textContent = "Editar libro";
        document.getElementById("adm-book-id").value = b.id;
        document.getElementById("adm-book-tag").value = b.tag;
        document.getElementById("adm-book-year").value = b.year;
        document.getElementById("adm-book-title").value = b.title;
        document.getElementById("adm-book-author").value = b.author;
        document.getElementById("adm-book-desc").value = b.description;
        epSelect.value = b.linkedEpisodeId;
        tempBookCoverUrl = b.coverUrl || "";
        document.getElementById("adm-book-cover-url").value = tempBookCoverUrl.startsWith("blob:") ? "" : tempBookCoverUrl;
      }
    }

    function cancelBookForm() {
      document.getElementById("adm-book-form").classList.add("hidden");
      document.getElementById("adm-books-list").classList.remove("hidden");
      renderAdminBooksList();
    }

    function clearBookCoverField() {
      tempBookCoverUrl = "";
      document.getElementById("adm-book-cover-url").value = "";
      document.getElementById("adm-book-cover-upload").value = "";
    }

    function requestDeleteBook(id) {
      if (pendingDeleteBookId !== id) {
        pendingDeleteBookId = id;
        renderAdminBooksList();
        return;
      }
      bookshelf = bookshelf.filter(b => b.id !== id);
      pendingDeleteBookId = null;
      renderBookshelf();
      renderAdminBooksList();
      persistIfEnabled();
      showToast("Libro eliminado de la estantería");
    }

    function applyThemePreset(accent, bg, text) {
      themeConfig.accentHex = accent;
      themeConfig.bgHex = bg;
      themeConfig.textHex = text;
      const a = document.getElementById("adm-theme-accent");
      const b = document.getElementById("adm-theme-bg");
      const t = document.getElementById("adm-theme-text");
      if (a) a.value = accent;
      if (b) b.value = bg;
      if (t) t.value = text;
      applyTheme();
      showToast("Paleta de colores aplicada");
    }

    function handleResetSiteClick() {
      const btn = document.getElementById("adm-reset-btn");
      const hint = document.getElementById("adm-reset-hint");
      if (!btn.dataset.armed) {
        btn.dataset.armed = "1";
        btn.classList.add("bg-red-500/20");
        hint.classList.remove("hidden");
        clearTimeout(resetConfirmTimer);
        resetConfirmTimer = setTimeout(() => {
          delete btn.dataset.armed;
          btn.classList.remove("bg-red-500/20");
          hint.classList.add("hidden");
        }, APP_CONFIG.ui.resetConfirmTimeoutMs);
        return;
      }
      delete btn.dataset.armed;
      btn.classList.remove("bg-red-500/20");
      hint.classList.add("hidden");
      siteConfig = deepClone(defaultSiteConfig);
      themeConfig = deepClone(defaultThemeConfig);
      episodes = deepClone(defaultEpisodes);
      bookshelf = deepClone(defaultBookshelf);
      currentEpisodeIndex = 0;
      currentSeconds = episodes[0].initialSec;
      try { localStorage.removeItem(APP_CONFIG.storageKeys.siteSnapshot); } catch (e) {}
      applyTheme();
      applySiteConfig();
      updatePlayerUI();
      populateAdminFields();
      showToast("Diseño y textos originales restaurados");
    }
  </script>

  <!-- MODULE 7: js/exporter.js — JSON, HTML, Modular ZIP Builder & Code Explorer -->
  <script id="mod-exporter" data-export-path="js/exporter.js">
    // -----------------------------------------------------------------------
    // 7. BACKUP, STANDALONE HTML, MODULAR ZIP GENERATOR & CODE EXPLORER
    // -----------------------------------------------------------------------
    const FILE_DESCRIPTIONS = {
      "index.html": "Estructura HTML semántica (enlaces locales, sin CDN de Tailwind)",
      "css/variables.css": "Tokens editables: colores, fuentes offline, radios, sombras y capas z-index",
      "css/utilities.css": "Clases utilitarias locales (reemplaza Tailwind CDN para modo sin conexión)",
      "css/styles.css": "Fondo de estudio, grano analógico, reproductor y estilos del panel admin",
      "js/variables.js": "Variables de configuración: rutas locales, audio, seguridad y presets",
      "js/data.js": "Textos, tema inicial, episodios y libros sincronizados con tus cambios",
      "js/state.js": "Estado centralizado de reproducción, filtros, modales y panel admin",
      "js/utils.js": "Funciones puras: sanitización local/URL, color, tiempo, avisos y portapapeles",
      "js/audio.js": "Motor Web Audio ambiental, reproducción MP3/WAV real y barra de progreso",
      "js/render.js": "Renderizado dinámico del blog, estantería, lector de ensayos y mini-player",
      "js/admin.js": "Panel de administrador privado, clic-para-editar y CRUD de contenido",
      "js/exporter.js": "Respaldo JSON, HTML portable, generador ZIP nativo y explorador de archivos",
      "js/main.js": "Arranque de la aplicación y vinculación de eventos del DOM",
      ".nojekyll": "Archivo vacío para que GitHub Pages sirva los archivos tal cual",
      "README.md": "Árbol modular, guía offline para Acode/Termux y publicación"
    };

    function buildCleanSnapshot() {
      const stripBlob = url => (url && String(url).startsWith("blob:")) ? "" : (url || "");
      return {
        siteConfig: {
          ...siteConfig,
          logoUrl: stripBlob(siteConfig.logoUrl),
          heroBgUrl: stripBlob(siteConfig.heroBgUrl)
        },
        themeConfig: { ...themeConfig },
        episodes: episodes.map(e => ({
          ...e,
          audioUrl: stripBlob(e.audioUrl),
          coverUrl: stripBlob(e.coverUrl)
        })),
        bookshelf: bookshelf.map(b => ({
          ...b,
          coverUrl: stripBlob(b.coverUrl)
        }))
      };
    }

    function triggerDownload(filename, content, mimeType) {
      const blob = content instanceof Blob ? content : new Blob([content], { type: mimeType });
      const url = URL.createObjectURL(blob);
      const a = document.createElement("a");
      a.href = url;
      a.download = filename;
      document.body.appendChild(a);
      a.click();
      document.body.removeChild(a);
      setTimeout(() => URL.revokeObjectURL(url), 1200);
    }

    function exportBackupJson() {
      const snapshot = buildCleanSnapshot();
      triggerDownload(APP_CONFIG.backupFilename, JSON.stringify(snapshot, null, 2), "application/json");
      showToast("Respaldo JSON descargado");
    }

    function exportStandaloneHtml() {
      closeAdminPanel();
      closeArticleModal();
      closeCodeExplorer();
      closeAdminAuthModal();
      toggleDirectEditMode(false);
      setTimeout(() => {
        const snapshot = buildCleanSnapshot();
        const serialized = JSON.stringify(snapshot).replace(/<\/script/gi, "<\\/script");
        const docClone = document.documentElement.cloneNode(true);
        const cloneBody = docClone.querySelector("body");
        if (cloneBody) {
          cloneBody.classList.remove("admin-unlocked", "edit-mode-active");
          cloneBody.style.overflow = "";
        }
        const pinInput = docClone.querySelector("#adm-new-pin");
        if (pinInput) pinInput.setAttribute("value", "");
        const authInput = docClone.querySelector("#admin-auth-input");
        if (authInput) authInput.setAttribute("value", "");
        const oldSnap = docClone.querySelector("#saved-snapshot");
        if (oldSnap) oldSnap.remove();
        const headEl = docClone.querySelector("head");
        if (headEl) {
          const snapScript = document.createElement("script");
          snapScript.id = "saved-snapshot";
          snapScript.textContent = `window.__CAPITULO_CERO_SNAPSHOT__ = ${serialized};`;
          headEl.appendChild(snapScript);
        }
        const html = "<!DOCTYPE html>\n" + docClone.outerHTML;
        triggerDownload("index.html", html, "text/html;charset=utf-8");
        showToast("HTML actualizado descargado (100% sin CDN de Tailwind)");
      }, 320);
    }

    function dedentCode(raw) {
      const lines = raw.replace(/^\n/, "").replace(/\s+$/, "").split("\n");
      const nonEmpty = lines.filter(l => l.trim().length > 0);
      const minIndent = nonEmpty.reduce((min, l) => {
        const match = l.match(/^(\s*)/);
        return Math.min(min, match ? match[1].length : 0);
      }, Infinity);
      if (!isFinite(minIndent) || minIndent === 0) return lines.join("\n") + "\n";
      return lines.map(l => l.slice(minIndent)).join("\n") + "\n";
    }

    function buildDataJsFile() {
      const snap = buildCleanSnapshot();
      return [
        "// ===========================================================================",
        "// Capítulo Cero — Contenido editable: textos, tema, episodios y libros",
        "// Sincronizado con tus ediciones actuales.",
        "// ===========================================================================",
        "",
        `const defaultSiteConfig = ${JSON.stringify(snap.siteConfig, null, 2)};`,
        "",
        `const defaultThemeConfig = ${JSON.stringify(snap.themeConfig, null, 2)};`,
        "",
        `const defaultEpisodes = ${JSON.stringify(snap.episodes, null, 2)};`,
        "",
        `const defaultBookshelf = ${JSON.stringify(snap.bookshelf, null, 2)};`,
        "",
        "function deepClone(obj) {",
        "  return JSON.parse(JSON.stringify(obj));",
        "}",
        "",
        "let siteConfig = deepClone(defaultSiteConfig);",
        "let themeConfig = deepClone(defaultThemeConfig);",
        "let episodes = deepClone(defaultEpisodes);",
        "let bookshelf = deepClone(defaultBookshelf);",
        "",
        "function applySnapshotObject(snap) {",
        '  if (!snap || typeof snap !== "object") return;',
        "  if (snap.siteConfig) siteConfig = { ...siteConfig, ...snap.siteConfig };",
        "  if (snap.themeConfig) themeConfig = { ...themeConfig, ...snap.themeConfig };",
        "  if (Array.isArray(snap.episodes) && snap.episodes.length) episodes = snap.episodes;",
        "  if (Array.isArray(snap.bookshelf)) bookshelf = snap.bookshelf;",
        "}",
        "",
        "if (window.__CAPITULO_CERO_SNAPSHOT__) {",
        "  applySnapshotObject(window.__CAPITULO_CERO_SNAPSHOT__);",
        "} else if (APP_CONFIG.autoSaveLocal) {",
        "  try {",
        "    const stored = localStorage.getItem(APP_CONFIG.storageKeys.siteSnapshot);",
        "    if (stored) applySnapshotObject(JSON.parse(stored));",
        "  } catch (e) {}",
        "}",
        ""
      ].join("\n");
    }

    function buildReadmeMd() {
      return [
        `# ${siteConfig.brandName} — Proyecto Modular Offline`,
        "",
        "Estructura limpia y escalable sin bundler ni CDN de Tailwind. Funciona 100% sin conexión en **Acode + Termux** o cualquier navegador.",
        "",
        "## Estructura de carpetas",
        "",
        "```text",
        `${APP_CONFIG.projectFolder}/`,
        "├── index.html              # Estructura HTML y enlaces locales",
        "├── .nojekyll               # Evita procesos Jekyll en GitHub Pages",
        "├── css/",
        "│   ├── variables.css       # Variables de color, tipografía offline, radios y capas",
        "│   ├── utilities.css       # Clases utilitarias locales (sin CDN)",
        "│   └── styles.css          # Fondo de estudio, grano analógico y panel admin",
        "├── js/",
        "│   ├── variables.js        # Rutas locales, audio, seguridad y presets",
        "│   ├── data.js             # Textos, tema inicial, episodios y libros",
        "│   ├── state.js            # Estado en memoria",
        "│   ├── utils.js            # Sanitización de rutas locales/URL y utilidades",
        "│   ├── audio.js            # Motor Web Audio ambiental y MP3/WAV real",
        "│   ├── render.js           # Renderizado dinámico de blog, libros y modales",
        "│   ├── admin.js            # Panel de administrador privado y CRUD",
        "│   ├── exporter.js         # Respaldo JSON, HTML y ZIP modular",
        "│   └── main.js             # Arranque y event listeners",
        "├── assets/                 # Crea estas carpetas para tus archivos locales",
        "│   ├── audio/              # ej. ep01.mp3",
        "│   ├── img/                # ej. portada01.jpg",
        "│   └── fonts/              # .woff2 opcionales para 0 peticiones externas",
        "└── README.md",
        "```",
        "",
        "## Uso en Termux + Acode",
        "",
        "```bash",
        "termux-wake-lock",
        "python -m http.server 8000",
        "```",
        "",
        "Abre `http://localhost:8000` (o `http://localhost:8000/?admin` para el editor privado).",
        ""
      ].join("\n");
    }

    function buildCleanIndexHtml() {
      const clone = document.documentElement.cloneNode(true);

      const body = clone.querySelector("body");
      if (body) {
        body.classList.remove("edit-mode-active", "admin-unlocked");
        body.style.overflow = "";
      }
      const pinInput = clone.querySelector("#adm-new-pin");
      if (pinInput) pinInput.setAttribute("value", "");
      const authInput = clone.querySelector("#admin-auth-input");
      if (authInput) authInput.setAttribute("value", "");
      const authErr = clone.querySelector("#admin-auth-error");
      if (authErr) authErr.classList.add("hidden");

      ["#admin-panel", "#nav-drawer"].forEach(sel => {
        const el = clone.querySelector(sel);
        if (el) el.classList.add("translate-x-full");
      });

      ["#admin-panel-backdrop", "#nav-drawer-backdrop"].forEach(sel => {
        const el = clone.querySelector(sel);
        if (el) {
          el.classList.add("hidden", "opacity-0");
          el.style.pointerEvents = "";
        }
      });

      ["#article-modal", "#code-explorer-modal", "#admin-auth-modal"].forEach(sel => {
        const el = clone.querySelector(sel);
        if (el) {
          el.classList.add("hidden");
          el.classList.remove("flex");
        }
      });

      const directBanner = clone.querySelector("#direct-edit-banner");
      if (directBanner) {
        directBanner.classList.add("hidden");
        directBanner.classList.remove("flex");
      }

      const toast = clone.querySelector("#toast-banner");
      if (toast) {
        toast.classList.add("-translate-y-20", "opacity-0");
        toast.classList.remove("translate-y-0", "opacity-100");
      }

      [
        "#category-filters",
        "#featured-article-container",
        "#blog-grid",
        "#bookshelf-grid",
        "#adm-theme-presets",
        "#adm-episodes-list",
        "#adm-books-list",
        "#explorer-file-list",
        "#explorer-code-view"
      ].forEach(sel => {
        const el = clone.querySelector(sel);
        if (el) el.innerHTML = "";
      });

      clone.querySelectorAll("style[data-export-path]").forEach(styleEl => {
        const path = styleEl.getAttribute("data-export-path");
        const link = document.createElement("link");
        link.setAttribute("rel", "stylesheet");
        link.setAttribute("href", path);
        styleEl.replaceWith(link);
      });

      clone.querySelectorAll("script[data-export-path]").forEach(scriptEl => {
        const path = scriptEl.getAttribute("data-export-path");
        const extScript = document.createElement("script");
        extScript.setAttribute("src", path);
        scriptEl.replaceWith(extScript);
      });

      return "<!DOCTYPE html>\n" + clone.outerHTML + "\n";
    }

    function buildModularFiles() {
      const styleNodes = document.querySelectorAll("style[data-export-path]");
      if (!styleNodes.length) {
        showToast("Ya estás en la versión modular; edita los archivos en tus carpetas.");
        return [];
      }

      const files = [
        { path: "index.html", content: buildCleanIndexHtml() }
      ];

      styleNodes.forEach(styleEl => {
        const path = styleEl.getAttribute("data-export-path");
        files.push({ path, content: dedentCode(styleEl.textContent || "") });
      });

      document.querySelectorAll("script[data-export-path]").forEach(scriptEl => {
        const path = scriptEl.getAttribute("data-export-path");
        const content = path === "js/data.js"
          ? buildDataJsFile()
          : dedentCode(scriptEl.textContent || "");
        files.push({ path, content });
      });

      files.push({ path: ".nojekyll", content: "" });
      files.push({ path: "README.md", content: buildReadmeMd() });
      return files;
    }

    function crc32(bytes) {
      if (!crc32.table) {
        const table = new Uint32Array(256);
        for (let i = 0; i < 256; i++) {
          let c = i;
          for (let k = 0; k < 8; k++) {
            c = (c & 1) ? (0xedb88320 ^ (c >>> 1)) : (c >>> 1);
          }
          table[i] = c >>> 0;
        }
        crc32.table = table;
      }
      let crc = 0xffffffff;
      for (let i = 0; i < bytes.length; i++) {
        crc = crc32.table[(crc ^ bytes[i]) & 0xff] ^ (crc >>> 8);
      }
      return (crc ^ 0xffffffff) >>> 0;
    }

    function buildZipBlob(files, rootFolder = APP_CONFIG.projectFolder) {
      const encoder = new TextEncoder();
      const now = new Date();
      const dosTime = ((now.getHours() & 0x1f) << 11) | ((now.getMinutes() & 0x3f) << 5) | ((now.getSeconds() >> 1) & 0x1f);
      const dosDate = (((Math.max(1980, now.getFullYear()) - 1980) & 0x7f) << 9) | (((now.getMonth() + 1) & 0x0f) << 5) | (now.getDate() & 0x1f);

      const localParts = [];
      const centralParts = [];
      let offset = 0;

      files.forEach(file => {
        const nameBytes = encoder.encode(`${rootFolder}/${file.path}`);
        const dataBytes = encoder.encode(file.content);
        const crc = crc32(dataBytes);

        const lh = new ArrayBuffer(30);
        const lv = new DataView(lh);
        lv.setUint32(0, 0x04034b50, true);
        lv.setUint16(4, 20, true);
        lv.setUint16(6, 0x0800, true);
        lv.setUint16(8, 0, true);
        lv.setUint16(10, dosTime, true);
        lv.setUint16(12, dosDate, true);
        lv.setUint32(14, crc, true);
        lv.setUint32(18, dataBytes.length, true);
        lv.setUint32(22, dataBytes.length, true);
        lv.setUint16(26, nameBytes.length, true);
        lv.setUint16(28, 0, true);

        localParts.push(new Uint8Array(lh), nameBytes, dataBytes);

        const ch = new ArrayBuffer(46);
        const cv = new DataView(ch);
        cv.setUint32(0, 0x02014b50, true);
        cv.setUint16(4, 20, true);
        cv.setUint16(6, 20, true);
        cv.setUint16(8, 0x0800, true);
        cv.setUint16(10, 0, true);
        cv.setUint16(12, dosTime, true);
        cv.setUint16(14, dosDate, true);
        cv.setUint32(16, crc, true);
        cv.setUint32(20, dataBytes.length, true);
        cv.setUint32(24, dataBytes.length, true);
        cv.setUint16(28, nameBytes.length, true);
        cv.setUint16(30, 0, true);
        cv.setUint16(32, 0, true);
        cv.setUint16(34, 0, true);
        cv.setUint16(36, 0, true);
        cv.setUint32(38, 0, true);
        cv.setUint32(42, offset, true);

        centralParts.push(new Uint8Array(ch), nameBytes);
        offset += 30 + nameBytes.length + dataBytes.length;
      });

      const centralSize = centralParts.reduce((sum, part) => sum + part.byteLength, 0);

      const eocd = new ArrayBuffer(22);
      const ev = new DataView(eocd);
      ev.setUint32(0, 0x06054b50, true);
      ev.setUint16(4, 0, true);
      ev.setUint16(6, 0, true);
      ev.setUint16(8, files.length, true);
      ev.setUint16(10, files.length, true);
      ev.setUint32(12, centralSize, true);
      ev.setUint32(16, offset, true);
      ev.setUint16(20, 0, true);

      return new Blob([...localParts, ...centralParts, new Uint8Array(eocd)], { type: "application/zip" });
    }

    function downloadModularZip() {
      const files = buildModularFiles();
      if (!files.length) return;
      const zipBlob = buildZipBlob(files, APP_CONFIG.projectFolder);
      triggerDownload(APP_CONFIG.zipFilename, zipBlob, "application/zip");
      showToast(`Proyecto offline descargado (${files.length} archivos en .zip)`);
    }

    function openCodeExplorer() {
      if (!isAdminUnlocked) {
        openAdminAuthModal(() => openCodeExplorer());
        return;
      }
      closeAdminPanel();
      cachedModularFiles = buildModularFiles();
      if (!cachedModularFiles.length) return;

      activeExplorerFilePath = cachedModularFiles[0].path;
      renderExplorerSidebar();
      selectExplorerFile(activeExplorerFilePath);

      const modal = document.getElementById("code-explorer-modal");
      modal.classList.remove("hidden");
      modal.classList.add("flex");
      document.body.style.overflow = "hidden";
    }

    function closeCodeExplorer() {
      const modal = document.getElementById("code-explorer-modal");
      if (!modal) return;
      modal.classList.add("hidden");
      modal.classList.remove("flex");
      document.body.style.overflow = "";
    }

    function renderExplorerSidebar() {
      const list = document.getElementById("explorer-file-list");
      const encoder = new TextEncoder();
      list.innerHTML = cachedModularFiles.map(file => {
        const isActive = file.path === activeExplorerFilePath;
        const sizeLabel = formatBytes(encoder.encode(file.content).byteLength);
        const extColor = file.path.endsWith(".css")
          ? "text-sky-300"
          : file.path.endsWith(".js")
            ? "text-amber-300"
            : file.path.endsWith(".md")
              ? "text-emerald-300"
              : "text-copper-400";

        return `
          <button
            type="button"
            onclick="selectExplorerFile('${escapeHtml(file.path)}')"
            class="w-full flex items-center justify-between gap-2 px-2.5 py-2 rounded-lg text-left transition-colors ${isActive ? "bg-copper-500/20 border border-copper-500/40 text-cream-50" : "text-cream-300 hover:bg-white/5 border border-transparent"}"
          >
            <span class="text-xs font-mono truncate">
              <span class="${extColor}">●</span> ${escapeHtml(file.path)}
            </span>
            <span class="text-[10px] text-cream-400 tabular-nums flex-shrink-0">${sizeLabel}</span>
          </button>
        `;
      }).join("");
    }

    function selectExplorerFile(filePath) {
      const file = cachedModularFiles.find(f => f.path === filePath);
      if (!file) return;
      activeExplorerFilePath = filePath;
      document.getElementById("explorer-active-path").textContent = file.path;
      document.getElementById("explorer-active-desc").textContent = FILE_DESCRIPTIONS[file.path] || "Archivo del proyecto";
      document.getElementById("explorer-code-view").textContent = file.content || "(archivo vacío intencional para GitHub Pages)";
      renderExplorerSidebar();
    }

    function copyActiveExplorerFile() {
      const file = cachedModularFiles.find(f => f.path === activeExplorerFilePath);
      if (!file) return;
      copyTextToClipboard(
        file.content,
        `Código de ${file.path} copiado al portapapeles`,
        'No se pudo copiar; usa "Descargar archivo"'
      );
    }

    function downloadActiveExplorerFile() {
      const file = cachedModularFiles.find(f => f.path === activeExplorerFilePath);
      if (!file) return;
      const filename = file.path.split("/").pop();
      const mime = file.path.endsWith(".css")
        ? "text/css;charset=utf-8"
        : file.path.endsWith(".js")
          ? "text/javascript;charset=utf-8"
          : file.path.endsWith(".md")
            ? "text/markdown;charset=utf-8"
            : "text/html;charset=utf-8";
      triggerDownload(filename, file.content, mime);
      showToast(`Archivo ${filename} descargado`);
    }
  </script>

  <!-- MODULE 8: js/main.js — Application bootstrap & DOM event bindings -->
  <script id="mod-main" data-export-path="js/main.js">
    // -----------------------------------------------------------------------
    // 8. INITIALIZATION & EVENT BINDINGS
    // -----------------------------------------------------------------------
    document.addEventListener("DOMContentLoaded", () => {
      try {
        if (sessionStorage.getItem(APP_CONFIG.storageKeys.adminUnlocked) === "1") {
          isAdminUnlocked = true;
          document.body.classList.add("admin-unlocked");
        }
      } catch (e) {}

      applyTheme();
      applySiteConfig();
      renderThemePresets();
      updatePlayerUI();
      initScrubberEvents();

      const adminParam = APP_CONFIG.admin.queryParam;
      const hasAdminParam = new URLSearchParams(window.location.search).has(adminParam) || window.location.hash === `#${adminParam}`;
      if (hasAdminParam) {
        setTimeout(() => openAdminPanel("hero"), 250);
      }

      const brandLogoLink = document.getElementById("brand-logo-link");
      if (brandLogoLink) brandLogoLink.addEventListener("click", handleSecretUnlockTap);
      const footerEmblem = document.getElementById("footer-secret-emblem");
      if (footerEmblem) footerEmblem.addEventListener("click", handleSecretUnlockTap);

      document.getElementById("admin-auth-form").addEventListener("submit", (e) => {
        e.preventDefault();
        attemptAdminUnlock(document.getElementById("admin-auth-input").value);
      });
      document.getElementById("admin-auth-modal").addEventListener("click", (e) => {
        if (e.target.id === "admin-auth-modal") closeAdminAuthModal();
      });

      document.getElementById("adm-pin-form").addEventListener("submit", (e) => {
        e.preventDefault();
        updateAdminAccessKey(document.getElementById("adm-new-pin").value);
      });

      realAudio.addEventListener("timeupdate", () => {
        if (!sanitizeMediaUrl(episodes[currentEpisodeIndex]?.audioUrl, "audio")) return;
        currentSeconds = Math.floor(realAudio.currentTime);
        updatePlayerUI();
      });
      realAudio.addEventListener("ended", () => {
        if (isRepeat) {
          realAudio.currentTime = 0;
          realAudio.play().catch(() => {});
        } else {
          nextEpisode();
        }
      });

      document.getElementById("btn-play-pause").addEventListener("click", togglePlayback);
      document.getElementById("mini-play-btn").addEventListener("click", togglePlayback);
      document.getElementById("btn-prev").addEventListener("click", prevEpisode);
      document.getElementById("btn-next").addEventListener("click", nextEpisode);

      document.getElementById("btn-shuffle").addEventListener("click", (e) => {
        isShuffle = !isShuffle;
        e.currentTarget.classList.toggle("text-copper-400", isShuffle);
        e.currentTarget.classList.toggle("text-cream-100/85", !isShuffle);
        showToast(isShuffle ? "Reproducción aleatoria activada" : "Reproducción aleatoria desactivada");
      });

      document.getElementById("btn-repeat").addEventListener("click", (e) => {
        isRepeat = !isRepeat;
        e.currentTarget.classList.toggle("text-copper-400", isRepeat);
        e.currentTarget.classList.toggle("text-cream-100/85", !isRepeat);
        showToast(isRepeat ? "Repetir capítulo activado" : "Repetir capítulo desactivado");
      });

      document.getElementById("hero-like-btn").addEventListener("click", () => {
        isLiked = !isLiked;
        const heartIcon = document.getElementById("hero-heart-icon");
        if (isLiked) {
          heartIcon.setAttribute("fill", themeConfig.accentHex);
          heartIcon.setAttribute("stroke", themeConfig.accentHex);
          heartIcon.classList.add("scale-110");
          showToast(`${siteConfig.brandName} añadido a tus favoritos`);
        } else {
          heartIcon.setAttribute("fill", "none");
          heartIcon.setAttribute("stroke", "currentColor");
          heartIcon.classList.remove("scale-110");
          showToast("Eliminado de favoritos");
        }
      });

      document.getElementById("menu-toggle-btn").addEventListener("click", openDrawer);
      document.getElementById("close-drawer-btn").addEventListener("click", closeDrawer);
      document.getElementById("nav-drawer-backdrop").addEventListener("click", closeDrawer);

      document.getElementById("admin-panel-backdrop").addEventListener("click", () => {
        if (!isPeekingLive) closeAdminPanel();
      });

      document.addEventListener("keydown", (e) => {
        if ((e.ctrlKey || e.metaKey) && e.shiftKey && e.key.toLowerCase() === "e") {
          e.preventDefault();
          openAdminPanel();
        } else if (e.key === "Escape") {
          closeArticleModal();
          closeCodeExplorer();
          closeAdminAuthModal();
        }
      });

      document.addEventListener("click", (e) => {
        if (!isDirectEditMode) return;
        if (
          e.target.closest("#admin-panel") ||
          e.target.closest("#direct-edit-banner") ||
          e.target.closest("#admin-fab") ||
          e.target.closest("#code-explorer-modal")
        ) return;
        const target = e.target.closest("[data-edit-tab]");
        if (target) {
          e.preventDefault();
          e.stopPropagation();
          const tab = target.getAttribute("data-edit-tab");
          const focusId = target.getAttribute("data-edit-focus");
          toggleDirectEditMode(false);
          openAdminPanel(tab, focusId);
        }
      }, true);

      document.querySelectorAll(".admin-tab-btn").forEach(btn => {
        btn.addEventListener("click", () => switchAdminTab(btn.getAttribute("data-admin-tab")));
      });

      const liveBind = (id, handler) => {
        const el = document.getElementById(id);
        if (el) el.addEventListener("input", (e) => { handler(e.target.value); applySiteConfig(); });
      };
      liveBind("adm-brand-name", v => siteConfig.brandName = v || "Capítulo Cero");
      liveBind("adm-hero-scroll", v => siteConfig.heroScrollLabel = v);
      liveBind("adm-hero-eyebrow", v => siteConfig.heroEyebrow = v);
      liveBind("adm-hero-word1", v => siteConfig.heroWord1 = v);
      liveBind("adm-hero-word2", v => siteConfig.heroWord2 = v);
      liveBind("adm-hero-desc", v => siteConfig.heroDescription = v);
      liveBind("adm-drawer-quote", v => siteConfig.drawerQuote = v);
      liveBind("adm-drawer-season", v => siteConfig.drawerSeason = v);
      liveBind("adm-blog-eyebrow", v => siteConfig.blogEyebrow = v);
      liveBind("adm-blog-title", v => siteConfig.blogTitlePrefix = v);
      liveBind("adm-blog-accent", v => siteConfig.blogTitleAccent = v);
      liveBind("adm-blog-desc", v => siteConfig.blogDescription = v);
      liveBind("adm-blog-categories", v => {
        siteConfig.categories = v.split(",").map(s => s.trim()).filter(Boolean);
      });
      liveBind("adm-shelf-eyebrow", v => siteConfig.bookshelfEyebrow = v);
      liveBind("adm-shelf-title", v => siteConfig.bookshelfTitle = v);
      liveBind("adm-shelf-desc", v => siteConfig.bookshelfDescription = v);
      liveBind("adm-news-eyebrow", v => siteConfig.newsletterEyebrow = v);
      liveBind("adm-news-title", v => siteConfig.newsletterTitle = v);
      liveBind("adm-news-desc", v => siteConfig.newsletterDescription = v);
      liveBind("adm-news-btn", v => siteConfig.newsletterBtnText = v);
      liveBind("adm-footer-tagline", v => siteConfig.footerTagline = v);
      liveBind("adm-logo-url", v => siteConfig.logoUrl = v.trim());
      liveBind("adm-bg-url", v => siteConfig.heroBgUrl = v.trim());

      document.getElementById("adm-hero-show-mic").addEventListener("change", (e) => {
        siteConfig.heroShowMic = e.target.checked;
        applySiteConfig();
      });

      document.getElementById("adm-logo-upload").addEventListener("change", (e) => {
        const file = e.target.files?.[0];
        if (!file) return;
        siteConfig.logoUrl = URL.createObjectURL(file);
        document.getElementById("adm-logo-url").value = "";
        applySiteConfig();
        showToast("Logotipo cargado");
      });

      document.getElementById("adm-bg-upload").addEventListener("change", (e) => {
        const file = e.target.files?.[0];
        if (!file) return;
        siteConfig.heroBgUrl = URL.createObjectURL(file);
        document.getElementById("adm-bg-url").value = "";
        applySiteConfig();
        showToast("Fondo de portada actualizado");
      });

      document.getElementById("adm-ep-audio-upload").addEventListener("change", (e) => {
        const file = e.target.files?.[0];
        if (!file) return;
        tempEpisodeAudioUrl = URL.createObjectURL(file);
        tempEpisodeAudioName = file.name;
        document.getElementById("adm-ep-audio-url").value = "";
        document.getElementById("adm-ep-audio-status").textContent = file.name;

        const probe = new Audio(tempEpisodeAudioUrl);
        probe.addEventListener("loadedmetadata", () => {
          if (isFinite(probe.duration) && probe.duration > 1) {
            document.getElementById("adm-ep-duration").value = formatTime(probe.duration);
          }
        });
        showToast(`Audio cargado: ${file.name}`);
      });

      document.getElementById("adm-ep-audio-url").addEventListener("input", (e) => {
        const val = e.target.value.trim();
        tempEpisodeAudioUrl = val;
        tempEpisodeAudioName = val ? (val.split("/").pop() || "Audio local/URL") : "";
        document.getElementById("adm-ep-audio-status").textContent = val ? tempEpisodeAudioName : "Sin audio (usa ambiente)";
      });

      document.getElementById("adm-ep-cover-upload").addEventListener("change", (e) => {
        const file = e.target.files?.[0];
        if (!file) return;
        tempEpisodeCoverUrl = URL.createObjectURL(file);
        document.getElementById("adm-ep-cover-url").value = "";
        const prev = document.getElementById("adm-ep-cover-preview");
        prev.src = tempEpisodeCoverUrl;
        prev.classList.remove("hidden");
        showToast("Portada de episodio cargada");
      });

      document.getElementById("adm-ep-cover-url").addEventListener("input", (e) => {
        const val = e.target.value.trim();
        tempEpisodeCoverUrl = val;
        const prev = document.getElementById("adm-ep-cover-preview");
        const safe = sanitizeMediaUrl(val, "image");
        if (safe) {
          prev.src = safe;
          prev.classList.remove("hidden");
        } else {
          prev.classList.add("hidden");
        }
      });

      document.getElementById("adm-episode-form").addEventListener("submit", (e) => {
        e.preventDefault();
        const rawId = document.getElementById("adm-ep-id").value;
        const paragraphs = document.getElementById("adm-ep-body").value
          .split(/\n\s*\n/)
          .map(p => p.trim())
          .filter(Boolean);
        const timestamps = document.getElementById("adm-ep-timestamps").value
          .split("\n")
          .map(line => line.trim())
          .filter(Boolean)
          .map(line => {
            const [t, ...rest] = line.split("|");
            const timeSec = parseDurationToSeconds(t);
            const txt = rest.join("|").trim() || "Momento clave";
            return { timeSec, label: `${formatTime(timeSec)} · ${txt}` };
          });

        const payload = {
          number: document.getElementById("adm-ep-number").value.trim(),
          category: document.getElementById("adm-ep-category").value || siteConfig.categories[0] || "General",
          date: document.getElementById("adm-ep-date").value.trim(),
          readTime: document.getElementById("adm-ep-readtime").value.trim() || "5 min de lectura",
          durationSec: parseDurationToSeconds(document.getElementById("adm-ep-duration").value),
          title: document.getElementById("adm-ep-title").value.trim(),
          shortLabel: document.getElementById("adm-ep-short").value.trim(),
          book: document.getElementById("adm-ep-book").value.trim(),
          audioUrl: tempEpisodeAudioUrl,
          audioName: tempEpisodeAudioName,
          coverUrl: tempEpisodeCoverUrl,
          excerpt: document.getElementById("adm-ep-excerpt").value.trim(),
          quote: document.getElementById("adm-ep-quote").value.trim(),
          paragraphs: paragraphs.length ? paragraphs : [document.getElementById("adm-ep-excerpt").value.trim()],
          timestamps
        };

        if (rawId === "") {
          const nextId = episodes.length ? Math.max(...episodes.map(x => x.id)) + 1 : 0;
          episodes.unshift({ id: nextId, initialSec: 0, comments: [], ...payload });
          showToast("Nuevo episodio publicado");
        } else {
          const idNum = parseInt(rawId, 10);
          const idx = episodes.findIndex(x => x.id === idNum);
          if (idx !== -1) {
            episodes[idx] = { ...episodes[idx], ...payload };
            showToast("Episodio actualizado");
          }
        }

        renderFeaturedArticle();
        renderBlogGrid();
        updatePlayerUI();
        persistIfEnabled();
        cancelEpisodeForm();
      });

      document.getElementById("adm-book-cover-upload").addEventListener("change", (e) => {
        const file = e.target.files?.[0];
        if (!file) return;
        tempBookCoverUrl = URL.createObjectURL(file);
        document.getElementById("adm-book-cover-url").value = "";
        showToast("Portada de libro cargada");
      });

      document.getElementById("adm-book-cover-url").addEventListener("input", (e) => {
        tempBookCoverUrl = e.target.value.trim();
      });

      document.getElementById("adm-book-form").addEventListener("submit", (e) => {
        e.preventDefault();
        const rawId = document.getElementById("adm-book-id").value;
        const payload = {
          tag: document.getElementById("adm-book-tag").value.trim(),
          year: document.getElementById("adm-book-year").value.trim(),
          title: document.getElementById("adm-book-title").value.trim(),
          author: document.getElementById("adm-book-author").value.trim(),
          description: document.getElementById("adm-book-desc").value.trim(),
          coverUrl: tempBookCoverUrl,
          linkedEpisodeId: parseInt(document.getElementById("adm-book-episode").value, 10) || episodes[0]?.id || 0
        };

        if (rawId === "") {
          const nextId = bookshelf.length ? Math.max(...bookshelf.map(x => x.id)) + 1 : 0;
          bookshelf.push({ id: nextId, ...payload });
          showToast("Libro agregado a la estantería");
        } else {
          const idNum = parseInt(rawId, 10);
          const idx = bookshelf.findIndex(x => x.id === idNum);
          if (idx !== -1) bookshelf[idx] = { ...bookshelf[idx], ...payload };
          showToast("Libro actualizado");
        }
        renderBookshelf();
        persistIfEnabled();
        cancelBookForm();
      });

      document.getElementById("adm-theme-accent").addEventListener("input", (e) => {
        themeConfig.accentHex = e.target.value;
        applyTheme();
      });
      document.getElementById("adm-theme-bg").addEventListener("input", (e) => {
        themeConfig.bgHex = e.target.value;
        applyTheme();
      });
      document.getElementById("adm-theme-text").addEventListener("input", (e) => {
        themeConfig.textHex = e.target.value;
        applyTheme();
      });

      document.getElementById("adm-import-json").addEventListener("change", (e) => {
        const file = e.target.files?.[0];
        if (!file) return;
        const reader = new FileReader();
        reader.onload = () => {
          try {
            const parsed = JSON.parse(String(reader.result));
            if (parsed.siteConfig) siteConfig = { ...defaultSiteConfig, ...parsed.siteConfig };
            if (parsed.themeConfig) themeConfig = { ...defaultThemeConfig, ...parsed.themeConfig };
            if (Array.isArray(parsed.episodes) && parsed.episodes.length) episodes = parsed.episodes;
            if (Array.isArray(parsed.bookshelf)) bookshelf = parsed.bookshelf;
            currentEpisodeIndex = 0;
            currentSeconds = episodes[0]?.initialSec ?? 0;
            applyTheme();
            applySiteConfig();
            updatePlayerUI();
            populateAdminFields();
            renderAdminEpisodesList();
            renderAdminBooksList();
            persistIfEnabled();
            showToast("Respaldo JSON importado correctamente");
          } catch (err) {
            showToast("El archivo JSON no tiene un formato válido");
          }
          e.target.value = "";
        };
        reader.readAsText(file);
      });

      document.getElementById("close-modal-btn").addEventListener("click", closeArticleModal);
      document.getElementById("article-modal").addEventListener("click", (e) => {
        if (e.target.id === "article-modal") closeArticleModal();
      });
      document.getElementById("code-explorer-modal").addEventListener("click", (e) => {
        if (e.target.id === "code-explorer-modal") closeCodeExplorer();
      });

      document.getElementById("comment-form").addEventListener("submit", (e) => {
        e.preventDefault();
        const authorInput = document.getElementById("comment-author");
        const textInput = document.getElementById("comment-text");
        const ep = episodes.find(item => item.id === currentModalEpisodeId);
        if (ep && authorInput.value.trim() && textInput.value.trim()) {
          ep.comments.push({
            author: authorInput.value.trim(),
            text: textInput.value.trim()
          });
          renderModalComments(ep);
          persistIfEnabled();
          authorInput.value = "";
          textInput.value = "";
          showToast("Tu nota fue publicada en este capítulo");
        }
      });

      document.getElementById("newsletter-form").addEventListener("submit", (e) => {
        e.preventDefault();
        const emailInput = document.getElementById("newsletter-email");
        if (emailInput.value.trim()) {
          showToast(`¡Bienvenido! Enviaremos las cartas a ${emailInput.value.trim()}`);
          emailInput.value = "";
        }
      });

      window.addEventListener("scroll", handleScrollMiniPlayer, { passive: true });
    });
  </script>
</body>
</html>
