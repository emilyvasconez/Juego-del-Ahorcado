# Inicio del Desarrollo de Software: Juego del Ahorcado

Proyecto de la asignatura **Lógica de programación**.

- **Autora:** Emily Vásconez
- **Institución:** Universidad Internacional del Ecuador (UIDE)
- **Lenguaje:** Python 3 (consola)
- **Objetivo:** desarrollar el juego del ahorcado a partir de los diagramas de diseño elaborados previamente (casos de uso, diagrama de flujo y arquitectura en capas).

[![Abrir en GitHub Codespaces](https://github.com/codespaces/badge.svg)](https://codespaces.new/emilyvasconez/Inicio-del-Desarrollo-de-Software)

> Haz clic en el botón para abrir el proyecto en el navegador y jugar sin instalar nada: cuando cargue, escribe en la terminal `python src/ahorcado.py`.

## Funcionalidades

- Iniciar una partida nueva (RF1) y elegir al azar una palabra secreta de un banco de palabras (RF2).
- Ingresar una letra por turno (RF3) y validar que sea una letra no repetida (RF4).
- Mostrar el progreso de la palabra y las letras usadas (RF5).
- Mostrar el dibujo del ahorcado según los errores (RF6).
- Determinar si el jugador ganó o perdió (RF7).
- Reiniciar la partida o salir del juego (RF8).

## Estructura del repositorio

```
├── .devcontainer/
│   └── devcontainer.json
├── README.md
├── diagramas/
│   ├── figura1_casos_de_uso.png
│   ├── figura2_diagrama_de_flujo.png
│   └── figura3_arquitectura_en_capas.png
└── src/
    ├── ahorcado.py
    └── palabras.txt
```

## Diagramas

| Diagrama | Archivo |
| --- | --- |
| Casos de uso | [figura1_casos_de_uso.png](diagramas/figura1_casos_de_uso.png) |
| Diagrama de flujo de un turno | [figura2_diagrama_de_flujo.png](diagramas/figura2_diagrama_de_flujo.png) |
| Arquitectura en capas | [figura3_arquitectura_en_capas.png](diagramas/figura3_arquitectura_en_capas.png) |

![Diagrama de flujo de un turno](diagramas/figura2_diagrama_de_flujo.png)

## Entorno de desarrollo

- Lenguaje: Python 3.8 o superior
- Editor: Visual Studio Code
- Control de versiones: Git y GitHub
- Librerías externas: ninguna (solo módulos estándar: `random`, `os`, `unicodedata`)

## Cómo ejecutar

**Opción 1: en el navegador (GitHub Codespaces).** Pulsa el botón "Open in GitHub Codespaces" de arriba, espera a que cargue y en la terminal escribe:

```bash
python src/ahorcado.py
```

**Opción 2: en tu computadora.** Con Python instalado:

```bash
cd src
python ahorcado.py
```

**Opción 3: en Visual Studio Code.** Abre `src/ahorcado.py` y pulsa el botón de "Run Python File" (triángulo arriba a la derecha).

El archivo `palabras.txt` debe estar en la misma carpeta que `ahorcado.py`. Para agregar palabras, escribe una por línea (sin tildes).

## Estado del avance

- [x] Repositorio configurado en GitHub
- [x] Diagramas cargados en el repositorio
- [x] Entorno de desarrollo preparado
- [x] Código del juego completo (turnos con validación, victoria y derrota, reinicio)
- [ ] Mejoras futuras: niveles de dificultad y categorías de palabras
