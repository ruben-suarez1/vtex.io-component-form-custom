# Component Custom Form (VTEX IO)

Este componente fue desarrollado para extender funcionalidades específicas de una tienda **VTEX IO**, permitiendo crear **formularios dinámicos y configurables desde el Site Editor**, con validación, persistencia en Master Data y manejo de estados (loading, error, éxito).

Su propósito es brindar una solución **reutilizable, flexible y fácilmente integrable** para campañas, registros promocionales o formularios personalizados.

---

## 📌 Información del componente

- **Nombre:** `component-custom-form`
- **Vendor:** `asylummarketing`
- **Versión:** `0.0.1`
- **Componente principal:** `customForm`
- **Tipo de comportamiento:** `form-submit`
- **Builders:** `react 3.x`, `store 0.x`, `docs 0.x`

---

## 🧩 Instalación

```bash
vtex install asylummarketing.component-custom-form
```

---

## 🚀 Uso en bloques

```json
{
  "component-custom-form": {
    "component": "customForm"
  }
}
```

Inserta este bloque en el template deseado desde el Site Editor.

---

## ⚙️ Props disponibles

Configurables desde el **Site Editor** gracias al `schema`.

| Prop | Tipo | Descripción | Default |
|------|------|-------------|---------|
| `entity` | string | Acrónimo de la entidad Master Data | FE |
| `logo` | string | URL del logo | - |
| `text` | string | Texto superior | - |
| `subtitle` | string | Subtítulo | - |
| `italicSubtitle` | boolean | Subtítulo en cursiva | false |
| `fields` | array | Campos dinámicos | [] |
| `termsText` | string | Texto de términos | Acepto política... |
| `promoCode` | string | Código promocional | F455GF |
| `successText` | string (HTML) | Texto de éxito | Texto por defecto |
| `submitButtonText` | string | Texto botón | Registrarse |
| `cancelText` | string | Texto cancelar | ¡Gracias, NO deseo participar! |
| `cancelUrl` | string | URL cancelar | / |

---

## 🧠 Lógica Interna

1. Renderiza campos dinámicos según `fields`.
2. Valida correos duplicados en Master Data.
3. Guarda el registro vía API REST.
4. Maneja estados de loading, error y éxito.
5. Flujo completo sin recarga de página.

---

## 🎨 Estilos

El componente usa **CSS Modules** (`formCss.css`) para encapsular estilos y facilitar personalización.

---

## 🧪 Dependencias

```json
{
  "vtex.css-handles": "0.x",
  "vtex.styleguide": "9.x"
}
```

La entidad de Master Data debe existir previamente.

---

## 🧑‍💻 Autor

Desarrollado por Rubén Darío Suárez  
📧 [rsuarez@asylummarketing.com](mailto:rsuarez@asylummarketing.com)

---

## 📄 Licencia

MIT
