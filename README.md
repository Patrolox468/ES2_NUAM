# Mantenedor de Calificaciones Tributarias de NUAM

Mantenedor de Calificaciones Tributarias para corredores de Nuam. Proyecto Integrado (TIHI43), ES3.

- *Grupo:* Grupo 1
- *Integrantes:* Patricio Lagos Véliz, Miguel Cabrera Díaz, Pablo Rojas Tapia, Natalie Alveal

## Qué hace

Reemplaza el proceso manual de calcular las calificaciones tributarias a partir de declaraciones juradas (DJ 1948) y certificados en PDF. En el flujo ideal, el usuario inicia sesión según su corredora y su perfil, ingresa una calificación con sus montos (a mano o con una carga masiva CSV) y presiona Calcular. El sistema calcula los factores 8 a 37 con 8 decimales, valida la regla de suma, guarda la calificación separada por corredora y deja el registro de cada operación en una bitácora que no se puede modificar.

## Requisitos

- Sistema operativo: Windows 11
- Lenguaje y versión: Python 3.12 con Django 5.2
- Base de datos y versión: SQLite 3 (viene incluida con Python; no hay que instalarla aparte)
- Otras herramientas: Git y un navegador web actualizado

## Instalación paso a paso

1. Clonar el repositorio: git clone https://github.com/Patrolox468/ES2_NUAM.git
2. Entrar a la carpeta: cd ES2_NUAM
3. Crear el entorno e instalar las dependencias:
   
   python -m venv .venv
   .\.venv\Scripts\Activate.ps1
   pip install -r requirements.txt
   
4. Crear la base de datos: python manage.py migrate
   La base de datos db.sqlite3 no viene en el repositorio: este comando la crea con todas sus tablas.
5. Configurar las variables (opcional en desarrollo): el archivo .env.example muestra las variables que usa el sistema. Django no lee un archivo .env por sí solo; si no se configuran, el sistema usa valores de desarrollo seguros para trabajar en local. Para cambiarlas, cargarlas en la terminal antes de ejecutar, por ejemplo en PowerShell:
   
   $env:DJANGO_SECRET_KEY="una-clave-larga-y-aleatoria"
   $env:DJANGO_DEBUG="1"
   $env:FACTORES_MODO_REDONDEO="redondear"
   
   No subir contraseñas ni llaves reales al repositorio.
6. Cargar los datos de ejemplo: python manage.py crear_demo
   Crea dos corredoras, los usuarios de demostración y algunas calificaciones. Es necesario para entrar con los usuarios de la tabla siguiente.

## Cómo ejecutar

python manage.py runserver

Abrir http://127.0.0.1:8000/ en el navegador. Usuarios de demostración (datos de prueba, no reales):

| Usuario | Corredora | Perfil |
|---|---|---|
| admin.andina | Corredora Andina S.A. | Administrador |
| analista.andina | Corredora Andina S.A. | Analista |
| auditor.andina | Corredora Andina S.A. | Auditor (solo consulta) |
| analista.boreal | Corredora Boreal Ltda. | Analista |

Contraseña de todos: Demo-nuam-2026

## Cómo ejecutar las pruebas

python manage.py test

Para correr solo las pruebas del cálculo y las reglas del HDU: python manage.py test calificaciones.tests.test_reglas_hdu

El informe de pruebas está en DreamShaper: https://inacap-ti-262.dreamshaper.com/modules/unidad-3-propuesta-de-asesoria-9jl1/pruebas-uzii

## Estructura del repositorio

- bitacora/: modelo y vistas de la bitácora, que solo admite agregar registros.
- calificaciones/: modelos, cálculo de factores (motor.py, services.py), carga masiva CSV (carga.py), vistas y pruebas (tests/).
- cuentas/: corredoras, usuarios, perfiles, permisos y el comando crear_demo.
- config/: configuración (settings.py) y rutas principales de Django.
- templates/: plantillas HTML de las pantallas.
- static/: hojas de estilo (CSS).
- docs/: reglas_calculo.md, con las reglas del cálculo y las decisiones del grupo.
- manage.py: comandos de administración de Django.
- requirements.txt: dependencias de Python.
- .env.example: ejemplo de las variables de entorno.

## Decisiones del caso

- Rango de la suma de factores: *8 al 16*. La suma de los factores de las columnas 8 a 16 no puede superar 1; exactamente 1,00000000 se acepta. Si la supera, el guardado se bloquea y se explica el motivo.
- Cálculo de cada factor: monto ÷ suma de los montos de las columnas 8 a 19 (HDU, hoja 3), con 8 decimales, redondeando. Se usa Decimal, nunca float. Ningún factor puede ser mayor que 1.
- Filas inválidas en un CSV: *se rechazan solo esas filas*, indicando el número de fila y el motivo; las válidas se guardan. La vista previa no guarda nada.
- Llave que identifica una calificación: *corredora + ejercicio + mercado + instrumento + secuencia*. Guardar otra vez la misma llave actualiza el registro en vez de duplicarlo.
- Factores 34 a 37: se calculan con la misma fórmula general (monto ÷ suma de las columnas 8 a 19), porque el HDU no define otra regla.
- Eliminación: es lógica; el registro se conserva y la operación queda en la bitácora.
- Aislamiento: cada corredora ve solo sus calificaciones; un intento de ver la de otra queda en la bitácora.

## Problemas frecuentes

- PowerShell no deja activar el entorno (Activate.ps1): ejecutar Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser y volver a intentar.
- Error no such table: django_session al abrir la página: falta crear la base de datos. Detener el servidor y ejecutar python manage.py migrate.
- Los usuarios de demostración no pueden iniciar sesión: falta cargar los datos de ejemplo con python manage.py crear_demo.
- pip install dice que no encuentra requirements.txt: revisar que el comando lleve -r (pip install -r requirements.txt) y que la terminal esté en la carpeta del proyecto.

## Equipo

Contribuciones por integrante (detalle en el historial del repositorio: https://github.com/Patrolox468/ES2_NUAM/commits/main):

- Patricio Lagos: estructura del proyecto y modelo de datos (montos y factores 8 a 37).
- Miguel Cabrera: cálculo de factores, reglas de validación y sus pruebas.
- Pablo Rojas: guía de estilo e interfaces.
- Natalie Alveal: instalación, README y plan de pruebas.
