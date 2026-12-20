# Cómo incorporar este aporte al repositorio

1. Descargue `aporte_github_sebas.zip`.
2. Extraiga su contenido directamente en la carpeta raíz del repositorio clonado (donde están `main.py` y `requirements.txt`).
3. Acepte la actualización de `README.md` y revise los nuevos archivos y carpetas.
4. Compruebe el resultado con `git status` y `git diff`.
5. Cree una rama y un commit, por ejemplo:

```bash
git switch -c docs/aporte-sebas-arquitectura
# Copiar aquí el contenido del ZIP
git add README.md CONTRIBUTING.md .gitignore docs models repositories services controllers .github
git commit -m "docs: documentar organización y arquitectura por capas"
git push -u origin docs/aporte-sebas-arquitectura
```

6. Abra un Pull Request hacia `main` y solicite revisión de los integrantes.

Este paquete agrega documentación y estructura inicial. No declara implementados los controladores funcionales que aún no estaban en la rama principal revisada.
