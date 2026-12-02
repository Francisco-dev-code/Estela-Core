# Estela-Core

Servicio REST de la plataforma de perfumeria online Estela. Es el componente
backend del caso Evaluacion Final Transversal: gestiona autenticacion, catalogo,
pedidos, stock, historial, cancelaciones, devoluciones y administracion.

Nombre unico del proyecto: **Estela-Core**.
Ubicacion original antes de la separacion: `estela-proyecto/estela/estela-api`.

## Requisitos

- Java JDK 21 (verificado en `C:\Program Files\Java\jdk-21.0.11`).
- Maven Wrapper incluido (`mvnw.cmd`, version 3.9.9). No requiere Maven global.
- Opcional: Docker para levantar el servicio con `Infraestructura/docker-compose.yml`.

## Ejecucion local

```powershell
$env:JAVA_HOME='C:\Program Files\Java\jdk-21.0.11'
.\mvnw.cmd spring-boot:run
```

La API queda en `http://localhost:8080`. Verificar con
`GET http://localhost:8080/actuator/health` y `GET http://localhost:8080/api/products`.

## Pruebas y cobertura

```powershell
$env:JAVA_HOME='C:\Program Files\Java\jdk-21.0.11'
.\mvnw.cmd test jacoco:report
```

El reporte de cobertura queda en `target/site/jacoco/index.html`.
Los reportes Surefire quedan en `target/surefire-reports/`.

## Analisis con SonarQube

Con SonarQube ejecutandose en `http://localhost:9000`, lanzar el analisis desde
PowerShell usando el Maven Wrapper:

```powershell
.\mvnw.cmd verify sonar:sonar
```

Si el servidor requiere autenticacion, definir `SONAR_TOKEN` antes de ejecutar
el comando.

## Endpoints principales

| Metodo | Ruta | Proposito |
|---|---|---|
| POST | /api/auth/register | Registro de cliente |
| GET | /api/auth/me | Usuario autenticado |
| GET | /api/products | Catalogo activo |
| GET | /api/products/{id} | Detalle de producto |
| POST | /api/orders | Crear pedido y descontar stock |
| GET | /api/orders/mine | Pedidos del cliente |
| POST | /api/orders/{id}/cancel | Cancelar pedido propio |
| POST | /api/orders/{id}/return | Solicitar devolucion |
| POST/PUT/DELETE | /api/admin/products | Administracion de productos (ADMIN) |
| GET | /api/admin/orders | Todos los pedidos (ADMIN) |

## Usuarios semilla

- Cliente: `cliente@estela.cl` / `Cliente123!`
- Administrador: `admin@estela.cl` / `Admin123!`

## Seguridad y hallazgos documentados

El codigo se entrega tal cual fue evaluado para mantener la trazabilidad con las
evidencias EV-01 a EV-10 y EV-13. No se aplicaron correcciones funcionales en esta
separacion. Los hallazgos abiertos de SonarQube son:

- BLOCKER: credencial de semilla en `src/main/java/cl/estela/api/config/DataSeeder.java:27`.
- CRITICAL: CSRF desactivado en `src/main/java/cl/estela/api/config/SecurityConfig.java:30`.

Ambos estan analizados y propuestos en el apartado 7 del `Informe_Estela.docx`.
