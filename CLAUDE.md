# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Proyecto

Juego de Asteroids para la web en un único archivo autónomo, sin dependencias. Canvas de 800 × 600 px. JavaScript vanilla sobre la API de Canvas; no hay paso de compilación, ni gestor de paquetes, ni tests, ni linter.

## Cómo ejecutar

Abrir `index.html` directamente en cualquier navegador (doble clic, o arrastrar a una pestaña). No requiere servidor HTTP ni conexión a internet.

Controles:
- Flechas / WASD: rotar nave
- Arriba / W: propulsor
- Espacio: disparar
- Enter: iniciar / reiniciar

## Arquitectura (una sola fuente)

Todo el juego vive en `/home/fran/Escritorio/devtalles/index.html` dentro de un IIFE que ejecuta `loop()` (requestAnimationFrame) alternando `update()` → `draw()`.

- **Estado global:** `state` es una máquina de tres estados (`STATE_MENU = 0`, `STATE_PLAY = 1`, `STATE_OVER = 2`). `update()` y `draw()` ramifican según `state`.
- **Entidades (patrón prototipo):** `Ship`, `Bullet`, `Asteroid`, `PowerUp`, `Particle`. Cada una tiene `update()` y `draw()`. Se gestionan en arrays (`bullets`, `asteroids`, `particles`, `powerUps`) que se recorren hacia atrás para borrar elementos seguros durante la iteración.
- **Colisiones:** `collideCircle(a, b)` (distancia < suma de radios) usado para nave–asteroide, bala–asteroide y nave–power-up.
- **Pantalla envolvente:** `wrapPoint(p, r)` hace que cualquier entidad que salga por un borde reaparezca por el lado opuesto.
- **Constantes de juego:** al inicio del script (`FRICTION`, `ROT_SPEED`, `ACCEL`, `BULLET_SPEED`, `BULLET_LIFE`, `SHOOT_COOLDOWN`, etc.). Ajustar aquí para cambiar sensación de juego.
- **Puntuación y vidas:** `score`, `high`, `lives` reflejados en el HUD (`#score`, `#lives`, `#high`). `addScore(p)` actualiza ambos.
- **Power-up:** al tocar la nave, `ship.powerUp = 1800` frames (≈30 s a 60 fps) y `Ship.shoot()` dispara 3 balas en abanico (`angle ± 0.35`). Al expirar, vuelve a disparo normal. Aparece aleatoriamente en bordes cada 900–1500 frames si no hay ninguno activo.
- **Asteroides:** nivel 3 (grande, cian), 2 (mediana, magenta), 1 (pequeña, amarillo). Al ser destruidos, el nivel >1 se divide en dos del nivel inferior y otorgan puntos (20/50/100).

## Edición segura

- Modificar colores, tamaños y ritmos editando las constantes del encabezado del script y los `strokeStyle`/`ctx.strokeStyle` de cada entidad.
- Al añadir un nuevo tipo de entidad, registrarlo en los arrays globales, en `resetGame()` (limpieza), en `update()` (bucle de actualización y colisiones) y en `draw()`.
- No hay build, lint ni tests que ejecutar; validar abriendo `index.html` en el navegador y comprobando que no haya errores en la consola de desarrollador.
