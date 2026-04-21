# Apuntes de Andre

Nombre: Andre Fernando Villca Torrico
SIS: 202401363
mail: 202401363@est.umss.edu
---
---

## Clase 1: 21/04/2026

### ¿Qué es GIT?  
Es un sistema de control de versiones que permite gestionar el historial de cambios en archivos, crear ramas de desarrollo y establecer puntos de retorno (“checkpoints”). Con ello se conserva y modifica el proyecto de manera local y colaborativa.  

### ¿Cómo nació GIT?  
Git fue creado por **Linus Torvalds** en 2005, tras perder acceso a la herramienta **BitKeeper**, que era de código cerrado y tenía restricciones de uso (“No usarás ni tú ni tus colaboradores otros además de mí”). En apenas dos semanas, Linus desarrolló Git para gestionar el kernel de Linux, buscando rapidez, eficiencia y descentralización. -> F4ck U Nvidia xd

### ¿Cómo instalar GIT en Windows?  
En mi caso ya lo tenía instalado, pero los pasos típicos son:  

1. Descargar el instalador desde la página oficial: [git-scm.com](https://git-scm.com).  
2. Ejecutar el instalador y seguir el asistente (Next → Next → Finish).  
3. Verificar la instalación:  

```
git --version
```

📸 *Captura de pantalla de la consola mostrando la versión de Git instalada en Windows.*  

Ejemplo:  
```
C:\Users\Andre> git --version
git version 2.44.0.windows.1
```

---

### Configuraciones Básicas  

```
git config --global user.name "André Villca"
git config --global user.email "andre.villca@umss.edu"
git config --list
git config --global --list
```

![ìmg1](image.png)
*Captura mostrando la salida del comando `git config --list` en la terminal de Windows.*  

---

### Archivos que todo repo debería tener  

#### README.md  
Es el manual de usuario del repositorio. Contiene la descripción del proyecto, instrucciones de instalación y uso.  

---