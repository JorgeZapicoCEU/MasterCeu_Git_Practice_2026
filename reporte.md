# REPORTE DEL EJERCICIO EN GITHUB- Loreto Dolores García Domínguez
## Preparación
### 1. Cree la carpeta principal en la que iba a guardar todo este trabajo
### 2. Indiqué en la terminal de visual cual era la carpeta en la que iba a trabajar
### 3. Copié la URL del repositorio del profesor y la cloné (con Git clone) para tenerla en la carpeta que había creado para el trabajo.


## Trabajo individual- Biografía personal
### 1. Comprobé que me encontraba en la rama main (con git branch).
### 2. Una vez en main, cree la primera rama con el nombre feature/bio-Loreto (con el comando git checkout -b y el nombre de la rama).
### 3. Cree desde el explorador y de manera manual, para la rama feature/bio-Loreto una carpeta con el nombre de Bios_alumnos y dentro de la misma carpeta cree un archivo con el nombre Loreto.md.
### 4. Abrí desde visual la nueva carpeta con el archivo que acababa de crear y escibí unas líneas acerca de mi, como una breve descripción.
### 5. Como ya tenía listo lo que quería subir, primero me percaté de que estaba en la rama feature/bio-Loreto (con git branch) y desde allí hice el git add ., el git commit -m y el git push.  Sin embargo, el git push me dio error y llegué a pensar que era que no tenía permisos por parte del colaborador. Así la IA me recomendó que hiciera un fork desde Github, lo que pasa es que nuevamente me volvía a dar error y lo acusaba a lo mismo, la falta de permisos. Lo solucioné al darme cuenta (con git status) de que el fork ya lo tenía hecho en Github (lo había hecho la anterior semana) pero no se actualizaban en el PC. Me metí en code en Github, copié la URL y escribí este comando : "git remote set-url origin y la URL". Tras eso intenté de nuevo el git push que me dio error, pero en la terminal se me sugería que probara  git push --set-upstream origin y el nombre de la rama.
### 6. Se solucionó y pude hacer el pull request.


## Trabajo concurrente- Película favorita
### 1. Cambié de rama a main (con git checkout main) y tuve cuidado de no hacer un git pull.
### 2. Cree una nueva rama llamada Feature/peli-Loreto (con git checkout -b feature/peli-Loreto.)
### 3. Edité Data/películas_comunes.txt pero de manera manual desde el explorador, añadiendo mi película favorita en la primera línea (escribí zootrópolis).
### 4. Hice un commit y un push. Y no me dio errror como la anterior vez.
### 5. Hice un pull request.


## Trabajo colaborativo- Serie favorita
### 1. Volví a main (con git checkout main) y ya hice el git pull.
### 2. Tuve un poco de conflicto porque con el git pull se tenían que descargar las películas favoritas de mis compañeros, pero yo no sabía si tenía que verlo desde visual o desde github. Y como desde visual no veía añadida mi película intenté buscar una solución. Al no ser capaz de encontrarla decidí pasar al paso siguiente.
### 3. Cree uan rama nueva con el nombre feature/serie-Loreto (con git con git checkout -b feature/serie-Loreto. )
### 4. Cree una carpeta llamada series_alumnos y un archivo "Loreto.Txt" para la rama feature/serie-Loreto. Esta vez lo hice desde la propia terminal con comandos, en vez de con el explorador con unos comandos que me sugirió la IA de visual studio.
### 5. Indiqué mi serie favorita (puse codygo lyoco).
### 6.  Hice un commit, un push y abrí un pull request.


## Revisión
### Verifiqué que todo estaba correcto. Si bien creía que tenía un conflicto en que en Github podía ver las requests mias y de mis compañeros, en cambio no podía desde visual la biografía, mi película favorita o mi serie favorita. Así que hice un merge a cada una de las ramas.


