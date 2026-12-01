# Manual de Rendiciones

Manual de uso de **Rendición de Gastos** de FACi (Inelcom). Una sola página HTML, sin
dependencias ni compilación: se abre haciendo doble clic en `manual.html`.

El lector elige su perfil en la portada y desde ahí solo ve su propio recorrido, de cero a fin.

## Los cuatro recorridos

| Perfil | Qué cubre |
| ---------- | ------------------------------------------------------------------- |
| Rendidor | Crear la rendición del mes, cargar gastos, enviarla, corregir rechazos |
| Jefatura | Aprobar gasto por gasto, ver quién no ha enviado, pedir presupuesto |
| Tesorería | Cerrar rendiciones, resolver y asignar presupuesto |
| Auditoría | Revisar lo que tesorería gestionó y objetarlo |

Hay un quinto capítulo, **Mantención**, que no es para los lectores: explica cómo reemplazar
las capturas y lleva el inventario de cuáles son reales y cuáles siguen siendo del prototipo.
No tiene enlace desde la portada; se abre en `manual.html#mantencion`.

## Cómo reemplazar una captura

Toma la captura, **nómbrala igual que la anterior** y déjala en `img/` encima. No hay que tocar
el HTML: el marco se adapta solo a la proporción de la imagen nueva.

Las que empiezan con una letra ya salen del sistema real:

- `r*` — rendidor y jefatura
- `t*` — tesorería
- `a*` — auditoría

Las que empiezan con número vienen del prototipo de diseño y están por reemplazar. El
inventario del capítulo de Mantención dice cuál es cuál y en qué recorrido aparece cada una.

### Si un realce queda corrido

Los círculos y cursores que señalan dónde presionar se posicionan con coordenadas relativas
(`--x` y `--y`, de 0 a 1), así que sobreviven al cambio de imagen salvo que el recorte sea muy
distinto.

Para corregir uno: presiona **A** sobre el manual abierto y haz clic en el punto correcto de la
captura. Te copia las coordenadas al portapapeles para pegarlas en el `style` de ese
`<span class="hot">`.

## Estructura

```
manual.html     Todo: tokens, estilos, contenido y scripts
img/            Capturas del sistema
img/figma/      Ilustraciones e íconos exportados del diseño
```

El HTML lleva adentro los tokens del **Design System Inelcom** con los nombres del Figma. Los
colores, tipografías y espaciados salen siempre de ahí, nunca de valores sueltos.

## Pendiente

Quedan cinco capturas del prototipo por reemplazar: las cuatro de jefatura y la fila desplegada
que usa tesorería.
