# Descarga de URLs con TOR

## Introducción
Bueno sinceramente aún no tengo claro si lo hago con privoxy o solo con tor.<p>
La idea surge a la hora de monitorizar la url donde aparecen las ips que han descargado el malware, el C2.<p>
En principio la descarga la hacía con un simple curl y proxychains, me descargaba el html, lo limpiaba, quedándome solo las ips para luego subirlas
a elasticsearch. Como soy vaga, quiero monitorizar este proceso, descargando la página en formato json. Dejándolo limpio para que pueda cargarlo
con logstash, intentando no perder la fecha del evento y otros datos que son muy interesantes.<p>
Además si cargo los eventos en elastic, y realizando la consulta para obtener el ASN de las IPs, podré generar alertas para instituciones
que son "delicadas".
La generación de ficheros se hace con un cron cada 5'.    

No me gusta borrar los comentarios anteriores porque muestran cómo evolucionan en el tiempo las pequeñas ideas o proyectos.
Voy a intentar resumirlo y no cambiar mucho el resumen.<p>
La idea surge cuando descubres el C2 de los malosmalotes, que son muy poco originales, y te van cambiando el dominio de 
descarga del malware pero poco más. <p>
Así llevamos desde Abril. Tanto @iso1600_net como yo hemos ido analizando el phishing, descargando los ficheros con malware, <p>
analizándolos, por cierto pocos antivirus lo detectan, hasta que un día encontramos la url de C2. Desde entonces han reutilizado<p>
la infraestructura para nuevas campañas y comprando nuevos dominios.<p>
Los países afectados, España y Mexico. Que no sepa. <p>
Realize un proceso automático de descarga, todo en bash y en el cron. Ahora he decidido usar python y realizar la ingest en elastic.<p>


Realiza la descarga de una url, o carga un fichero en formato html. Parse el fichero, el parse está muy adaptado al fichero de C2.<p>
Genera un json con los datos para cargarlos en elastic. <p>
El fichero de configuración de logstash realiza un fingerprint de la IP. Cuando hice la primera ingest vi que había IPs repetidas,<p>
esto era debido a que el proceso se ejecutaba cada 5' y los registros del fichero, afortunadamente, no variaban mucho. Para evitar<p>
eventos duplicados, he realizado un fingerprint de la IP y lo he vinculado con el id del documento.

