# Portes 3.500 — Android PWA (V1)

Aplicación web progresiva instalable en Android. Incluye:
- Registro y edición de ofertas.
- Favoritos y seguimiento.
- Filtros por tipo y búsqueda.
- Rutas que abren Google Maps.
- Calculadora de margen estimado.
- Importación/exportación JSON.
- Almacenamiento local en el dispositivo y caché básica offline.

## Instalar en Android
1. Publica el contenido de esta carpeta en un alojamiento HTTPS (por ejemplo, GitHub Pages o Netlify).
2. Abre la dirección HTTPS en Chrome para Android.
3. Menú ⋮ → "Instalar aplicación" o "Añadir a pantalla de inicio".

## Importación de ofertas
En Ofertas → Importar oportunidades, selecciona un JSON con un array de ofertas o un objeto `{ "offers": [...] }`.
Campos admitidos: `company`, `origin`, `destination`, `price`, `km`, `pallets`, `weight`, `kind`, `date`, `status`, `url`, `notes`.
`kind` puede ser `regular` o `single`.

## Límites importantes
- Esta versión no está conectada automáticamente al agente de búsqueda de ChatGPT.
- No recoge ofertas de plataformas privadas ni requiere credenciales.
- No envía mensajes, llamadas, presupuestos ni acepta cargas.
- Los datos se guardan en el almacenamiento local del navegador/dispositivo. Exporta una copia periódicamente.
- Las distancias introducidas son estimaciones; Google Maps abre la ruta para comprobarlas.
- Verifica la carga útil real del vehículo en la ficha técnica: MMA no es carga útil.
