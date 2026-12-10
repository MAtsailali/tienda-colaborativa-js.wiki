# 📚 Documentación Técnica: Sistema de Compras

Esta Wiki describe la arquitectura de clases y el flujo de ejecución del archivo `compras.js`.

---

## 1. Descripción de Clases

### 📦 Clase `Producto`
Representa cada artículo individual disponible en la tienda.
* **Propiedades:**
  * `nombre` *(string)*: Nombre descriptivo del artículo.
  * `precio` *(number)*: Coste unitario en euros.
  * `cantidad` *(number)*: Número de unidades seleccionadas.
* **Métodos:**
  * `calcularTotal()`: Multiplica `precio * cantidad` para obtener el importe subtotal de ese producto.

### 🛒 Clase `Carrito`
Gestiona la cesta temporal donde se acumulan los artículos antes de confirmar el pedido.
* **Propiedades:**
  * `productos` *(Array<Producto>)*: Lista de objetos `Producto` añadidos a la cesta.
* **Métodos:**
  * `agregarProducto(producto)`: Añade una nueva instancia de `Producto` al array.
  * `calcularTotalCarrito()`: Recorre los productos mediante `.reduce()` sumando el resultado de `calcularTotal()` de cada uno.
  * `vaciarCarrito()`: Reinicia el array `productos` dejándolo vacío (`[]`).

### 👤 Clase `Usuario`
Modela al cliente que realiza la compra e incorpora su propio carrito mediante composición.
* **Propiedades:**
  * `nombre` *(string)*: Nombre completo del cliente.
  * `correo` *(string)*: Dirección de email del cliente.
  * `carrito` *(Carrito)*: Instancia de la clase `Carrito` asignada automáticamente al crear el usuario.
* **Métodos:**
  * `agregarProductoAlCarrito(producto)`: Llama al método `agregarProducto` de su propio carrito.
  * `finalizarCompra()`: Calcula el total del carrito, imprime el mensaje de confirmación por consola y vacía el carrito del usuario.

---

## 2. Funcionamiento Final de `compras.js`

Al ejecutar `node compras.js`, el script realiza cuatro acciones secuenciales:

1. **Creación de productos:** Instancia dos artículos de prueba: `producto1` (*Laptop*, 1200€, 1 unidad) y `producto2` (*Mouse*, 20€, 2 unidades).
2. **Registro de usuario:** Crea el objeto `usuario` (*Juan*, `juan@example.com`), inicializando su carrito vacío.
3. **Añadido a la cesta:** Incorpora ambos productos al carrito de Juan mediante `agregarProductoAlCarrito()`.
4. **Cierre del pedido:** Ejecuta `finalizarCompra()`, que suma los importes (`1200 + 40 = 1240€`), muestra por consola `Usuario Juan ha realizado una compra por un total de 1240€` y deja el carrito vacío para futuras compras.