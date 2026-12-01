# Casa Filo — demo de reservas para barbería

Landing page responsive y flujo interactivo de reservas, en español, construido con HTML, CSS y JavaScript sin dependencias ni proceso de compilación.

## Sitio publicado

Versión actual: https://luismrg.github.io/reservas-barberia/

## Ejecutar

Abre `index.html` en un navegador o sirve la carpeta con cualquier servidor estático:

```bash
python3 -m http.server 8000
```

Luego visita `http://localhost:8000`.

## Incluye

- Página de barbería con servicios, equipo, horarios y flujo de reserva adaptable a móvil.
- Encabezado fijo con fondo transparente sobre la portada y fondo oscuro al desplazarse.
- Página `galeria.html` con seis cortes, filtros por influencias norteamericanas y latinas, y diseño responsive.
- Servicios con precios y duración; selección de barbero, fecha y cita.
- Horarios de martes a sábado, validación de cierre, citas guardadas en el navegador y comprobación de cruces para evitar solapamientos en esa misma copia local.
- Pantalla de confirmación con los detalles de la cita.

## Importante: alcance de esta entrega

Esto es un **prototipo de frontend**, no un sistema listo para producción. Las reservas se guardan en `localStorage` del navegador actual: no se comparten entre clientes ni dispositivos. Los cambios de citas solo permanecen en ese navegador. Para una versión real se necesitaría un backend/API, autenticación, persistencia compartida y confirmaciones o recordatorios por un canal confiable.
