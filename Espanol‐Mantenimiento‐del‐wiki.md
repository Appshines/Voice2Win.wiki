# Mantenimiento del wiki

Los wikis de GitHub son repositorios Git separados. La interfaz de línea de comandos de GitHub (`gh`) puede autenticar Git, activar o abrir un wiki y proporcionar información del repositorio, pero actualmente no incluye un comando nativo para crear o editar páginas del wiki.

## Configuración inicial

La primera página debe existir antes de que GitHub permita clonar el repositorio del wiki. Este wiki ya está inicializado, por lo que los responsables pueden utilizar directamente el flujo local.

Autentica y configura la gestión de credenciales de Git:

```powershell
gh auth login
gh auth setup-git
```

Clona el repositorio del wiki:

```powershell
git clone https://github.com/Appshines/Voice2Win.wiki.git
Set-Location Voice2Win.wiki
```

## Editar y publicar

Cada archivo Markdown corresponde a una página. El nombre de archivo se convierte en la dirección; por ejemplo, `Getting-Started.md` se publica como `Getting-Started`. `_Sidebar.md` controla la barra lateral de navegación.

Después de editar:

```powershell
git add --all
git commit -m "Update Voice2Win user guide"
git push
```

Solo los cambios enviados a la rama predeterminada del repositorio del wiki son visibles para los lectores.

## Comandos útiles de GitHub CLI

Abrir el wiki:

```powershell
gh browse --wiki --repo Appshines/Voice2Win
```

Comprobar si está activado:

```powershell
gh repo view Appshines/Voice2Win --json hasWikiEnabled
```

Activarlo si es necesario:

```powershell
gh repo edit Appshines/Voice2Win --enable-wiki
```

## Convenciones de contenido

- Agrupar el contenido por idioma en la barra lateral.
- Mantener breve cada página de inicio y dirigir los detalles a páginas temáticas.
- Actualizar `_Sidebar.md` cuando se añada, elimine o cambie el nombre de una página.
- Preferir descripciones estables a capturas o nombres de descarga específicos de una versión.
- Documentar explícitamente las diferencias entre plataformas.
- Explicar una abreviatura la primera vez que aparezca en una página.
- No publicar nunca tokens de emparejamiento, contraseñas, registros privados ni grabaciones personales.
- Probar todos los enlaces internos después de cambiar el nombre de una página.

Guía oficial de GitHub: [Añadir o editar páginas de un wiki](https://docs.github.com/es/communities/documenting-your-project-with-wikis/adding-or-editing-wiki-pages).
