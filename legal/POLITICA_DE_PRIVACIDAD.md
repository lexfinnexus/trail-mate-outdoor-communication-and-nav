# POLITICA DE PRIVACIDAD - EL POTRERO DE PETROCA

## Que datos tratamos
- Ideas publicas de HackerNews (titulo, URL, puntos, fecha). Datos de fuente publica.
- Identificadores SHA-256 derivados de titulo+URL (no son datos personales).
- Correos de notificacion enviados a la cuenta del Director (welltalk.ai.proyecto@gmail.com).
- NO recopilamos datos personales de terceros ni de usuarios finales.

## Base legal (Argentina)
- Ley 25.326 (Proteccion de Datos Personales): al no tratar datos personales de
  terceros, el sistema queda fuera del ambito de registro de bases de datos
  personales; si en el futuro se incorporaran, se registrara ante la AAIP y se
  solicitara consentimiento libre, expreso e informado.
- Ley 25.506 (Firma Digital): los informes y auditorias se integran con hash
  SHA-256 para integridad; la firma digital se aplicara cuando el tramite lo requiera.
- Ley 24.240 (Defensa del Consumidor): aplicable si el proyecto se comercializa;
  las ideas aprobadas deberan cumplir informacion clara y veraz al consumidor.
- Ley 11.723 (Propiedad Intelectual): el codigo y los informes son obra del
  Director; se registrara ante la DNDA. Las ideas de terceros se usan como
  insumo de analisis, no se copian codigo ni contenido protegido.

## Retencion y seguridad
- Sheets: rotacion por umbral (5000 filas/pestaña) con archivo historico; dedup global.
- Credenciales en config/.env y google_credentials.json, excluidos de Git (.gitignore).
- Service account con permisos minimos (Sheets/Drive del proyecto).
- Auditoria semanal de credenciales y patrones de riesgo.

## Derechos y contacto
Consultas, rectificacion o supresion: welltalk.ai.proyecto@gmail.com.
Autoridad de aplicacion: AAIP (Argentina).