En este repositorio se llevará a cabo el análisis de calidad de software del microservicio Usuarios del proyecto de las asignaturas ASEE/GPS

# 1. Repositorio en Github y vinculación con SonarCloud
La herramienta escogida para llevar a cabo este proceso de análisis del microservicio será SonarCloud, trabajando con un fork del repositorio original. Una vez creado el repositorio, se añadirá a SonarCloud la organización personal, en este caso, pperez02. Además, se deberá desactivar la opción de análisis automático del código para poder aprovechar la integración continua.
El método de análisis será incluirlo con Github Actions. Para ello se sigue el proceso descrito en la página de métodos de análisis. Se generará una clave y un secreto que se deben añadir en los ajustes del repositorio personal.

![image](https://github.com/user-attachments/assets/81c33165-fc6b-4867-bde8-de48d2f10a57)

Posteriormente se seleccionará como lenguaje de programación Python y como sistema operativo Windows. SonarCloud facilitará dos archivos build.yml y sonar-project.properties. Estos se deberán copiar y crear en el directorio /workflows (build.yml) y el directorio raíz (properties). Finalmente, se hará un primer commit para que la plataforma pueda realizar su primer análisis:

![image](https://github.com/user-attachments/assets/e2937bab-4376-4da7-8b0c-f66d01735c1d)

Una vez realizado este primer análisis, se podrán detectar todas las incidencias y escoger las que se quieran solucionar. En este caso se comprobaron las correspondientes a los directorios del microservicio Usuarios y se escogieron las siguientes seis incidencias

Analisis inicial

![image](https://github.com/user-attachments/assets/28c489ad-46c0-41bd-b6a9-5a78c309d3ad)

Primera tarea

![image](https://github.com/user-attachments/assets/63ab52df-7bf9-483a-bd43-bf85149093c1)

Segunda tarea

![image](https://github.com/user-attachments/assets/ce8dda55-88af-4c5c-8801-84a68cb4b2cd)

Tercera tarea

![image](https://github.com/user-attachments/assets/631628a9-57cf-437e-a42d-22941582f551)

Cuarta tarea

![image](https://github.com/user-attachments/assets/4b086b0c-0551-4992-a346-4e43043bbec2)

Quinta tarea

![image](https://github.com/user-attachments/assets/ae856f8f-a277-4626-a27e-2e42bd3d7928)

Sexta tarea

![image](https://github.com/user-attachments/assets/d14f1116-da59-4d34-8d2b-6341469c1d87)

# 2. Vinculación de las incidencias con Jira

Las seis incidencias seleccionadas en el apartado anterior serán marcadas como "Confirm" en SonarCloud. El siguiente paso, es crear un nuevo Sprint en la plataforma de Jira para crear ahí también las incidencias. El resultado del sprint es el siguiente:

![image](https://github.com/user-attachments/assets/94721973-ba69-4cd4-a781-d6c3d8e3938c)

Tras iniciar este Sprint, teniendo previamente enlazada la organización personal de Github en el apartado Aplicaciones, se puede comenzar a trabajar en el IDE, en este caso, Visual Studio Code.
Una vez clonado el repositorio en un dispositivo local, se puede acceder al mismo mediante el IDE. Dentro del cual, con la ayuda de la extensión de Atlassian, se podrán revisar las incidencias y crear ramas necesarias para cada una:

![image](https://github.com/user-attachments/assets/982e2522-1586-47b4-8122-e64a50c283d2)

Cada vez que se corrija una, se hará un merge con la rama develop y se comenzará con la siguiente. Finalmente se hará un merge de Main con develop (comprobando previamente que sigue funcionando la aplicación). Es en este punto cuando SonarCloud realizará un análisis de nuevo, pudiendo comprobar si estas issues existen:

![image](https://github.com/user-attachments/assets/4a1db246-392c-4956-8d8c-750e06de2e3e)

Como se puede comprobar, el test falló pero las incidencias se redujeron en 11. Además, el fallo en el test se debe a regiones de código que el programa reconoce como "Uncovered code". 
Con el fin de comprobar si las issues seleccionadas ya están resueltas, se deberá acceder al apartado My issues y buscar las marcadas como fixed, a continuación se debe revisar si estas han desaparecido en el último análisis:

Issue seleccionada previamente:

![image](https://github.com/user-attachments/assets/aa05fafa-ddaa-4320-9501-34ee9c9aea59)

Listado de Issues en el mismo directorio:

![image](https://github.com/user-attachments/assets/efa976d5-6e82-4a5e-aa96-3df2265cc05b)

Otras de las incidencias seleccionadas aparecen de nuevo debido a que son la misma incidencia pero en otro archivo, de manera que realmente no son la misma incidencia.

Tras hacer todos estos commits en cada rama, se puede comprobar desde Jira que se crean nuevas confirmaciones:

![image](https://github.com/user-attachments/assets/a8534d6f-6d26-4818-a6c3-fa9a1ee2daa1)

# 3. Conclusiones
Este ha sido el proceso llevado a cabo para iniciarse con la herramienta SonarCloud. Se ha podido reducir el número de incidencias encontradas y se ha aprendido a trabajar de manera ordenada realizando vinculaciones con Github y Jira.
