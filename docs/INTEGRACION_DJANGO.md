# Compatibilidad con la integración Django/Angular

La identidad y las reglas del Plan se conservan en el dominio compartido. `sigd-sistema` puede montar ese dominio detrás de Django y servir el marco Angular sin mantener una segunda contraseña en el ORM. El acceso institucional usa las credenciales y sesiones de este proveedor cuando se configura `DB_PROVIDER=firebase`; no activa Firebase Authentication automáticamente.

El contrato `src/schema.json` conserva las mismas 58 colecciones lógicas y 90 referencias que PostgreSQL. No hay replicación automática entre proveedores. La integración coordinada y la nueva comprobación de proveedor real se ejecutaron con PostgreSQL 17; no se declara una nueva validación contra Firebase en la nube.

Se sincronizaron la generación de UUID v7 para registros nuevos, el filtrado de docentes por alcance de jefatura y los endpoints compartidos de periodos. Los identificadores existentes conservan su valor. Las reglas, los adaptadores y las pruebas de dominio permanecen disponibles; las reglas Firestore/Storage siguen cerradas al acceso directo desde clientes.

El Compose de `sigd-sistema` utiliza PostgreSQL. Para desarrollar con Firebase se arranca este dominio con sus variables de emulador o credenciales IAM y se configura `SIGD_DOMAIN_URL` en Django hacia dicho proceso. El almacenamiento técnico de Django continúa siendo SQL y no sustituye las colecciones canónicas.

Consultar los ADR-010 y ADR-011 en [sigd-sistema/docs/adr](https://github.com/Poxym/sigd-sistema/tree/main/docs/adr) y el diagrama [E-R integrado](https://github.com/Poxym/sigd-sistema/blob/main/modelo/integracion/SIGD_ER_INTEGRADO.pdf).
