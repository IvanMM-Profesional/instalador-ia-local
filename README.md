# Instalador de IA local

> *Instalador para Windows que lee las características del equipo, recomienda el modelo de IA local que puede ejecutar y lo instala con comprobación de integridad y consentimiento expreso del usuario.*

![Demostración: aceptar, descargar, verificar e instalar](docs/demo.gif)

**Qué problema resuelve**

Poner un modelo de IA a funcionar en local exige saber qué modelo aguanta cada ordenador.
Además hay que instalar un motor y descargar varios gigas sin saber si lo bajado es lo que debía ser.
Este instalador mira el equipo, elige el modelo que le cabe, lo instala verificado y comprueba que responde, sin pasos a mano.

**Proyecto desarrollado en colaboración.** Código privado; este repositorio es un escaparate.

---

## Vídeo

[▶ Ver la demostración completa (54 s)](https://ivanmm-profesional.github.io/instalador-ia-local/docs/video/instalador-ia-local.mp4) · [MP4 en el repositorio](docs/video/instalador-ia-local.mp4)

## Capturas

| | |
|---|---|
| ![Bienvenida](docs/capturas/01-bienvenida.png) | ![Análisis y recomendación](docs/capturas/02-analisis-y-recomendacion.png) |
| *Antes de tocar nada explica qué hará: primero solo lee el equipo.* | *El análisis de solo lectura clasifica el equipo por RAM y VRAM y recomienda el modelo.* |
| ![Consentimiento](docs/capturas/03-consentimiento.png) | ![Instalación verificada](docs/capturas/04-instalacion-verificada.png) |
| *Antes de descargar enseña qué instala, de dónde y cuánto ocupa, y espera a «Aceptar e instalar».* | *Instalación por pasos: el instalador del motor se comprueba por SHA-256 y firma digital antes de ejecutarse.* |
| ![Resultado](docs/capturas/05-resultado.png) | |
| *Prueba final: velocidad, si se ejecuta en GPU o CPU, y confirmación de que todo queda en el equipo.* | |

Capturas en modo demostración, con un equipo simulado (16 GB de RAM y GPU de 8 GB). Las cifras de velocidad de la última pantalla son las del modo demostración, no una medición.

## Cómo funciona

- **Diagnóstico de solo lectura:** lee la memoria, el procesador (incluido AVX2), la tarjeta gráfica y su memoria de vídeo, el disco libre y la versión de Windows, sin instalar ni cambiar nada. Las gráficas integradas no cuentan como GPU para IA.
- **Recomendación por niveles definidos en datos:** un archivo de niveles, sin umbrales en el código, asigna el nivel Básico, Medio o Alto, y con él un modelo de 2B, 4B o 9B parámetros, según la RAM y la VRAM. Si el equipo no llega o falta disco, lo explica y no instala nada.
- **Supervisión humana:** antes de descargar enseña qué va a instalar, de dónde, cuánto ocupa y en qué unidad, y solo sigue si el usuario lo acepta. Se puede cancelar en cualquier momento (la descarga se reanuda) y, al final, quitar el modelo con confirmación.
- **Descarga verificada:**
  - solo por `https` y desde una lista de servidores permitidos;
  - la versión del motor está fijada;
  - antes de ejecutar se comprueban el tamaño, el **SHA-256** y la **firma digital** del instalador;
  - no pide permisos de administrador.
- **Local y privado:**
  - el motor de IA escucha solo en el propio equipo, y se comprueba;
  - no se envía ningún dato del usuario;
  - el informe que se guarda no lleva usuario, nombre del equipo ni rutas;
  - no deja tareas de arranque automático.
- **Prueba final:** dos respuestas cortas del modelo para medir el tiempo de la primera respuesta, la velocidad con el modelo cargado y si se ejecuta en GPU, en CPU o mezclado.

## Tecnologías

- **Python 3:** detector e instalación con la librería estándar.
- **Interfaz:** pywebview sobre Edge WebView2, con HTML, CSS y JavaScript.
- **Lectura del equipo:** APIs y registro de Windows, `nvidia-smi` y verificación de firmas con PowerShell.
- **Motor de IA:** Ollama, desacoplado: cambiar de motor es un bloque en el archivo de niveles. Modelos Qwen3.5 (2B, 4B y 9B).
- **Empaquetado y pruebas:** PyInstaller (un solo `.exe`) y unittest.

## Estado

- Los umbrales de los niveles son una propuesta: el nivel Alto se ha medido en una GPU de 10 GB y los otros dos niveles aún no están validados. La propia app lo avisa en pantalla.
- El `.exe` aún no está firmado ni probado en un Windows limpio.

---

Más proyectos en [github.com/IvanMM-Profesional](https://github.com/IvanMM-Profesional) · [LinkedIn](https://www.linkedin.com/in/iv%C3%A1n-miura-m%C3%A1rquez-92314843b)

© 2026 Iván Miura Márquez. Todos los derechos reservados.
