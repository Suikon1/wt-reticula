# Retícula para War Thunder

Convierte imágenes PNG, JPG, WebP y SVG en miras `.blk` para vehículos terrestres. Ajusta el dibujo sobre una retícula, revisa la escala y exporta el archivo desde el navegador. Todo el procesamiento ocurre en tu equipo.

**[Descargar el editor](https://github.com/Suikon1/wt-reticula/archive/refs/heads/main.zip)** · [Guía oficial de miras](https://wiki.warthunder.com/cdk/creation_sight)

![Editor con una cruz graduada y el ejemplo geométrico en modo Relleno](docs/editor.png)

## Primera mira

1. Descomprime el ZIP y abre `index.html` en Chrome o Edge. Funciona sin conexión y sin instalar dependencias.
2. Arrastra una imagen al editor, pégala con **Ctrl + V** o usa **Cargar imagen**.
3. Elige un modo de conversión. Alterna entre **Original** y **Vista previa** para comprobar qué detalles se conservan.
4. Selecciona la **Retícula base** y los **Vehículos** que podrán usarla. Arrastra el dibujo hasta la posición deseada.
5. Pulsa **Exportar .blk** para descargar la mira completa. Si ya tienes una mira y quieres conservar sus escalas, **Copiar bloque** copia solo el dibujo.

## Elegir el modo de conversión

| Modo | Úsalo para | Ajuste recomendado |
| --- | --- | --- |
| **Trazo** | Ilustraciones con sombras o fondos complejos | Baja la sensibilidad y el grosor si se rellenan áreas oscuras. |
| **Relleno** | Logos y siluetas | Ajusta el umbral o activa **Usar solo transparencia** si la imagen ya está recortada. |
| **Contorno** | Bordes exteriores e interiores | Ajusta el umbral hasta separar la figura del fondo. |

Para un dibujo claro sobre fondo oscuro, prueba **Invertir tonos**. Si el archivo pesa demasiado, reduce **Detalle** y revisa el contador de elementos bajo la vista previa.

## Controles

| Acción | Resultado |
| --- | --- |
| Arrastrar con el botón izquierdo | Mueve el dibujo dentro de la mira. |
| Arrastrar con la rueda presionada | Desplaza la vista sin cambiar la posición exportada. |
| Girar la rueda | Acerca o aleja la vista alrededor del cursor. |
| **Encuadrar** | Centra el marco en el lienzo. |
| **Ajustar imagen al marco** | Centra y redimensiona el dibujo respetando sus proporciones y el margen. |
| **Ver código** | Muestra la configuración de la retícula y el filtro de vehículos. |

## Instalar en War Thunder

En Windows, guarda la mira exportada en la carpeta de tu cuenta. Sustituye `<ID>` por tu identificador de jugador.

```text
%USERPROFILE%\Documents\My Games\WarThunder\Saves\<ID>\production\UserSights\all_tanks\
```

Crea las carpetas que falten. En el juego, abre la configuración de la mira para vehículos terrestres, selecciona tu retícula y compruébala en una prueba de conducción.

## Si el dibujo se corta

El marco es una estimación. El campo visible depende de la óptica y del zoom en juego. **4× estimado** es un punto de partida. El zoom de la rueda solo cambia la vista del editor.

1. Toma una captura de pantalla completa con el mayor aumento que vayas a usar y una escala horizontal numerada.
2. En **Calibrar**, ingresa el ancho y el alto de la captura, el valor de una marca y su distancia horizontal al centro en píxeles. Por ejemplo, si la marca 32 está a 256 píxeles del centro, ingresa 32 y 256.
3. Pulsa **Aplicar medición**. Conserva **1×** porque la medición ya incluye el aumento de la óptica.
4. Activa **Mantener dentro** y deja un margen para los bordes. Revisa el resultado en el juego antes de usarlo en otros vehículos.

Si tu retícula no tiene marcas numeradas, puedes descargar una regla desde **Calibrar**. El color verde, las guías y el marco pertenecen a la vista previa. War Thunder calcula la escala balística según la munición.
