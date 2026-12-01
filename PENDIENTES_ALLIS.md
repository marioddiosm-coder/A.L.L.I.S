# Pendientes de ALLIS (extraídos de la conversación del 01/12/2026)

Cambios que el Jefe pidió a ALLIS y que ALLIS no pudo aplicar por sus limitaciones actuales.

## Quitar limitaciones / habilitar

1. **Generar documentos Word (.docx)**
   - Problema: el entorno de Python de ALLIS bloqueó `python-docx`; tuvo que entregar un `.txt`
     (`/Users/administrador/.hermes/cache/scratch/resumen_clase.txt`).
   - Hacer: permitir instalar y usar `python-docx` (y dependencias) en el entorno de ALLIS.

2. **Escritura en el archivo de notas para Claude**
   - Problema: "Ares" protege esa ruta y ALLIS no puede añadir peticiones al archivo.
   - Hacer: dar a ALLIS permiso de escritura (al menos para añadir) en ese archivo, o en uno dedicado a pendientes.

3. **Permisos permanentes para consultas y comprobaciones rutinarias**
   - Que ALLIS no tenga que pedir permiso cada vez para cosas como consultar la hora del sistema.

## Nuevas capacidades

4. **Modo escucha permanente**, activado solo con autorización explícita del Jefe.
5. **Autorización por voz**: que ALLIS pueda recibir autorizaciones habladas.

## Normas de comportamiento

6. **Comprobar siempre la hora actual** antes de responder a cualquier referencia temporal
   ("hace X tiempo", "dentro de X", "a las HH:MM", pasado/futuro). Hacerlo en silencio, sin anunciarlo.
   - Motivo: ALLIS respondió "si ahora son las 4:50..." sin mirar el reloj, cuando eran las 17:03–17:05.
   - Depende del punto 3: necesita acceso al reloj del sistema sin pedir permiso.

## Recordatorio para el Jefe

- ALLIS tenía que recordarte que le quitaras estas limitaciones (puntos 1–3). Este archivo es ese recordatorio.
- ALLIS dijo que "lo tenía en memoria permanente", pero como no pudo escribir en el archivo, conviene comprobar que esas notas existan de verdad en su memoria.
