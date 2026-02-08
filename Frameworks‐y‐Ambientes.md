# Stack Tecnológico y Estrategia de Ambientes

Para el desarrollo de **TravelHub**, hemos seleccionado un conjunto de tecnologías que favorecen el desacoplamiento, la escalabilidad y la facilidad de pruebas, cumpliendo con los requisitos de internacionalización (i18n) para los 6 países objetivo.

## Matriz de Tecnologías y Herramientas

| Componente | Framework / Tecnología | Pruebas Unitarias | Pruebas E2E / Integración | Internacionalización (i18n) | Infraestructura (Cloud) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Backend (Microservicios)** | **FastAPI** (Python) | **Pytest** | Pytest (Integration) | `fastapi-babel` / `gettext` | **AWS** (Lambda/EC2 + API Gateway) |
| **Frontend Web** | **React** | **Jest** | **Playwright** | `react-i18next` | AWS S3 + CloudFront |
| **Aplicación Móvil** | **React Native** | **Jest** | Detox / Appium (A futuro) | `react-i18next` | AWS Amplify / App Distribution |
| **Pruebas de Carga** | N/A | N/A | **JMeter** | N/A | AWS (Instancias de prueba) |

---

## Definición de Ambientes

### 1. Ambiente Local (Desarrollo)
* **Contenerización:** Docker Compose para levantar BD y Microservicios locales.
* **Datos:** Base de datos en memoria o local (PostgreSQL/SQLite) con datos *mock*.

### 2. Ambiente de Pruebas (Staging/QA)
* **Despliegue:** AWS (us-east-1).
* **Propósito:** Ejecución de pruebas automatizadas (Playwright) y pruebas de carga (JMeter).
* **Datos:** Base de datos de staging replicada y anonimizada.

### 3. Herramientas Transversales
* **Gestión de Dependencias:** `pip` (Backend), `npm/yarn` (Frontend).
* **CI/CD:** GitHub Actions (para correr Pytest y Jest en cada PR).
* **Monitoreo:** AWS CloudWatch.

> **Nota de Arquitectura:** La elección de **FastAPI** nos permite manejar la asincronía necesaria para la alta concurrencia, mientras que **Playwright** nos asegura la validación de los flujos críticos Web de extremo a extremo.