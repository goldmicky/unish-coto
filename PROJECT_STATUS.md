# Estado del proyecto

Auditoría del 2 de diciembre de 2026. El punto de partida local y la rama `main` de GitHub coincidían en `192af30`, con cuatro commits de proyecto, sin etiquetas ni ramas adicionales. El origen local estaba limpio y su única carpeta ignorada era `.local/`.

| Área | Estado |
| --- | --- |
| Arquitectura | Sitio estático de tres páginas. Las plantillas HTML y la configuración JSON generan el HTML de publicación. CSS y JavaScript nativo se sirven como recursos locales. |
| Funciones web | Presentación y capturas de Calendario Minero, política de privacidad, preguntas frecuentes, contacto por correo y menú adaptable con cierre por Escape. |
| Alcance | El sitio describe la aplicación Android. El repositorio contiene el sitio web. |
| Dependencias | Python 3 para generación, validación y servidor local. Biblioteca estándar exclusivamente. El navegador sirve los archivos estáticos sin dependencias externas de ejecución. |
| Recursos indispensables | Plantillas, configuración pública, scripts Python, CSS, JavaScript, dos iconos, dos poses de Minerito, cuatro capturas y `.nojekyll`. Los tres HTML generados se versionan para el despliegue directo. |
| Archivos locales | Los cinco archivos de `.local/` son diagnósticos y un script de verificación de despliegue. Permanecen en el origen. Los entornos Python y cachés se pueden regenerar. |
| Datos y secretos | La búsqueda por nombres y patrones comunes en los archivos y el historial del proyecto no detectó credenciales. La dirección de soporte es pública. Las credenciales de Git se gestionan fuera del repositorio. |

La copia definitiva usa el remoto existente. Esta auditoría se centra en la reproducción y ejecución locales. Las instrucciones de GitHub Pages figuran en el README.

## Verificación de cierre del 2 de diciembre de 2026

- La carpeta operativa está en `D:\DEV\Projects\unish-coto-web`. El commit `dae4dfa` se publicó en `main` del repositorio existente, cuya visibilidad pública se confirmó.
- Se revisó en Brave la presentación de Inicio, Privacidad y Soporte. Las tres páginas y los diez recursos respondieron por HTTPS con HTTP 200 y contenido idéntico al registrado en Git. La configuración de GitHub Pages se mantuvo.
- Se revisaron los cinco archivos de `.local/`. Contenían respuestas históricas de GitHub Pages, resultados HTTP, hashes de archivos versionados y un script auxiliar de verificación. Su contenido es reproducible y no es necesario para generar, publicar ni mantener el sitio.
