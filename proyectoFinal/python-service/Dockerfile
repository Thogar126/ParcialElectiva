FROM python:3.10-slim
WORKDIR /app
# Copiar primero los requerimientos para aprovechar la caché de capas de Docker
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
# Copiar el resto del código de la aplicación
COPY app.py .
# Exponer el puerto configurado
EXPOSE 5000
# Comando de ejecución
CMD ["python", "app.py"]