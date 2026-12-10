# Formato de las páginas

Las páginas de ayuda se escriben en **Markdown**. Esta página muestra todo lo que se puede usar.

## Texto

Texto normal, **negrita**, *cursiva*, ***negrita y cursiva***, ~~tachado~~ y `código`.
Un salto de línea forzado se hace terminando la línea con dos espacios  
o con una barra invertida.\
Así.

## Títulos

# Título 1
## Título 2
### Título 3
#### Título 4

## Listas

- Elemento
- Otro elemento
  - Elemento anidado
  - Otro anidado
- [x] Tarea hecha
- [ ] Tarea pendiente

1. Primero
2. Segundo
3. Tercero

## Citas

> Una cita puede tener **formato** y
> ocupar varias líneas.

## Código

```java
public static void main(String[] args) {
    System.out.println("Hola, servidor");
}
```

## Enlaces e imágenes

Enlace con texto: [NeoForged](https://neoforged.net) · enlace directo: <https://www.minecraft.net>

Las imágenes se cargan desde una URL (PNG, JPG o GIF) o desde la carpeta `imagenes` de la ayuda del servidor
(`![Mi foto](imagenes/mi-foto.png)`): el botón **Insertar…** del editor sube imágenes desde tu PC a esa carpeta.
Una imagen también puede ser un enlace:

[![Paisaje de ejemplo (JPG)](https://picsum.photos/id/1018/400/250.jpg)](https://picsum.photos)

Para que una imagen no quede tan grande, pon su ancho entre llaves justo después: `{width=120}` en píxeles
de la pantalla o `{width=50%}` en porcentaje del ancho de la página. El alto se ajusta solo.

`![Mochos Studio](https://…/MochosStudio-Positivo.png){width=120}`

![Mochos Studio](https://mochos.xyz/images/mochos_studio/MochosStudio-Positivo.png){width=120}

## Tablas

| Izquierda | Centro | Derecha |
|:----------|:------:|--------:|
| a | b | c |
| texto más largo | `código` | **1.000** |

---

Línea horizontal arriba.

## Objetos, criaturas y recetas

Una línea entre llaves dobles muestra cosas del juego. Lo más fácil es usar el botón **Insertar…** del editor, que
las escribe por ti con una vista previa; también se pueden escribir a mano. Si el objeto es de Minecraft no hace
falta poner `minecraft:`.

`{{objeto diamond emerald*5 golden_apple tamaño=24}}`

{{objeto diamond emerald*5 golden_apple tamaño=24}}

`{{objeto iron_pickaxe bread*3 nombres=si}}` muestra la lista con sus nombres:

{{objeto iron_pickaxe bread*3 nombres=si}}

Una criatura gira sola; arrástrala con el ratón para girarla tú. `jugador` muestra a quien lee la página.

`{{entidad fox texto="Un zorro"}}`

{{entidad fox texto="Un zorro"}}

Las recetas reales del servidor (también las de datapacks y otros mods). Si hay varias, se turnan; un clic pasa a
la siguiente. `tipo=` filtra: mesa, horno, alto_horno, ahumador, fogata, cortapiedras o herreria.

`{{receta piston}}`

{{receta piston}}

`{{receta iron_ingot tipo=horno}}`

{{receta iron_ingot tipo=horno}}

Una mesa o un horno dibujados a mano, aunque la receta no exista: filas separadas por `/`, `_` es un hueco y el
resultado va detrás de `=`. Varias opciones de un hueco se separan con `|` y `#etiqueta` usa una etiqueta de objetos.

`{{mesa #planks #planks / stick stick = crafting_table}}`

{{mesa #planks #planks / stick stick = crafting_table}}

`{{horno potato = baked_potato combustible=oak_log|coal}}`

{{horno potato = baked_potato combustible=oak_log|coal}}

## Categorías

Las páginas se pueden agrupar en **categorías** desplegables: cada carpeta dentro de
`config/mochos_esenciales/help/` es una categoría (puede tener otras dentro). El número al principio del nombre
ordena (`02-servidor/01-reglas.md`) y un `_categoria.md` con un título (`# Mi categoría`) le da nombre. Desde el
juego, los administradores crean, renombran, ordenan y borran categorías y mueven páginas entre ellas.
