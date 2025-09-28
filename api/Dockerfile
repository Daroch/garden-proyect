# Usa una imagen base oficial de Python
FROM python:3.10-slim

# Establece el directorio de trabajo dentro del contenedor
WORKDIR /app

# Ya NO necesitamos dependencias del sistema, las eliminamos.

# Copia el archivo de dependencias
COPY requirements.txt .

# Instala las dependencias de Python
# Cambiamos 'mysqlclient' por 'pymysql'
RUN pip install --no-cache-dir --upgrade pip && \
    pip install --no-cache-dir -r requirements.txt uvicorn pymysql

# Copia el resto del código de la aplicación
COPY . .

# Expone el puerto en el que la API se ejecutará
EXPOSE 8000

# Comando para ejecutar la aplicación con Uvicorn
CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8000"]
