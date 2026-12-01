---
titulo: Sesión de conexiones con Newcon y Salesforce
fecha: 2026-11-26
origen: Sesión técnica del 26/11
proxima: Martes 01/12 · 10:00
proxima_tema: Armado del reporte programado de Salesforce
---

Se definió cómo se descargan los datos cada noche. Newcon se mantiene como fuente, con descarga automática, y Salesforce entrega un reporte programado diario por mail. La descarga corre todos los días de madrugada, con una corrida extra los días de acto, y avisa por mail si falla. Se definió la cartera activa: todo lo que no está rescindido ni cancelado, incluidos los morosos, en tres segmentos (ahorristas, adjudicados y prendarios). Los datos de contacto se actualizan una vez por mes desde Newcon. Las credenciales se guardan cifradas y nunca en código ni en correos.

## Pendientes cerrados de la reunión anterior

| Pendiente | Responsable | Conclusión | Estado |
|---|---|---|---|
| Consultar si Newcon tiene API o tabla exportable | The eLabs | Newcon no tiene API: se mantiene como fuente con descarga automática y Salesforce entrega un reporte programado | Hecho |
| Definir la cartera activa de arranque | Senna | Todo lo no rescindido ni cancelado, incluidos los morosos, en tres segmentos | Hecho |
| Definir de dónde salen los datos de contacto | Guido | Newcon, entrando por grupo y orden, con refresco mensual | Hecho |
| Reunión corta para revisar conexiones y bases | Todos | Realizada en esta sesión | Hecho |
| Enviar la minuta de la reunión del 19/11 | The eLabs | Enviada por correo y cargada en la web | Hecho |

## The eLabs

| Compromiso | Responsable | Para cuándo | Estado |
|---|---|---|---|
| Armar con Luis el reporte programado de Salesforce | The eLabs y Luis | Martes 01/12, 10:00 | Pendiente |
| Recalcular el porcentaje de débito automático con la cartera activa | The eLabs | A definir | Pendiente |
| Confirmar el formato del cupón por WhatsApp (PDF o link) y su costo | The eLabs | A definir | Pendiente |
| Armar el reporte de clientes en estudio jurídico solicitado por Senna | The eLabs | A definir | Pendiente |

## Senna

| Compromiso | Responsable | Para cuándo | Estado |
|---|---|---|---|
| Definir de quién es el usuario del robot en Newcon y Salesforce | Guido y Luis | A definir | Pendiente |
| Pasar la dirección de Newcon y el recorrido para extraer los datos de contacto | Luis | A definir | Pendiente |
| Excel del sistema anterior con los datos de contacto | Luis | A definir | Pendiente |
| Confirmar el sistema operativo del servidor | Guido | A definir | Pendiente |
| Definir los destinatarios de los avisos de falla | Senna | A definir | Pendiente |
