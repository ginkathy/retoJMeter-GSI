# Pruebas de API – FakestoreAPI (Login Endpoint)

Este proyecto contiene una **prueba de carga de API** implementada con **Apache JMeter 5.6.3**, enfocada en evaluar el rendimiento y la estabilidad del endpoint de **login** de FakestoreAPI.

---

## Información general

- **Endpoint probado:** https://fakestoreapi.com/auth/login  
- **Tipo de prueba:** Prueba de carga  
- **Framework:** Apache JMeter 5.6.3  
- **Autor QA:** Ginger Sipion

---

## Objetivo

Evaluar el comportamiento del endpoint de autenticación bajo carga sostenida, validando:

- Tiempos de respuesta aceptables (≤ 1.5 segundos)
- Tasa de error menor al 3%
- Throughput alcanzado frente a un objetivo de referencia de 20 TPS

---

## Requisitos previos

Antes de ejecutar el proyecto, asegúrate de contar con lo siguiente:

1. **Software requerido**
   - Java JDK 11 o superior
   - Apache JMeter 5.6.3 (instalado y configurado en las variables de entorno)
   - Opcional: Editor o IDE para visualizar archivos `.jmx` (VS Code, Notepad++, etc.)

2. **Clonar el repositorio**
   ```bash
   git clone https://github.com/ginkathy/retoJMeter-GSI.git
   ```

---

## Instrucciones de ejecución

### Ejecución en modo GUI

1. Abrir Apache JMeter.
2. Cargar el archivo `login_test.jmx`, ubicada en la carpeta proyectos.
3. Presionar el botón **Start** para ejecutar la prueba.

### Ejecución en línea de comandos

Desde la raíz del proyecto:

```bash
jmeter -n -t login_test.jmx -l summary.csv -e -o ./report_folder
```

---

## Resultados generados

Al finalizar la ejecución se generan automáticamente:

- **Archivo JTL:** `summary.csv`
- **Reporte HTML:** `report_folder/index.html`

El reporte HTML permite analizar métricas como:

- Throughput
- Tiempos de respuesta
- Errores
- Percentiles y gráficos de rendimiento

---

## Estructura del proyecto

```
JMETER-GSI/proyecto/
│
├── login_test.jmx        # Script JMeter para el endpoint de login
├── summary.csv       # Resultados de la ejecución
├── users.csv			#Lista de usuarios para prueba de carga
├── report_folder/         # Reporte HTML generado por JMeter
│   └── index.html
```

---

