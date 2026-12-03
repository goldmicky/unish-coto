# Guía de trabajo

- Edita las páginas en `templates/` y los valores compartidos en `site.config.json`. Ejecuta `python tools/build_site.py` y revisa el diff de los HTML de la raíz.
- Ejecuta `python tools/check_site.py` después de los cambios. Conserva UTF-8, rutas relativas y acceso al contenido con JavaScript desactivado.
- Conserva los recursos originales en `assets/` y los HTML de publicación en la raíz junto con `.nojekyll`.
- Mantén credenciales, bases de datos, binarios Android y diagnósticos locales fuera de Git. Usa `.local/` para diagnósticos.
- Trabaja con el remoto `https://github.com/goldmicky/unish-coto.git`. Pide autorización antes de publicar, reescribir historial remoto o eliminar archivos originales.
