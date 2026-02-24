
# **Frontend**
Desde la carpeta frontend ejecutar el comando, desde acá: 
* C:\Users\Desktop\ProyectoU\analisis-academico-frontend\analisis-academico-frontend-main>
1. * npm install
1. * npm run dev

# **Backend**:
Desde la carpeta analisis-academico ejecutar los comandos:
* Primero
1. * C:\Users\Desktop\ProyectoU\analisis-academico\analisis-academico-backend-main\analitica\.venv
.venv\Scripts\activate
* Segundo
Instalar 
1. * python -m pip install --upgrade pip
1. * python -m pip install fastapi "uvicorn[standard]" pandas openpyxl
1. * python -m pip install python-multipart

Y despues ejecutar
python -m uvicorn backend.main:app --reload --port 8000

url desde donde corre el proceso
http://localhost:5173/