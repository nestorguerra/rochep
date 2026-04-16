# NSCLC Navigator 🫁

Asistente clínico interactivo para el manejo del cáncer de pulmón no microcítico (NSCLC) basado en la guía **NCCN Clinical Practice Guidelines in Oncology – Non-Small Cell Lung Cancer v3.2023**.

App web mobile-first, estilo iOS, sin dependencias externas, totalmente autocontenida en un único HTML.

---

## 🎯 Características

- **Diagnóstico y evaluación inicial** — ruta pretratamiento completa (NSCL-1 a NSCL-14)
- **Estadificación TNM AJCC 8ª ed.** — calculadora interactiva
- **Árbol de decisión terapéutica** por estadio, histología y biomarcador (EGFR, ALK, KRAS G12C, ROS1, BRAF, NTRK, METex14, RET, HER2, PD-L1…)
- **Seguimiento post-tratamiento** y recurrencia (NSCL-16 / NSCL-17)
- **Referencias NCCN** en cada recomendación (NSCL-1 a NSCL-K)
- **Diseño iOS-like** con backdrop blur, transiciones suaves y PWA-ready

---

## 🚀 Cómo publicarlo en GitHub Pages (desde la web, sin terminal)

### 1. Crear el repositorio

1. Entra en [github.com](https://github.com) e inicia sesión.
2. Arriba a la derecha pulsa **`+`** → **New repository**.
3. Nombre del repo: `nsclc-navigator` (o el que prefieras).
4. Marca **Public** (obligatorio para usar GitHub Pages gratis).
5. **No** marques "Add a README file" (ya lo tienes en el ZIP).
6. Pulsa **Create repository**.

### 2. Subir los archivos

1. En la página del repo vacío, pulsa **"uploading an existing file"** (enlace azul en el centro).
2. Arrastra todos los archivos del ZIP (`index.html`, `README.md`, `LICENSE`, `.gitignore`) a la zona de drop.
3. Abajo pulsa **Commit changes**.

### 3. Activar GitHub Pages

1. En el repo, pestaña **Settings** (arriba a la derecha).
2. Menú lateral izquierdo → **Pages**.
3. En **Source**, selecciona **Deploy from a branch**.
4. En **Branch** elige `main` + `/ (root)` y pulsa **Save**.
5. Espera 1-2 minutos. Recarga la página de Pages y verás la URL:

   ```
   https://TU_USUARIO.github.io/nsclc-navigator/
   ```

¡Listo! Ya está online y funcionando al 100%.

---

## 📱 Instalación como app en el móvil

Para usarlo como app nativa en iPhone/Android:

**iOS (Safari):**
1. Abre la URL de GitHub Pages en Safari.
2. Pulsa el botón Compartir (cuadrado con flecha).
3. Selecciona **Añadir a pantalla de inicio**.

**Android (Chrome):**
1. Abre la URL en Chrome.
2. Menú `⋮` → **Añadir a pantalla principal**.

---

## 🔒 Uso local (sin subir a internet)

Si prefieres usarlo solo en tu ordenador: descarga el ZIP, descomprime y haz doble clic en `index.html`. Funciona offline sin necesidad de servidor.

---

## ⚠️ Aviso médico-legal

Esta herramienta es una **ayuda de decisión clínica** construida a partir de la guía NCCN NSCLC v3.2023. **No sustituye al juicio clínico ni a la evaluación multidisciplinar**. Todas las recomendaciones son categoría 2A salvo indicación contraria. Se recomienda encarecidamente la participación en ensayos clínicos cuando sea apropiado.

La guía NCCN se actualiza varias veces al año. Verifica siempre que la versión utilizada es la más reciente en [nccn.org](https://www.nccn.org).

---

## 📄 Licencia

MIT License — ver archivo `LICENSE`.

El contenido clínico procede de la guía NCCN®, propiedad de National Comprehensive Cancer Network® — todos los derechos reservados por NCCN.

---

## 🛠️ Stack técnico

- HTML5 + CSS3 + Vanilla JavaScript
- Sin frameworks, sin dependencias, sin build step
- ~86 KB, archivo único
- Compatible con Safari 13+, Chrome 80+, Firefox 75+, Edge 80+

---

Construido con ❤️ para equipos de oncología.
