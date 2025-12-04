# Guía para Subir el Proyecto a GitHub

## Pasos para Subir el Código

### 1. Inicializar Git (si no está inicializado)

```bash
git init
```

### 2. Agregar todos los archivos

```bash
git add .
```

### 3. Hacer el primer commit

```bash
git commit -m "Initial commit: Webapp de sitios para odontólogos"
```

### 4. Crear el repositorio en GitHub

1. Ve a [GitHub](https://github.com) y crea un nuevo repositorio
2. **NO** inicialices con README, .gitignore o licencia (ya los tenemos)
3. Copia la URL del repositorio (ej: `https://github.com/tu-usuario/dental-website.git`)

### 5. Conectar el repositorio local con GitHub

```bash
git remote add origin https://github.com/tu-usuario/dental-website.git
```

**Nota**: Reemplaza `tu-usuario` y `dental-website` con tus datos reales.

### 6. Actualizar la información del repositorio

Edita `package.json` y actualiza las URLs del repositorio:

```json
"repository": {
  "type": "git",
  "url": "https://github.com/tu-usuario/dental-website.git"
},
"bugs": {
  "url": "https://github.com/tu-usuario/dental-website/issues"
},
"homepage": "https://github.com/tu-usuario/dental-website#readme"
```

### 7. Subir el código

```bash
git branch -M main
git push -u origin main
```

## Configuración Adicional

### Agregar Descripción al Repositorio

En la página del repositorio en GitHub:
- Agrega una descripción: "Plantilla de sitio web profesional para consultorios odontológicos en México"
- Agrega topics: `astro`, `tailwind`, `dental`, `odontologia`, `website`, `template`, `mexico`

### Configurar GitHub Pages (Opcional)

Si quieres publicar el sitio en GitHub Pages:

1. Ve a Settings > Pages
2. Source: Deploy from a branch
3. Branch: `main` / `root`
4. Guarda

Luego agrega un script de deploy en `package.json`:

```json
"scripts": {
  "deploy": "npm run build && npx gh-pages -d dist"
}
```

### Configurar GitHub Actions

El workflow de CI/CD ya está configurado en `.github/workflows/deploy.yml`. Se ejecutará automáticamente en cada push.

## Verificación

Después de subir, verifica que:

- ✅ El README.md se muestra correctamente
- ✅ Los archivos están todos presentes
- ✅ El .gitignore está funcionando (no deberías ver `node_modules/` o `dist/`)
- ✅ Las imágenes están incluidas
- ✅ La licencia se muestra

## Comandos Útiles

```bash
# Ver el estado de los archivos
git status

# Ver qué archivos se subirán
git status --short

# Ver los commits
git log --oneline

# Agregar cambios futuros
git add .
git commit -m "Descripción del cambio"
git push
```

## Solución de Problemas

### Si olvidaste actualizar package.json antes del push

```bash
# Edita package.json con las URLs correctas
git add package.json
git commit --amend --no-edit
git push --force
```

### Si necesitas ignorar archivos que ya fueron subidos

```bash
# Agrega al .gitignore
echo "archivo.txt" >> .gitignore

# Remueve del tracking de git (pero mantén el archivo local)
git rm --cached archivo.txt

# Commit y push
git commit -m "Remove archivo.txt from tracking"
git push
```

## Próximos Pasos

1. ✅ Código subido a GitHub
2. ⬜ Configurar GitHub Pages (opcional)
3. ⬜ Agregar badges al README (opcional)
4. ⬜ Configurar integración continua (ya está configurado)
5. ⬜ Agregar más documentación si es necesario

¡Listo! Tu proyecto está preparado para GitHub. 🚀

