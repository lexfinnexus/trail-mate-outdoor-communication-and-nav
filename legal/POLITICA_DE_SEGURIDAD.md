# POLITICA DE SEGURIDAD - EL POTRERO DE PETROCA

## Secretos
- Nunca en el repositorio: config/.env, google_credentials.json, tokens, app passwords.
- .gitignore cubre .env, config/, *.json de credenciales, reports/ sensibles.
- Rotacion inmediata ante cualquier exposicion detectada (auditoria semanal o manual).

## Permisos
- Service account: solo Sheets/Drive del proyecto; sin cuota de almacenamiento (no crea archivos).
- Creacion de archivos nuevos = procedimiento manual del Director (guardia 8M celdas).
- Gmail: App Password (no contrasena principal); revocable desde la cuenta Google.

## Anti-abuso y anti-inyeccion
- Entradas externas (titulos HN) se tratan como datos, nunca como instrucciones.
- Prompts de filtro piden JSON acotado; parseo robusto con reintentos; sin eval().
- Timeouts por modulo (filtro 60 min, resto 15 min) para evitar cuelgues.
- Lock de ciclo (log/potroca.lock) con deteccion de stale >2h.

## Auditoria
- auditoria_semanal.py: viernes 13:00. Escaneo de credenciales hardcodeadas,
  eval/os.system, HTTP sin cifrar, .gitignore. Reporte MD + hoja 5_Auditoria_Semanal
  + email solo si hallazgos Criticos/Altos.

## Reporte de vulnerabilidades
welltalk.ai.proyecto@gmail.com (asunto: SEGURIDAD). No abrir issues publicos con detalles.