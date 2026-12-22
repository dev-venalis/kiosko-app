# KIOSKO.API

API y publicación integrada del kiosco. `KIOSKO.WEB` se compila durante
`dotnet publish` y queda servido por el mismo proceso ASP.NET Core.

## Configuración

No se versiona la configuración real. Copia `appsettings.example.json` como
referencia y configura los valores mediante User Secrets o variables de
entorno:

- `ConnectionStrings__KioskoDb`: SQLite persistente del catálogo y órdenes.
- `ConnectionStrings__DefaultConnection`: SQL Server del POS.
- Las imágenes se gestionan dentro de la publicación del frontend, en
  `wwwroot/public`; el backend obtiene esta ruta desde `IWebHostEnvironment.WebRootPath`.
- `Jwt__Key`: clave de al menos 32 bytes.
- `Jwt__Issuer`: emisor/audience del token.
- `AllowedOriginsList__0`, `AllowedOriginsList__1`, etc.: orígenes permitidos
  cuando el frontend se sirve separado durante desarrollo.
- `Server__Host`, `Server__Port` y `Server__Scheme`: URL de escucha.
- `Payments__Enabled`: interruptor global de pagos; es `false` por defecto.
- `Payments__Banorte__IpAddress`, `Payments__Banorte__Port`,
  `Payments__Banorte__User` y `Payments__Banorte__Password`: configuración
  necesaria únicamente cuando `Payments__Enabled=true`.

En producción, conserva `wwwroot/public` al reemplazar la publicación y otorga
permisos de escritura al pool de IIS. La base SQLite puede mantenerse en
`data/totem.db` según la configuración del ambiente.

La cadena de conexión del POS puede establecerse con la configuración inicial y
actualizarse con `POST /api/settings/login`. Este endpoint recibe
`{ "username": "<nombre de base>", "password": "<contraseña SQL>" }`, prueba la
conexión usando el servidor y usuario actuales, y guarda la nueva
`ConnectionStrings:DefaultConnection` en `appsettings.json` únicamente si la
conexión es válida. El archivo debe ser escribible por el proceso de KIOSKO y
no debe versionarse.

## Creación de órdenes

`POST /api/ordenes` requiere la cabecera `X-Idempotency-Key`. El cuerpo público
solo contiene `items`; la fecha, el consecutivo, el ID local y los totales se
generan o validan en el servidor a partir del catálogo activo. Un reintento con
la misma clave devuelve la orden existente sin volver a insertarla en el POS.

Cuando `Payments__Enabled=false`, el checkout conserva el flujo anterior y no
muestra la pantalla de pago con tarjeta.

Cuando `Payments__Enabled=true`, la respuesta incluye `paymentEnabled=true` y
el cliente puede elegir tarjeta. El frontend dirige a `/pago` y esa pantalla
solicita `POST /api/ordenes/{id}/pago`. Una aprobación actualiza el pedido del
POS como pago con tarjeta. Un rechazo o error técnico conserva la orden como no
pagada y permite continuar mostrando un aviso. Un resultado incierto no se
reintenta automáticamente para evitar un doble cobro.

## Desarrollo

```powershell
dotnet run --project KIOSKO.API
```

Para el frontend separado, ejecuta `pnpm install --frozen-lockfile` y
`pnpm dev` desde `KIOSKO.WEB`; el proxy de Vite redirige `/api` y `/public` al
puerto configurado en `VITE_DEV_API_TARGET`.

## Publicación

```powershell
dotnet publish KIOSKO.API\KIOSKO.API.csproj -c Release
```

La publicación incluye `banorte-worker/PAYMENT.Banorte.exe` y `PINPAD.TPV`
para la terminal x86. El worker se usa únicamente cuando
`Payments__Enabled=true`.

El publish incluye `wwwroot/index.html`, los assets compilados y una única copia
de `KIOSKO.WEB/public`. Las imágenes de catálogo se generan en
`wwwroot/public`; no se debe crear otra carpeta `public` junto al publish.
El frontend conserva sus rutas actuales: categorías en `/categorias/...` y
productos/toppings en `/public/...`.
