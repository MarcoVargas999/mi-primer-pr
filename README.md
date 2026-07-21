# mi-primer-pr

Repositorio de práctica para aprender el flujo de trabajo de un primer Pull Request en GitHub.

## Objetivo

Este repositorio sirve para practicar el ciclo completo de contribución en GitHub:

1. Crear una rama nueva
2. Hacer un cambio pequeño
3. Confirmar (commit) el cambio
4. Subir la rama al repositorio remoto
5. Abrir un Pull Request

## Cómo contribuir

```bash
git checkout -b mi-rama
# hacer cambios
git add .
git commit -m "Descripción del cambio"
git push -u origin mi-rama
gh pr create
```
