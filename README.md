# Payway SDK JavaScript

![banner](./docs/img/payway-banner.png)

Módulo de conexión con el gateway de pago **Payway**.

> [!IMPORTANT]
> ### 📘 La documentación completa está en el portal de Payway
> Este README es solo una introducción. Ahí vas a encontrar guías de integración, ejemplos y la referencia completa de la API.
>
> ### 👉 [Ir a la documentación del SDK JavaScript](https://documentacion-ventasonline.payway.com.ar/docs/sdk-s/sg6ypruvmkn7m-sdk-java-script)

---

## ⚙️ Cómo funciona

La **SDK JavaScript** se integra en el checkout del comercio, del lado del frontend. Muestra un formulario de pago, toma los datos de la tarjeta y genera un **token de pago** con la API Key pública, sin que los datos sensibles pasen por el servidor del comercio.

Permite generar tokens:

- Con datos de tarjeta
- Con una tarjeta tokenizada
- Para pagos offline

También incluye el **device fingerprint** para la integración con Cybersource.

### 🔗 Se complementa con un SDK de backend

El token generado se envía al backend del comercio, que procesa el pago con alguno de los SDKs de backend: **Java**, **PHP**, **.NET** o **Node.js**.

Usar la SDK JavaScript es **opcional**: los SDKs de backend también pueden generar el token por su cuenta.

| Modalidad | Generación del token | Procesamiento del pago |
|---|---|---|
| **Con formulario en el frontend** | SDK JavaScript | SDK de backend |
| **Solo backend** | SDK de backend | SDK de backend |

---

## 🛟 Soporte

| Horario | Alcance |
|---|---|
| Lunes a viernes, de 9 a 18 h | Soporte técnico, atención comercial y soporte transaccional |
| Fuera de horario | Control de red |

- 📞 **Teléfono:** +54 11 4379 3460
- ✉️ **Implementaciones:** integraciones-ventasonline@payway.com.ar
- 🚨 **Control de red** (si hay una disrupción transaccional): controldered@payway.com.ar

---

<p align="center">
  <a href="https://documentacion-ventasonline.payway.com.ar/docs/sdk-s/sg6ypruvmkn7m-sdk-java-script">
    <img src="https://img.shields.io/badge/Documentaci%C3%B3n%20SDK%20JavaScript-Ir%20al%20portal%20%E2%86%92-00A3E0?style=for-the-badge" alt="Documentación SDK JavaScript">
  </a>
</p>
