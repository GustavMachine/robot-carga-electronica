# Placa de control de un robot de carga agrícola

Placa diseñada en KiCad 10 para un robot que transporta jabas de arándanos. Lee el giro de las cuatro ruedas, el peso y los avisos de seguridad, y manda las órdenes a los controladores de los motores.

> **Estado: diseño.** La placa no está fabricada ni probada físicamente. El proyecto es de Gustavo Espinoza Herrera y se desarrolló con ayuda de IA. Se diseñó para una versión anterior del robot y todavía no está adaptada a la actual.

## Ver en el navegador

**[Abrir el PCB y el esquemático en KiCanvas](https://kicanvas.org/?repo=https://github.com/GustavMachine/robot-carga-electronica/tree/main/placa_control)**

El icono de carpeta cambia entre el PCB y las hojas del esquemático. Para ver los datos de una pieza en el esquemático, hacer doble clic sobre ella.

En PDF: [esquemático, 7 hojas](placa_control/Esquematico.pdf) · [PCB, cara superior](placa_control/PCB_cara_superior.pdf) · [PCB, cara inferior](placa_control/PCB_cara_inferior.pdf)

## La placa

60,5 × 57,5 mm, 2 capas. Usa un módulo BlackPill con microcontrolador STM32F411.

![Placa de control](placa_control/PCB_vista_3D.png)

En la vista 3D no aparecen los conectores, el fusible ni el módulo BlackPill, porque no tienen modelo 3D.

| Hoja | Contenido |
|---|---|
| 1 | Mapa general |
| 2 | Microcontrolador |
| 3 y 4 | Sensores de giro de las ruedas izquierdas y derechas |
| 5 | Motores y balanza |
| 6 | Avisos del sistema de seguridad |
| 7 | Energía y permiso de marcha |

## Abrir en KiCad

Abrir `placa_control/placa_control.kicad_pro` con KiCad 10. `Placa_control_3D.step` es el modelo 3D y se puede abrir en Autodesk Viewer.

El esquemático está redibujado en hojas para que se entienda. Tiene las mismas piezas y conexiones que el PCB, pero cambian los nombres internos de las conexiones, así que no conviene usarlo para actualizar el PCB.

## Revisión

- KiCad: 0 errores de reglas y 0 pistas sin conectar. Eso indica que se cumplen las reglas de diseño, **no que el circuito funcione**.
- Falta probar la placa con los sensores y controladores reales, y una revisión manual completa.
