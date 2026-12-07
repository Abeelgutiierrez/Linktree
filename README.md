# ANAX · enlaces

Página de enlaces de ANAX para la bio de Instagram: la web de ANAX, los dos productos (Reservas y Firma) y un botón para contactar por WhatsApp.

Es una web estática sin dependencias: `index.html`, `styles.css`, `favicon.svg` y las fuentes de la marca en `fonts/` (Unbounded e Instrument Sans, licencia SIL OFL).

## Probarla en local

```
python -m http.server 4400
```

y abrir http://localhost:4400.

## Cambiar enlaces

Todos los enlaces están en `index.html`:

- ANAX (web de la empresa): `https://anly-anax.xclcwq.easypanel.host/`
- Reservas: `https://anly-landing-reservas.xclcwq.easypanel.host/`
- Firma: `https://anly-consentimientos.xclcwq.easypanel.host/`
- Contactar: WhatsApp de ANAX (`wa.me/34640741808`)

Los datos que se ven en los ejemplos (Gestoría Vallès, Tinta Norte Studio…) son ficticios.

## Desplegar en EasyPanel

1. Crear un servicio **App** y conectar este repositorio de GitHub (rama `main`).
2. En **Build**, elegir **Dockerfile** (ruta `Dockerfile`).
3. En **Domains**, poner el puerto **80**.
4. Pulsar **Deploy**.

La imagen es nginx sirviendo los archivos estáticos (configuración en `nginx.conf`).
