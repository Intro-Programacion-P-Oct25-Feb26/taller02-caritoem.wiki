Welcome to the taller02-caritoem wiki!
# Taller 2 (Laboratorio): Configuración de uso de Git y GitHub

## Actividades

En el presente repositorio realizar la siguientes tareas:

1. Clonar (git clone) el repositorio en sus máquinas personales; usar git-bash
<img width="1886" height="1171" alt="image" src="https://github.com/user-attachments/assets/c57ebb64-5c46-4bdd-aa73-5afdbf79fa22" />

2. Crear un proyecto con el **IDE de programación Netbeans**, llamado **proyecto01**, el proyecto debe **ser ubicado en la carpeta** creada mediante el proceso de clonación.
<img width="1715" height="994" alt="image" src="https://github.com/user-attachments/assets/16314fec-f69e-4367-bd5f-c8fb2cc772c1" />

3. En la clase Java (.java) creada mediante el proyecto de Netbeans, agregar el siguiente texto, **dentro del método main**, para que se presente dicha información al ejecutar el programa:
<img width="1102" height="167" alt="image" src="https://github.com/user-attachments/assets/805879ba-2d58-4664-a990-9264ffd1dffe" />
Ejemplo básico de Java
Versionado a través de Git
Manejado desde GitHub
Recuerde usar la sentencia
java
System.out.println("Ejemplo básico de Java Versionado a través de Git Manejado desde GitHub");
4. Regresar al git-bash (verificar que estemos dentro de la carpeta clonada, pwd)
<img width="813" height="281" alt="image" src="https://github.com/user-attachments/assets/da5757fd-b4e9-4ff9-8193-980c4faf4857" />
5. Ejecutar el comando
git status
<img width="823" height="153" alt="image" src="https://github.com/user-attachments/assets/041a32b4-6a5b-4a7f-84d6-0b0b16032173" />

Analizar la salida en consola

6. Ejecutar el comando
git add .
<img width="758" height="84" alt="image" src="https://github.com/user-attachments/assets/05f0bb44-bedb-47a4-aa1c-52bfc83a728f" />

7. Ejecutar el comando
git commit -a -m "primer commit"
<img width="758" height="251" alt="image" src="https://github.com/user-attachments/assets/9c797908-3b8c-4d24-b9c7-721230ae730b" />

8. Ejecutar el comando
git push
<img width="885" height="199" alt="image" src="https://github.com/user-attachments/assets/4b62bb4a-7e80-4fc6-902c-11443772aa5a" />

Es posible que deba usar el proceso de autenticación con el token (creado previamente)

9. Verificar que el repositorio en su cuenta de GitHub esté actualizado; en caso de no estar actualizado, **debe revisar los casos previos**.

10. Regresar al IDE Netbeans, en su máquina persona y modificar la clase de Java creada en el proyecto de Netbeans, con el siguiente texto, para que se muestre cuando se ejecute el programa:
<img width="1882" height="416" alt="image" src="https://github.com/user-attachments/assets/547833aa-4d73-4f8c-ac79-2e734e9644ff" />
Ejemplo de Java
Manejado desde GitHub
Versionado a través de Git
Creado por <ubicar su usuario de github>
<img width="1010" height="124" alt="image" src="https://github.com/user-attachments/assets/d5d4be70-9aba-4648-ad95-5bbcf95f0baf" />
11. Ejecutar el comando
git add .
<img width="826" height="101" alt="image" src="https://github.com/user-attachments/assets/6ff7ccba-d697-4f08-a054-34833a05a6ed" />

En esta **circunstacia el comando git add sería opcional**; pues, no hay archivos nuevos que gestionar, solo archivos modificados.

12. Ejecutar el comando
git commit -a -m "segundo commit"
13. Ejecutar el comando
git push
14. Verificar que el repositorio en su cuenta de github esté actualizado.
<img width="832" height="325" alt="image" src="https://github.com/user-attachments/assets/d8719d13-296e-463f-9891-0eb64d1d1cf1" />
(equivocacion de nombre en lugar de segundo se puso tercer)

15. Crear un proyecto con el **IDE de programación Netbeans**, llamado proyecto02, el proyecto debe ser ubicado en la carpeta creada mediante el proceso de clonación.
16. En la clase de Java creada mediante el proyecto de Netbeans, agregar el siguiente texto, para que se presente al ejecutar el programa:
Ejemplo dos básico de Java
Versionado a través de Git
Manejado desde GitHub
<img width="1650" height="987" alt="image" src="https://github.com/user-attachments/assets/cce7b4a3-17ad-45e3-908c-37716668d0b0" />
Además se usar GitHubClassroom
<img width="1616" height="949" alt="image" src="https://github.com/user-attachments/assets/5437ac2f-e2ed-43bb-ab78-fe8bdcdc9969" />

17. Regresar al git-bash (verificar que estemos dentro de la carpeta clonada)
18. Ejecutar el comando
git status
Analizar la salida en consola
19. Ejecutar el comando
git add .
<img width="946" height="288" alt="image" src="https://github.com/user-attachments/assets/ee15d45c-49dc-4064-9096-62511a11e75b" />


20. Ejecutar el comando
git commit -a -m "tercer commit, trabajando con Git y GitHubClassroom"
<img width="992" height="350" alt="image" src="https://github.com/user-attachments/assets/22aefa85-bcce-4dc2-bdc0-eb07d72f0f99" />

21. Ejecutar el comando
git push
22. Verificar que el repositorio en su cuenta de **GitHub** esté actualizado.
23. Simular un cambio remoto, para ello se generará un cambio directo en la plataforma GitHub
* Localiza el archivo README.md
* Haz clic en el ícono de edición (lápiz) para modificar el archivo directamente en GitHub.
* Agrega una línea de texto simple, como:
# Cambio en GitHub
* Este cambio fue hecho directamente en GitHub
<img width="1525" height="263" alt="image" src="https://github.com/user-attachments/assets/8ccb8a03-d67d-4fb7-8eb5-14441bda3136" />
* Haz Commit del cambio directamente en la interfaz web de GitHub (usando el botón "Commit changes")
* **Atención**: El repositorio en GitHub tiene un commit que tu máquina local aún no tiene.
24. Sincronizar cambios a la Máquina Local (Usando git pull)
* Regresar a Git-Bash en tu máquina local (dentro de la carpeta clonada)
* Analizar la salida en consola: Git mostrará que ha descargado un commit y ha fusionado (merged) los cambios en tu rama local.
25. Verificar la integración del Cambio
* Abrir el archivo README.md y verificar que la línea que agregaste en GitHub
* Este cambio fue hecho directamente en GitHub
<img width="1396" height="712" alt="image" src="https://github.com/user-attachments/assets/67832cb4-02ab-4a10-bb25-df3c553a9e87" />
