# ContaHub

![ContaHub](docs/hero.png)

**Automatización contable conectada a ARCA/AFIP.** Plataforma SaaS multi-tenant que
le permite a un estudio contable gestionar la situación fiscal de toda su cartera de
clientes desde un solo panel, con un portal de marca propia donde cada cliente ve su
información en tiempo real.

> Producto comercial, en producción y gestionando estudios reales (30+ clientes por
> estudio). Este repositorio es una **descripción técnica del proyecto** — el código
> fuente es privado.

---

## El problema

Un estudio contable pierde horas en tareas mecánicas y de bajo valor:

- Entrar a ARCA con la clave fiscal de cada cliente, uno por uno, para mirar una sola posición.
- Cruzar a mano débito, crédito, retenciones y percepciones para saber cuánto se paga de IVA.
- Enterarse **tarde** de una deuda en cuentas tributarias o de una recategorización.
- No tener un lugar donde mostrarle al cliente cómo viene su situación.

Cada cliente nuevo es más horas de la misma tarea repetitiva. El estudio no puede
crecer sin sumar horas de trabajo operativo.

## La solución

ContaHub se conecta a ARCA/AFIP y sincroniza, por cada cliente:

- **Posición de IVA** — ventas vs. compras, débito y crédito fiscal, saldo a pagar o a
  favor, con retenciones y percepciones (RG 216/767) ya aplicadas.
- **Monotributo** — categoría, facturación acumulada de los últimos 12 meses, % del
  límite y fecha de próxima recategorización.
- **Cargas sociales y deuda** — F931 (SUSS) y el Sistema de Cuentas Tributarias:
  deudas, capital vencido y vencimientos.
- **Alertas automáticas** — saldo de IVA a pagar, deuda en SCT, facturación cerca del
  límite, recategorización inminente, obligaciones impagas.
- **Portal del cliente** — cada cliente entra a un portal con la marca del estudio y ve
  su facturación, su posición fiscal y sus vencimientos en tiempo real.

El trabajo repetitivo lo hace la plataforma: el estudio suma clientes sin sumar horas.

## El producto

**Panel del estudio** — toda la cartera en una pantalla: estado de pago, facturación
acumulada de 12 meses, porcentaje del límite de monotributo, alertas y última
sincronización de cada cliente.

![Panel del estudio](docs/panel-admin.png)

<sub>Captura del panel con los datos de los clientes anonimizados.</sub>

---

## Arquitectura

El sistema está compuesto por dos servicios desplegados de forma independiente,
conectados por un canal de sincronización propio:

```
┌──────────────────────────────┐         ┌──────────────────────────────┐
│   Panel del estudio (app)    │  push   │   Portal del cliente          │
│   FastAPI + PostgreSQL       │ ──────► │   (marca del estudio)         │
│   - Multi-tenant             │  sync   │   - Solo lectura              │
│   - Scheduler de alertas     │         │   - Vista en tiempo real      │
│   - Sincronización ARCA/AFIP │         └──────────────────────────────┘
└──────────────┬───────────────┘
               │ (automatización segura)
               ▼
        ARCA / AFIP
```

- **Backend / Panel** — API en FastAPI sobre PostgreSQL, multi-tenant (superadmin →
  estudios → clientes). Incluye un *scheduler* que corre las sincronizaciones y dispara
  las alertas de vencimientos, y un módulo de automatización que obtiene los datos
  fiscales desde ARCA/AFIP.
- **Portal del cliente** — vista de solo lectura, personalizada con la identidad de cada
  estudio, alimentada por un mecanismo de *push* que mantiene la información sincronizada.
- **Notificaciones** — alertas web push antes de cada vencimiento.

![Arquitectura](docs/arquitectura.png)

## Stack

| Capa | Tecnologías |
|------|-------------|
| **Backend** | Python · FastAPI · SQLAlchemy 2.0 · Pydantic v2 |
| **Base de datos** | PostgreSQL |
| **Automatización** | Playwright (integración con ARCA/AFIP) |
| **Tareas programadas** | APScheduler (sincronización y alertas) |
| **Auth & seguridad** | JWT · bcrypt · cifrado AES con `cryptography` |
| **Notificaciones** | Web Push (`pywebpush`) |
| **Frontend** | HTML / CSS / JavaScript · PWA (panel, portal del cliente, superadmin) |
| **Infra** | Docker · Render · PostgreSQL gestionado |

## Seguridad

La aplicación maneja datos sensibles (claves fiscales), así que la seguridad es un
requisito de diseño, no un agregado:

- **Claves fiscales cifradas con AES-256** en reposo.
- **Nada se ejecuta contra ARCA sin orden explícita** del estudio: generar un VEP o
  bajar una constancia es siempre una acción deliberada, nunca automática sin consentimiento.
- Autenticación con JWT y hashing de contraseñas con bcrypt.
- Aislamiento multi-tenant: cada estudio y cada cliente solo accede a sus propios datos.
- Rotación de la clave de cifrado soportada como procedimiento operativo.

![Seguridad](docs/seguridad.png)

---

## Estado del proyecto

ContaHub es un **producto comercial en producción**. Se adapta a cada estudio: sus
impuestos, su marca y sus procesos.

El código fuente es privado por tratarse de un producto en el mercado. Este repositorio
existe para documentar el problema, la arquitectura y las decisiones técnicas detrás del
proyecto.

## Contacto

**Nicolás Díaz**
📧 nicolasdiiaz0@gmail.com

---

<sub>© Nicolás Díaz. Todos los derechos reservados. El código fuente, los diseños y la
lógica de negocio de ContaHub son propiedad del autor y no se distribuyen bajo licencia
de código abierto.</sub>
