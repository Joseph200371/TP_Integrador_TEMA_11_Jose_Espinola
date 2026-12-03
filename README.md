# Trabajo Práctico Integrador (TPI) - Tecnicatura Superior en Redes y Ciberseguridad

Este repositorio contiene la solución completa del **Trabajo Práctico Integrador (TPI)** para la materia de Programación para Dispositivos de Comunicaciones. El proyecto consiste en un sistema de gestión y análisis de eventos/registros desarrollado en Python, con soporte de persistencia de datos, validaciones robustas y un módulo de visualización estadística avanzado utilizando **Matplotlib**.

---

## 🛠️ Características Principales

* **CRUD Completo**: Creación, consulta (listado), modificación y eliminación lógica/física de registros.
* **Persistencia de Datos**: Almacenamiento continuo que garantiza la integridad de los datos entre ejecuciones del sistema.
* **Carga Automática de Datasets**: Función integrada para la generación y **acumulación correlativa** de registros de prueba (evitando la pérdida de datos previos).
* **Validaciones Robustas**: Control estricto de entradas del usuario (validación de formatos de fechas, datos requeridos y tipos numéricos).
* **Módulo de Visualización Gráfica**:
  * **Gráficos Individuales**:
    * Gráfico de Torta (Distribución por categorías/lugares - Ejemplo de Cátedra).
    * Gráfico de Barras (Frecuencia de registros - Ejemplo de Cátedra).
    * Gráfico de Líneas Temporales con `datetime` (Evolución de eventos en el tiempo - Módulo Investigado).
    * Histograma de Dispersión / Distribución de Longitud de Notas (Módulo Investigado).
  * **Panel 2x2 (Subplots)**: Dashboard integrado que reúne en un solo lienzo interactivo las cuatro métricas estadísticas clave.

---

## 📁 Estructura del Proyecto

```text
├── main.py                # Punto de entrada y menú principal interactivo
├── datos/                 # Carpeta de persistencia (archivos de datos)
├── modulos/
│   ├── crud.py            # Funciones de Alta, Baja, Lectura y Modificación
│   ├── dataset.py         # Generación y acumulación de registros de prueba
│   ├── validaciones.py    # Módulo de validación de datos e inputs
│   └── graficos.py        # Módulo de visualización con Matplotlib (Individuales y Panel 2x2)
└── README.md              # Documentación del proyecto
```

---

## 🚀 Requisitos e Instalación

### Requisitos Previos
* Python 3.8 o superior.
* Librería `matplotlib` instalada.

### Instalación de Dependencias
Ejecuta el siguiente comando en la terminal para instalar la librería de gráficos requerida:

```bash
pip install matplotlib
```

---

## 💻 Uso del Sistema

1. **Clonar o descargar el repositorio**:
   ```bash
   git clone <URL_DEL_REPOSITORIO>
   cd <NOMBRE_DEL_PROYECTO>
   ```

2. **Ejecutar la aplicación**:
   ```bash
   python main.py
   ```

3. **Navegación**: Utiliza las opciones numéricas en la consola para interactuar con el menú principal, administrar tus datos o desplegar los paneles de visualización gráfica.

---

## 👨‍💻 Autor

* **José Espinola** - *TÉCNICO SUPERIOR EN ANÁLISIS DE SISTEMAS (Entrega Libre)*
