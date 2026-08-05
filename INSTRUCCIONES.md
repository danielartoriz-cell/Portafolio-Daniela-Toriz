# Cómo publicar este portafolio en GitHub Pages

## 1. Crear el repositorio

1. Entra a github.com y dale a **New repository**
2. Nombre: `danielartoriz.github.io` (sustituye `danielartoriz` por tu usuario real de GitHub — el nombre debe coincidir exactamente)
3. Marca **Public**
4. No agregues README ni .gitignore — este paquete ya los trae
5. **Create repository**

## 2. Subir los archivos

En la página del repo vacío, dale a **uploading an existing file** y arrastra todo el contenido de esta carpeta:

- `README.md`
- `index.md`
- `_config.yml`
- `assets/css/style.scss`

Escribe un mensaje de commit ("Portafolio inicial") y dale a **Commit changes**.

## 3. Activar GitHub Pages

1. En el repo, ve a **Settings** → **Pages**
2. En *Source*, elige **Deploy from a branch**
3. Branch: `main`, carpeta: `/ (root)` → **Save**
4. Espera de 1 a 3 minutos

Tu portafolio queda en: `https://TUUSUARIO.github.io`

## 4. Antes de compartirlo

- Busca los bloques marcados con **[COMPLETAR]** en `index.md` y `README.md` y llénalos o bórralos — no dejes esos marcadores visibles
- Agrega el enlace a la documentación pública de Conekta en el Caso 2
- Sube los diagramas de flujo a `assets/` y enlázalos con `![Flujo](assets/nombre.png)`

## Notas

- `README.md` es lo que se ve en la página del repositorio
- `index.md` es lo que se ve en el sitio publicado
- Si editas uno, edita el otro para que no se desincronicen
- Para cambiar el aspecto, edita `assets/css/style.scss`. Otros temas disponibles: `jekyll-theme-minimal`, `jekyll-theme-architect`, `jekyll-theme-slate`
