# Unish Coto Web

Sitio estático en español de Unish Coto y Calendario Minero. Incluye la presentación del producto, su política de privacidad y el centro de soporte. Usa HTML5, CSS y JavaScript nativo. Python solo se usa para generar y comprobar el HTML. No hay paquetes que instalar.

## Trabajar desde otro equipo

Se requiere Git. Para editar y validar, instala Python 3 y comprueba que esté disponible con `python --version`. La versión usada en la auditoría fue 3.12.14.

```powershell
git clone https://github.com/goldmicky/unish-coto.git
cd unish-coto
python tools/build_site.py
python tools/check_site.py
git diff --exit-code -- index.html privacidad.html soporte.html
python -m http.server 8876 --bind 127.0.0.1
```

Abre [la vista previa local](http://127.0.0.1:8876/). Revisa Inicio, Privacidad y Soporte. Comprueba el menú en una ventana estrecha y la navegación por teclado. Antes de empezar a trabajar en la otra computadora, ejecuta `git pull --ff-only` con el árbol de trabajo limpio. Los cambios locales se comparten después de autorizar su publicación en el mismo repositorio.

## Fuentes y publicación

- `templates/` contiene las fuentes de las tres páginas. `site.config.json` define el correo público, marca, URL base, fecha y versión.
- `assets/` contiene los estilos, el menú, los iconos, las dos poses originales de Minerito y cuatro capturas aprobadas con datos sintéticos.
- `tools/` contiene el generador y el validador, ambos con la biblioteca estándar de Python.
- Los HTML de la raíz se regeneran y se versionan junto con las plantillas. GitHub Pages está previsto para servir `main` desde la raíz, con `.nojekyll`. [Sitio de Unish Coto](https://goldmicky.github.io/unish-coto/)

Usa `.local/` para diagnósticos privados. Guarda las credenciales de acceso en el administrador de credenciales del sistema. El correo de `site.config.json` es un dato público del sitio.

Consulta `PROJECT_STATUS.md` para la auditoría y `CHANGELOG.md` para el historial resumido.
