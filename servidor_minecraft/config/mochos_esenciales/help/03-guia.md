# Guía de Mochos Esenciales

## Pestañas

- **Inventario**: tu inventario de siempre.
- **Mapa**: el mapa de *Diorama*, si está instalado. Las pestañas siguen a la izquierda.
- **Jugadores**: quién está conectado. Busca, ordena por cercanía o por nombre y:
  - abre un **chat directo**,
  - pide **viajar** hasta un jugador (le llega como solicitud en el chat directo),
  - **invítalo** a uno de tus grupos.
- **Viajes**: los *warps* del servidor y tus lugares guardados. Haz clic para viajar.
- **Economía**: banco, tienda y tus ventas, junto a tu inventario.
- **Ayuda**: estas páginas.
- **Configuración**: quién te puede escribir o pedir viajes, sonidos del chat y más.

## Dinero: el ceitil

| Moneda | Valor |
|---|---:|
| Ceitil | 1 |
| Pila de ceitiles | 10 |
| Bolsa de ceitiles | 100 |

- Para **consignar**, suelta monedas en la ranura dorada del banco o escribe una cantidad.
- Al **retirar**, las monedas aparecen en tu inventario con el menor número de piezas.
- *Agrupar monedas* junta tus ceitiles sueltos en pilas y bolsas.
- En la mesa de trabajo puedes deshacer una pila (10 ceitiles) o una bolsa (10 pilas).

## Tienda

1. Ve a **Economía → Vender** y pon el objeto en la ranura dorada.
2. Elige cuántas unidades se entregan por compra y el precio.
3. Pulsa **Publicar venta**. En **Mis ventas** puedes reponer el inventario de cada venta, cambiar el precio o
   retirarla.

Las compras se pagan primero desde el banco y luego con el efectivo que lleves.

## Comandos rápidos

```
/home [nombre]      /sethome [nombre]     /delhome <nombre>
/warp <nombre>      /tpa <jugador>
/balance            /pay <jugador> <cantidad>
```

### Comandos de administración

Solo para admins, salvo los que el admin abra a todos en **Administración → Comandos** (cada uno con su precio y su
espera). Sobre otro jugador, siempre de admins.

```
/tps                 /near [radio]          /whois <jugador>
/feed [jugador]      /heal [jugador]        /repair [hand|all]
/fly [jugador]       /god [jugador]         /speed <1-10> [walk|fly]
/gm <modo>           /gmc /gms /gma /gmsp   /top
/vanish [jugador]    /invsee <jugador>      /enderchest [jugador]
/clearinv [jugador]  /nick <apodo|off>      /broadcast [title] <texto>
/sudo <jugador> </comando|texto>
```
