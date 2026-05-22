# Etapa 1: Compilación y construcción del JAR
FROM maven:3.8.7-eclipse-temurin-17 AS builder
WORKDIR /app

# Copiar el archivo de configuración de Maven y el código fuente
COPY pom.xml .
COPY src ./src

# Compilar el proyecto. Usamos un script de bash para buscar cualquier JAR 
# generado en 'target/' que NO sea el plain, y lo renombramos a 'app.jar' en la raíz de /app
RUN mvn clean package -DskipTests && \
    cp target/$(ls target/ | grep -v "plain" | grep ".jar$" | head -n 1) ./app.jar

# Etapa 2: Imagen de ejecución ligera
FROM eclipse-temurin:17-jre-alpine
WORKDIR /app

# Copiamos directamente el 'app.jar' que ya aislamos y renombramos con éxito en la etapa anterior
COPY --from=builder /app/app.jar .

# Exponer el puerto configurado
EXPOSE 8080

# Comando de ejecución
CMD ["java", "-jar", "app.jar"]