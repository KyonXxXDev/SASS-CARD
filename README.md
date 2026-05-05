# Aprendiendo SASS

### Preguntas
1. ¿Por qué conviene separar estructura, archivo fuente y archivo compilado?
- El archivo fuente es como escribimos en .sass, .scss o .less y el archivo compilado es el .css que interpreta el navegador.
2. ¿Qué ventaja tiene trabajar con archivos ordenados y claramente nombrados?
- Contar con archivos ordenados y nombrados nos permiten poder encontrar más facilmente lo que necesitamos modificar. Algunas metodologías son: BEM, OOCSS, SMACSS, ITCSS, Atomic CSS, Utility-First CSS.
3. ¿Qué problema resuelve una variable en un proyecto web? 
- Una variable nos permite reutilizar valores en diferentes partes del código, así no nos vemos obligados a escribir el mismo valor en diferentes partes del código.
4. ¿Qué diferencia hay entre repetir un valor y reutilizarlo con una variable?
- Repetir un valor es escribir el mismo valor en diferentes partes del código, mientras que reutilizarlo con una variable es escribir el valor una vez y usarlo en diferentes partes del código.
5. ¿Qué ventaja tiene centralizar estos valores en variables? 
- Centralizar los valores en variables nos permiten modificar de forma más rápida y sencilla los valores que se repiten en diferentes partes del código. 
6. ¿Qué cambiaría si el proyecto creciera a varias tarjetas o componentes? 
- Ahora mismo el proyecto cuenta con una grilla responsiva que se adapta a diferentes tamaños de pantalla, y si creciera a varias tarjetas o componentes, sería más difícil de mantener sin variables y mixins.
7. ¿Qué ventaja tiene un mixin frente a repetir propiedades? 
- Un mixin nos permite reutilizar un conjunto de propiedades en diferentes partes del código, así no nos vemos obligados a escribir el mismo conjunto de propiedades en diferentes partes del código.
8. ¿En qué otros componentes podría reutilizarse este mixin? 
- Depende del mixin creado, porque podemos generar uno para sombras o efectos.
9. ¿Qué archivo interpreta el navegador? 
- El archivo CSS que se crea a partir del preprocesador.
10. ¿Por qué el flujo correcto es escribir → compilar → usar? 
- Primero ordenas tus estilos en .scss, luego los compilas a .css y finalmente el navegador interpreta el .css para mostrar los estilos en la página web. Esto es correcto porque el navegador no puede interpretar archivos .sass, .scss o .less.
11. ¿Qué evidencia confirma que se aplicó SASS en el proyecto? 
- El archivo .css que se crea a partir del preprocesador.
12. ¿Qué ventaja práctica observaste frente al uso de CSS plano? 
- El anidamiento de estilos, el uso de variable simplificado, ya que en CSS debes usar var(--primary) o similares, y el uso de mixins que nos permiten reutilizar conjuntos de propiedades.
13. ¿Por qué es importante mantener orden en un proyecto de estilos?
- Para poder mantener el orden y no tener problemas de legibilidad en el código.
14. ¿Qué diferencia existe entre cambiar la apariencia y mejorar la estructura del código? 
- Cambiar la apariencia es modificar los estilos de la página web, mientras que mejorar la estructura del código es modificar el código para que sea más fácil de mantener a medida que escala el proyecto.
15. ¿Qué ventaja tiene usar SASS cuando el sitio crece? 
- La ventaja principal es que el mantenimiento es mucho mas rapido y sencillo si se tiene bien estructurado el archivo , con variables por ejemplo , podriamos cambiar la paleta de colores del sitio web solo cambiando unas cuantas varibles
16. ¿Cómo se conecta esta práctica con el logro de la unidad?
- Aprendimos a usar el preprocesador SASS para organizar y estructurar el código de manera más eficiente, desde la instalación con Node.js hasta la implementación de variables, mixins y anidamiento de estilos.

## Captura del resultado final
![alt text](./assets/image.png)
## Expliación de las variables que se uso para el proyecto
```sass
$primary: color principal (azul), usado en header, bordes y efectos.
$secondary: color secundario (gris oscuro), usado en textos.
$space: espacio base (16px), aplicado en márgenes, padding y gaps.
$radius: radio de bordes (12px), para mantener consistencia en tarjetas e imágenes.
```
## Expliación de lo que se anido en el proyecto
```sass
body contiene header y main
main contiene .card
.card contiene .card__body
Y dentro de eso: header, footer, img, etc.
```
## Expliación del mixin usado en el proyecto
```sass
@mixin button-base
    display: inline-block;
    align-self: flex-end;
    padding: 10px 14px;
    border-radius: 8px;
    text-decoration: none;
    cursor: pointer;

.card__body__footer__link
    @include button-base;
    transition: all 0.3s ease;
    color: $secondary;
    border: 1px solid $primary;
    /* hover del link */
    &:hover
        background-color: $primary;
        color: white;
        box-shadow: 0px 0px 10px 6px $primary;
```
## Ventaja al usar SASS
- Código más limpio y organizado (gracias al nesting)
- Reutilización (variables y mixins)
- Mantenimiento más fácil (cambios globales rápidos)
- Menos repetición de CSS
- Escalabilidad para proyectos más grandes