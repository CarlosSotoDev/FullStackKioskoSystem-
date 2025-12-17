# Plataforma Full Stack de Pasarelas Bancarias (Kiosko)

---

## 1 - Descripción general del proyecto

**Proyecto:** Plataforma Full Stack tipo “Kiosko” para gestión de pedidos y pagos, basada en microservicios, con un flujo transaccional distribuido controlado por **SAGA orquestada** y comunicación asíncrona mediante **RabbitMQ**.  
El cliente (kiosko / frontend) consume un **GraphQL Gateway (BFF)** que compone y enruta operaciones hacia los microservicios del dominio: productos, órdenes, pagos, cocina y notificaciones.

**Objetivo principal:** Permitir que un usuario:
1) consulte productos,  
2) cree una orden,  
3) realice el pago (pasarela),  
4) envíe la orden a cocina,  
5) dispare notificaciones,  
manteniendo **consistencia eventual**, trazabilidad y resiliencia.

### 1.1 Arquitectura completa:
![Project Architecture](resources/img/Architecture.webp)


---

## 2 - Componentes principales del sistema

### 2.1 Funciones principales (Infraestructura / Plataforma)

#### A) Discovery Service (Service Registry)
**Qué hace:**
- Registro y descubrimiento dinámico de microservicios.
- Permite que Gateway/GraphQL y servicios internos localicen instancias sin hardcodear URLs.

**Por qué existe aquí:**
- Facilita escalamiento horizontal y entornos dinámicos (varias instancias por servicio).

---

#### B) API Gateway
**Qué hace:**
- Punto de entrada único para tráfico HTTP.
- Enrutamiento hacia microservicios.
- Cross-cutting concerns:
  - autenticación/validación inicial de token
  - rate limiting (opcional)
  - logs, headers de tracing, CORS
  - reescritura de rutas

**Rol recomendado:**
- Recibir tráfico externo (si GraphQL no es el único punto de entrada).
- Proteger y estandarizar accesos.

---

#### C) GraphQL Gateway (BFF para el Kiosko)
**Qué hace:**
- Provee un **contrato único** al frontend (queries + mutations).
- Orquesta llamadas a microservicios para “componer” respuestas.
- Reduce chattiness del frontend (una llamada GraphQL puede resolver varias lecturas).

**Qué NO debe hacer:**
- No debe implementar la SAGA.
- No debe sostener lógica transaccional distribuida.
- Solo dispara operaciones (“mutation”) y consulta estados (“query”).

---

### 2.2 Microservicios (Dominio)

#### 1) Product Service → **DB_PRODUCT (PostgreSQL)**
**Responsabilidad:**
- Catálogo de productos: alta/baja/cambios (si aplica), consulta y disponibilidad.
- Exponer endpoints internos (REST) o RPC-like para:
  - listar productos
  - obtener detalle por id
  - validar existencia/precio (si lo requiere Order)

**Datos típicos:**
- `Product(id, name, description, price, active, category, imageUrl, stock?)`

**Eventos (opcional):**
- `ProductUpdated`, `ProductPriceChanged`

---

#### 2) Order Service (SAGA Orquestada) → **DB_ORDER (PostgreSQL)**
**Responsabilidad:**
- Fuente de verdad del proceso de pedido.
- Define el **ciclo de vida de la orden**.
- Contiene el **orquestador SAGA**, controlando pasos y compensaciones.
- Publica eventos al broker en cada transición relevante.

**Datos típicos:**
- `Order(id, customerRef, items[], total, status, createdAt, updatedAt, paymentRef?)`

**Estados típicos:**
- `CREATED`
- `PENDING_PAYMENT`
- `PAID`
- `CONFIRMED`
- `CANCELLED`
- `IN_KITCHEN`
- `READY`
- `COMPLETED`
- `FAILED`

**Por qué Order orquesta:**
- El dominio de “orden” es el agregador natural del flujo.
- Facilita auditoría y control transaccional distribuido.

---

#### 3) Payment Service → **DB_PAYMENT (PostgreSQL) + Pasarela de pagos**
**Responsabilidad:**
- Manejar cobros, autorizaciones, cancelaciones y reembolsos.
- Integración con pasarela de pagos (real o simulada).
- Mantener estado del pago y su trazabilidad.

**Datos típicos:**
- `Payment(id, orderId, amount, method, status, providerRef, createdAt)`

**Estados de pago:**
- `INITIATED`
- `AUTHORIZED`
- `CAPTURED`
- `FAILED`
- `REFUNDED`
- `CANCELLED`

**Eventos:**
- `PaymentAuthorized`
- `PaymentFailed`
- `PaymentRefunded`

---

#### 4) Kitchen Service → **DB_KITCHEN (PostgreSQL)**
**Responsabilidad:**
- Crear y gestionar tickets de cocina.
- Procesar órdenes confirmadas.
- Consumir eventos generados por la SAGA.

**Datos típicos:**
- `KitchenTicket(id, orderId, items, status, createdAt, updatedAt)`

**Estados:**
- `RECEIVED`
- `PREPARING`
- `READY`
- `REJECTED`

**Eventos:**
- `KitchenTicketCreated`
- `KitchenOrderReady`
- `KitchenRejected`

---

#### 5) Notification Service → **DB_NOTIFICATION (recomendado)**
**Responsabilidad:**
- Enviar notificaciones (email/SMS/push).
- Consumir eventos del broker.
- Manejar reintentos e idempotencia.

**Datos típicos:**
- `Notification(id, orderId, type, target, status, attempts, lastError, createdAt)`

**Estados:**
- `PENDING`
- `SENT`
- `FAILED`
- `RETRYING`

---
### 2.3 Entorno de Microservicios
![Project Architecture](resources/img/Architecture.webp)

---

## 3 - Tecnologías definidas

### Backend
- Java + Spring Boot
- Arquitectura Hexagonal (Ports & Adapters)
- PostgreSQL (una DB por microservicio)
- RabbitMQ
- SAGA Orquestada
- GraphQL Gateway (BFF)
- API Gateway
- Discovery Service 

![Project Architecture](resources/img/BackTechnologies.webp)

### Recomendadas (enterprise)
- OpenTelemetry
- Centralized Logging (ELK / Loki / Splunk)
- Spring Boot Actuator
- Resilience4j
- Flyway / Liquibase
- Docker / Docker Compose
- CI/CD

---

## 4 - Arquitectura: Hexagonal

### 4.1 Dominio
- Entidades
- Value Objects
- Reglas de negocio
- Eventos de dominio

### 4.2 Application
- Casos de uso
- Orquestación (SAGA en Order Service)

### 4.3 Ports
- Inbound ports (Use Cases)
- Outbound ports (Repositorios, Publishers, Clients)

### 4.4 Adapters
- Inbound: REST, GraphQL, Rabbit Listeners
- Outbound: JPA, Rabbit Producers, APIs externas

---

## 5 - Comunicación y eventos (RabbitMQ)

### 5.1 Modelo
- HTTP/REST: comandos y queries
- RabbitMQ: eventos asíncronos

### 5.2 Principios
- Idempotencia
- CorrelationId
- Dead Letter Queues
- Retry strategy

### 5.3 Envelope de evento
- eventId
- type
- occurredAt
- correlationId
- orderId
- version
- payload

---

## 6 - Flujo completo del programa

1) Cliente (kiosko) → GraphQL Gateway  
2) Consulta productos  
3) Crea orden  
4) Order Service inicia SAGA  
5) Payment procesa pago  
6) Order confirma o cancela  
7) Kitchen procesa  
8) Notification notifica  
9) Cliente consulta estado

---

## 7 - SAGA

### 7.1 Happy Path
- Create Order
- Authorize Payment
- Confirm Order
- Kitchen Process
- Notify

### 7.2 Failure Path
- PaymentFailed → CancelOrder
- Timeout → Retry / Cancel
- KitchenRejected → Refund / Cancel
- NotificationFailed → Retry / DLQ

---

## 8 - Bases de datos

- DB_PRODUCT
- DB_ORDER
- DB_PAYMENT
- DB_KITCHEN
- DB_NOTIFICATION

### Outbox Pattern
- Persistir estado + evento en la misma transacción
- Worker publica a RabbitMQ

---

## 9 - API y contratos

### GraphQL
**Queries**
- products
- order(id)
- ordersByCustomer

**Mutations**
- createOrder
- payOrder
- cancelOrder

---

## 10 - Seguridad

- JWT
- Autorización por roles
- Comunicación interna segura
- Gateway: CORS, rate limit

---

## 11 - Observabilidad

- Logs estructurados
- Trazas distribuidas
- Métricas
- Actuator endpoints

---

## 12 - Entorno y despliegue

### Local
- Docker Compose
- Postgres
- RabbitMQ
- Microservicios

### Variables
- DB_*
- RABBIT_*
- JWT_*

---

## 13 - Pendientes por definir

1) Estados finales de Order y Payment  
2) Contratos finales de eventos  
3) Política de reintentos y DLQ  
4) Compensaciones  
5) Estrategia de consistencia  
6) Idempotencia  
7) Esquema GraphQL final
