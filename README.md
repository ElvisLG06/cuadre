# Cuadre

App para iPhone para llevar tus **ingresos, gastos, deudas, metas y transferencias**, y compartir deudas con tus contactos.

Es una página web que se instala en la pantalla de inicio (PWA). Funciona sin internet una vez instalada.

## Qué hace

- **Ganancia / Pérdida**: ingresos − gastos − transferencias, con barras por mes.
- **Movimientos**:
  - historial por día, con filtros y buscador;
  - se pueden editar y eliminar, con opción de deshacer;
  - descripción opcional en cada ingreso o gasto.
- **Tipos de pago**: Efectivo, Débito, Crédito y los que agregues. Incluye «Crédito de …» para gastos pagados con la tarjeta de la persona a la que le transfieres.
- **Transferencias**: lo que le envías a una persona, con comisión, y el saldo neto frente a lo gastado con su tarjeta.
- **Deudas** («Debo» y «Me deben»):
  - abonos, «Ya pagué», corregir monto e historial completo;
  - las deudas con la misma persona se suman, y las de sentido contrario se descuentan.
- **Metas**: tu ganancia las va llenando por prioridad. Al completar una, «Ya lo compré» registra el gasto.
- **Estadísticas**: gastos e ingresos por categoría, sueldos y presupuestos mensuales.
- **Datos**: respaldo completo (exportar e importar) y exportación a Excel.
- **Cuenta y deudas compartidas**:
  - inicio de sesión con Google o correo;
  - contactos por código, con apodos;
  - deudas que el otro acepta o rechaza;
  - abonos y cambios confirmados por los dos.
- **Notificaciones** en el iPhone cuando alguien te envía o responde una deuda, aunque la app esté cerrada.
- **Modo oscuro**, guía integrada y actualización obligatoria cuando hay una versión nueva.

## Privacidad: qué se guarda y dónde

- **Solo en tu iPhone**, en la memoria de la app: tus movimientos, deudas, metas, categorías y presupuestos. Nadie más los ve.
- **En Firebase**, solo si inicias sesión:
  - tu nombre y tu código;
  - tus contactos;
  - las deudas compartidas y sus solicitudes (aceptar, abonos, cambios);
  - la dirección de notificaciones de tu iPhone.
- **En Cloudflare**: un pequeño servicio que solo reenvía las notificaciones. No guarda nada.

Este repositorio solo contiene la app vacía, sin datos de nadie.

## Instalar en iPhone

1. Abrir **https://elvislg06.github.io/cuadre/** en **Safari**.
2. Tocar **Compartir → «Añadir a pantalla de inicio»**.
3. Abrir Cuadre siempre desde el ícono. Las notificaciones solo funcionan así, con iOS 16.4 o más nuevo.

## Versiones y app de prueba

- **Principal:** https://elvislg06.github.io/cuadre/
- **Prueba:** https://elvislg06.github.io/cuadre/prueba/
  - Tiene datos separados.
  - Ahí se prueba cada cambio antes de pasarlo a la principal.
- Los cambios se hacen en la rama `mejoras`. La carpeta `prueba/` de `main` se genera desde ahí.
- Para publicar, se cambia `VERSION` en `sw.js` y el número de versión que se muestra en **Datos**.
  - Al abrir la app, los iPhones ven la pantalla «Nueva versión disponible» y deben actualizar para seguir.

## Archivos

- `index.html`: toda la app (pantallas, estilos y lógica).
- `sw.js`: guarda la app en el iPhone para usarla sin internet, y recibe las notificaciones.
- `fb.js`: Firebase empaquetado, para cuentas y deudas compartidas.
- `manifest.json`, íconos y `splash/`: instalación en la pantalla de inicio.
