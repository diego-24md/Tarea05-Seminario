# Tarea 5 — Seminario

Aplicación web desarrollada con HTML, CSS y JavaScript puro que integra tres módulos: consulta de personas por DNI, consulta de empresas por RUC y visualización de datos mediante gráficos estadísticos.

---

## Módulos

### 1. Búsqueda de persona por DNI
Permite consultar los datos personales de un ciudadano peruano ingresando su número de DNI (8 dígitos). Conecta con la API de **Decolecta**.

**Archivo:** `busqueda-dni.html`

### 2. Búsqueda de empresa por RUC
Permite consultar los datos de una empresa o persona jurídica ingresando su RUC (11 dígitos). Conecta con la API de **Decolecta**.

**Archivo:** `busqueda-empresa.html`

### 3. Gráficos estadísticos
Visualización de datos mediante dos gráficos generados con **Chart.js**:

- **Gráfico 1 (barras):** Muestra el índice de popularidad de 5 lenguajes de programación. Los valores se ingresan manualmente mediante 5 cajas de texto y el gráfico se actualiza en tiempo real.
- **Gráfico 2 (líneas):** Muestra la actividad diaria de usuarios a lo largo de la semana. Los datos se leen desde un archivo `datos.json` externo y se cargan automáticamente al abrir la página.

**Archivos:** `graficos.html`, `datos.json`

---

## Configuración

### API Key
Los módulos de búsqueda requieren una API Key válida de [Decolecta](https://decolecta.com). Reemplaza el valor de la constante `API_KEY` en cada archivo:

```javascript
const API_KEY = 'TU_API_KEY_AQUI';
```

### Archivo datos.json
El gráfico 2 lee sus datos desde `datos.json`. Puedes modificar los valores directamente en ese archivo:

```json
{
  "dias": ["Lunes","Martes","Miércoles","Jueves","Viernes","Sábado","Domingo"],
  "usuarios_activos": [120, 145, 160, 155, 190, 210, 95],
  "sesiones_totales": [200, 230, 275, 260, 310, 340, 150]
}
```

## Cómo usar

1. Clona o descarga el proyecto en tu computadora.
2. Abre la carpeta con **Visual Studio Code**.
3. Instala la extensión **Live Server** si no la tienes.
4. Haz clic derecho sobre cualquier `.html` → *Open with Live Server*.
5. Navega entre los módulos desde el navegador.