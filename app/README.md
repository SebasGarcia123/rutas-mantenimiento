# Gestión de rutas de mantenimiento

Web estática (HTML + JS). No necesita servidor propio.

## Probar en local
Abrir `index.html` con un servidor estático (ej. `node ../tools/serve.js` y entrar a http://localhost:5173/app/index.html).
Sin configurar Supabase funciona en **modo local** (datos solo en ese navegador).

## Pasar a la nube (gratis)
1. Crear proyecto en https://supabase.com (plan Free).
2. SQL Editor → pegar y ejecutar `supabase-schema.sql`.
3. Authentication → Users → *Add user* (tu email y contraseña). Desactivar "Allow new users to sign up" en Authentication → Providers → Email.
4. Project Settings → API → copiar *Project URL* y *anon public key* en `config.js`.
5. Publicar la carpeta `app/` en un hosting estático gratuito (Cloudflare Pages, Netlify o GitHub Pages).

## Tablas
- `clientes`: datos del Excel.
- `historial`: mantenimientos realizados (se usan los últimos 3 por cliente).
- `mantenimientos`: pedidos del ciclo actual.
- "Cerrar ciclo" borra todos los pedidos del ciclo y todos los clientes, salvo los que quedaron con el mantenimiento pendiente: esos se conservan marcados como **Antiguos** (filtro propio y color violeta en el mapa). Del historial se borran los mantenimientos de hace más de 365 días (se conserva el último año para no perder el criterio Express/Profundo de los clientes que se repiten).
- Tipo de cliente (columna del Excel con Hielogic / Office / AQA; el resto se toma como AQA) y frecuencia, con ciclo de 3 meses: **Hielogic** Profundo en cada ciclo; **Office** Profundo cada 6 meses (si su último Profundo fue en el ciclo anterior no se genera pedido); **AQA** una visita por ciclo alternando Express y Profundo.
