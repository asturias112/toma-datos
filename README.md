# SEPA - Toma de datos

Web app (PWA) para capturar datos post intervención en las tablets y móviles de los parques del SEPA, como apoyo para redactar después el parte de intervención.

- Intervención, fecha/hora y lugar (GPS automático + dirección aproximada si hay cobertura).
- Personas (nombre y apellidos, DNI/NIE con control de letra, ileso/herido/fallecido), vehículos (matrícula, marca y modelo, observaciones), otros y fotos.
- Funciona sin cobertura. Los datos y las fotos se guardan **solo en el dispositivo** (localStorage + IndexedDB) y se borran solos a los 30 días.
- Informe para consultar en pantalla mientras se hace el parte en GESEPA; se puede editar y borrar. No se comparte ni se imprime.

Uso: abrir https://asturias112.github.io/toma-datos/ en Chrome y «Añadir a pantalla de inicio».
