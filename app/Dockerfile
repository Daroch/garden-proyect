# --- Etapa 1: Construcci  n (Build) ---
# Usa una imagen de Node.js para construir los archivos est  ticos de React
FROM node:18-alpine AS builder

# Establece el directorio de trabajo
WORKDIR /app

# Copia los archivos de definici  n de paquetes e instala dependencias
# Se usa 'npm ci' que es m  s r  pido y seguro para entornos de CI/CD
COPY package.json package-lock.json ./
RUN npm ci

# Copia el resto del c  digo fuente
COPY . .

# Construye la aplicaci  n para producci  n
RUN npm run build

# --- Etapa 2: Servidor (Serve) ---
# Usa una imagen de Nginx muy ligera para servir los archivos est  ticos
FROM nginx:stable-alpine

# Copia los archivos est  ticos construidos en la etapa anterior
# La carpeta de salida de 'npm run build' suele ser 'build' o 'dist'
# Revisa tu repo, parece que es 'build'
COPY --from=builder /app/dist /usr/share/nginx/html

# Expone el puerto 80 est  ndar de Nginx
EXPOSE 80

# El comando por defecto de la imagen de Nginx ya inicia el servidor
CMD ["nginx", "-g", "daemon off;"]
