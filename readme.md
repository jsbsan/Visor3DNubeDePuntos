# Visor 3D de Nube de Puntos

Un visor interactivo de alto rendimiento para nubes de puntos densas en 3D, construido en un **único archivo HTML** autónomo utilizando **Three.js (WebGL)** y **Tailwind CSS**. Ideal para visualizar escaneos LiDAR, fotogrametría y modelos de proyectos **BIE** directamente en el navegador sin necesidad de instalar software ni servidores.

---

## Capturas de pantalla


![Vista general del visor](assets/vista-general.png)
![Modo mapa de elevación](assets/mapa-elevacion.png)


---

## Características principales

* **Rendimiento acelerado por GPU:** Renderizado fluido de decenas de miles de puntos con indicador de FPS en tiempo real y conteo de puntos activos.
* **Arrastrar y soltar (Drag & Drop):** Arrastra cualquier archivo compatible desde tu ordenador y suéltalo en cualquier parte de la ventana para abrirlo al instante.
* **Título dinámico:** La cabecera y el título de la pestaña del navegador se actualizan automáticamente con el nombre del archivo cargado, el número de puntos y el formato detectado.
* **Múltiples formatos soportados:**
  * `.PLY` (ASCII y binario, además de detección automática si el archivo está codificado en Base64).
  * `.XYZ`, `.TXT`, `.PTS`, `.CSV` y `.FLY` (con o sin columnas de color RGB).
  * **Importación directa desde Base64:** Modal integrado para pegar cadenas de coordenadas `P` (`Float32Array`) y colores `C` (`Uint8Array`), o un archivo `.PLY` completo en Base64.
* **Modos de visualización:**
  * Color **Original (RGB)**.
  * **Mapa de elevación** automático según la altura (eje Y).
  * Ajuste en tiempo real del **tamaño de punto**.
  * Selector de **color de fondo** (Oscuro, Pizarra, Negro puro, Claro).
  * Rejilla y ejes de referencia activables.
* **Navegación y cámara:**
  * Controles suaves con inercia (`OrbitControls`).
  * Vistas rápidas preconfiguradas: **Iso**, **Planta**, **Frente** y **Perfil**.
  * Opción de **autorrotación suave**.
  * Interfaz moderna con estilo *glassmorphism* adaptable a ordenadores y móviles.

---

## Cómo usarlo

1. Descarga o clona este repositorio:
   ```bash
   git clone https://github.com/jsbsan/Visor3DNubeDePuntos.git
   ```
2. Abre el archivo `visor_avanzado_de_nube_de_puntos_3d.html` directamente en cualquier navegador moderno (Chrome, Firefox, Edge, Safari).
3. Al abrirlo se cargará una **nube de demostración** de 70,000 puntos.
4. Para abrir tus propios datos:
   * **Arrastra y suelta** tu archivo sobre la ventana.
   * Usa el botón **Subir .PLY / .XYZ / .TXT / .FLY** en el panel derecho.
   * O haz clic en **Pegar cadenas Base64 (P y C)**.

---

## Publicar en línea con GitHub Pages

Como toda la aplicación está en un solo archivo HTML, puedes alojarla gratis en GitHub Pages en menos de un minuto:

1. **(Opcional pero recomendado):** Renombra `visor_avanzado_de_nube_de_puntos_3d.html` a `index.html` para que se abra automáticamente en la raíz de tu enlace.
2. En tu repositorio de GitHub, ve a **Settings** (Configuración) > **Pages** (en el menú lateral izquierdo).
3. En **Build and deployment** > **Source**, selecciona **Deploy from a branch**.
4. En **Branch**, elige `main` (o `master`) y la carpeta `/ (root)`, y haz clic en **Save**.
5. En unos instantes tendrás tu visor accesible en:
   `https://tu-usuario.github.io/tu-repositorio/`

*(Si no renombras el archivo, podrás acceder en `https://tu-usuario.github.io/tu-repositorio/visor_avanzado_de_nube_de_puntos_3d.html`.)*

---

## Controles

| Acción | Control |
| :--- | :--- |
| **Rotar** | Clic izquierdo + arrastrar (o 1 dedo en móvil) |
| **Mover (Pan)** | Clic derecho + arrastrar (o 2 dedos en móvil) |
| **Zoom** | Rueda del ratón (o pellizcar en móvil) |
| **Centrar vista** | Doble clic en el lienzo |

---

## Tecnologías utilizadas

* [Three.js](https://threejs.org/) (`r128`) — Renderizado WebGL, `OrbitControls` y `PLYLoader`.
* [Tailwind CSS](https://tailwindcss.com/) — Estilos y diseño responsivo.
* HTML5 File API & Drag and Drop API — Carga local de archivos sin subir datos a ningún servidor.

---

## Estructura del proyecto

```text
.
├── visor_avanzado_de_nube_de_puntos_3d.html   # Aplicación completa (HTML + CSS + JS)
└── README.md                                  # Documentación del repositorio
```

---

## Autores

* **Julio Sanchez Berro**
* **Gemini**

---

## Licencia

Este proyecto está bajo la licencia **GNU General Public License v3.0 (GPL-3.0)**. Consulta el archivo [LICENSE](LICENSE) o la [web oficial de GNU](https://www.gnu.org/licenses/gpl-3.0.html) para más detalles.
