# WARNING Indumentaria — E-commerce en Producción + Demo Streetwear

> **Caso puente triple:** Software Backend Python/Django · Ciberseguridad / AppSec en Producción · Dirección Visual Streetwear  
> **Sitio real en producción:** [warning.com.ar](https://warning.com.ar)  
> **Demo visual streetwear (GitHub Pages):** [migueltejada86.github.io/warning-ecommerce](https://migueltejada86.github.io/warning-ecommerce/)

---

## Qué contiene este repositorio

Este repositorio aloja el **prototipo visual streetwear estático** (HTML/CSS/JS autocontenido, mobile-first, estética negro/amarillo de alto contraste) diseñado para **WARNING Indumentaria** (Alta Gracia, Córdoba, Argentina), que acompaña al **sistema e-commerce completo en producción** corriendo en [`warning.com.ar`](https://warning.com.ar).

### Funcionalidades visibles en la demo pública
- Identidad visual streetwear (*"VESTITE DISTINTO"*), countdown de drops (*Drop Viernes 20 h*) y curaduría de catálogo.
- Carrito interactivo, favoritos, filtros por estilo, guía de talles, preguntas frecuentes, club VIP y ubicación de local físico (*Carignani 493, Alta Gracia*).

---

## Arquitectura del sistema real en producción (`warning.com.ar`)

El e-commerce productivo fue diseñado, construido y desplegado end-to-end como código privado comercial con foco en **estabilidad operativa y seguridad aplicativa (AppSec)**:

- **Backend & Base de datos:** Python · **Django** · **PostgreSQL**
- **Infraestructura:** Linux VPS · **Gunicorn + Nginx** con TLS/SSL
- **Pagos & Logística:** Checkout integrado con **Mercado Pago + Webhooks** (validación y trazabilidad de estados de pago), envíos por retiro en local, cadete por zonas y **Correo Argentino** por peso y provincia
- **Operación comercial real:** Roles diferenciados (`normal` / `VIP`) y módulo de **ventas presenciales en local con lector de código de barras** conectado al mismo stock
- **Controles AppSec aplicados (OWASP):** Protección contra **CSRF**, **XSS** y **SQL Injection**, validación estricta de formularios/inputs, gestión endurecida de sesiones y roles, y **auditoría de logs** de operaciones y webhooks

---

## Ejecución local de la demo

Al ser un prototipo estático autocontenido, no requiere dependencias ni build step:

```bash
git clone https://github.com/Migueltejada86/warning-ecommerce.git
cd warning-ecommerce
# Abrir index.html en el navegador o servir localmente:
python3 -m http.server 8000
```

---

## Autor y ecosistema

Desarrollado por **Miguel Ángel Tejada** — *Visuals, Beats & Systems* (Alta Gracia, Córdoba, Argentina).

- **Hub oficial & 4 CVs en PDF:** [migueltejada.dev](https://migueltejada.dev)
- **LinkedIn:** [linkedin.com/in/migueltejada86](https://linkedin.com/in/migueltejada86)
- **GitHub:** [github.com/Migueltejada86](https://github.com/Migueltejada86)
