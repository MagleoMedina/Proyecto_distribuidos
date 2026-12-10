# Simulador de puente de una vía

Simulación del tráfico en un puente de una sola vía con una arquitectura distribuida: un servidor central coordina el acceso y varios clientes (vehículos) esperan su turno. Incluye una interfaz gráfica para ver el estado del puente, las colas y las estadísticas en tiempo real.

## Componentes

| Archivo | Rol |
| --- | --- |
| `servidor.py` | Gestiona el acceso al puente, las colas de espera y el estado que consultan los clientes |
| `interfaz.py` | Visualización en Pygame, alta y edición de vehículos, estadísticas y logs |
| `main.py` | Lanza y supervisa los procesos del servidor y la interfaz |
| `menu.py` | Menú principal para iniciar y cerrar la simulación |

## Stack

- Python 3.8+
- Pygame (visualización)
- CustomTkinter (menú)
- Pillow (imágenes del menú)

## Estructura

```
main.py          # SimulacionManager: arranca servidor + interfaz
servidor.py      # lógica del puente y colas
interfaz.py      # render y panel de control
menu.py          # menú de inicio
assets/          # imágenes del menú
requirements.txt
```

## Instalación

```bash
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
```

## Ejecución

```bash
python main.py
```

El proceso abre el servidor, espera dos segundos y lanza la interfaz. Al cerrar la ventana se terminan ambos procesos.

## Notas

- La carpeta `assets/` debe existir con las imágenes del menú; sin ellas el menú no se dibuja.
- Solo se pueden modificar los parámetros de velocidad y descanso de los vehículos.
- Los vehículos no se superponen al panel lateral.
- Proyecto de la materia Sistemas Distribuidos; trabajo en equipo con Franmari García.
