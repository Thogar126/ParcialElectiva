FROM node:18-alpine
WORKDIR /app
# Copiar archivos de empaquetado e instalar dependencias
COPY package*.json ./
RUN npm install --only=production
# Copiar el código fuente (server.js)
COPY server.js .
# Exponer el puerto configurado
EXPOSE 3000
# Comando de ejecución
CMD ["npm", "start"]