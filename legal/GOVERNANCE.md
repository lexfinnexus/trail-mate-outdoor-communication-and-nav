# GOVERNANCE - EL POTRERO DE PETROCA (Welltalk AI)

## Identidad
- Proyecto: EL POTRERO DE PETROCA (motor generador de ideas con adaptacion regional argentina).
- Director / propietario: Humberto Patricio Castro.
- Contacto: welltalk.ai.proyecto@gmail.com
- Repositorio: https://github.com/lexfinnexus/potroca
- Jurisdiccion: San Martin, Mendoza, Argentina.

## Principio rector: Human-in-the-Loop (HITL)
La IA filtra relevancia y riesgo legal/seguridad. Las decisiones de negocio
(aprobar / considerar / descartar) son SIEMPRE humanas. Ningun agente autonomo
publica, despliega ni compromete recursos sin aprobacion humana registrada.

## Roles
- Humano (Director): decide APROBADO / CONSIDERADA / DESCARTADA; responsable legal.
- Orquestador (run_daily): secuencia scraper -> filtro -> email -> approver; lock anti-superposicion; guard 24h; rotacion preventiva.
- Filtro IA (social_engineering): pre-filtro de relevancia por lotes + 3 roles (usuario esceptico, legal AR, inversor). Descarta solo por no-proyecto o riesgo legal/seguridad claro.
- Auditoria semanal: escaneo de credenciales/permisos/patrones de riesgo; reporte en reports/ y hoja 5_Auditoria_Semanal.

## Trazabilidad
- Cada idea: ID SHA-256 estable (titulo - url).
- Hoja 0_IDs_Vistos: dedup global append-only.
- Hoja 0_Rotaciones: log de rotaciones (fecha, base, desde, hacia, filas, motivo).
- Hoja 4_Descartadas_Auditoria: todo descarte (IA o humano) con motivo y rol.
- reports/INFORME_<id>.md: informe legal por idea aprobada.

## Ciclo de reconsideracion
CONSIDERADA -> Reconsideracion -> reenvio diario hasta 5 intentos -> al 6to ciclo
descarte por omision, auditado. Sin respuesta nunca equivale a aprobacion.

## Cambios y versionado
Commits descriptivos (Conventional Commits: feat/fix/sec/docs/chore).
Toda modificacion de criterios de filtro o de umbrales de rotacion se documenta
en este archivo y en el diagrama de flujo.