# Reto JMeter - Pruebas de Carga

Proyecto de pruebas de carga implementado con Apache JMeter 5.6.3 para evaluar el rendimiento del endpoint de login de FakestoreAPI.

## Información General

- **Framework**: Apache JMeter 5.6.3
- **Tipo de Prueba**: Pruebas de Carga
- **API Objetivo**: FakestoreAPI (Login Endpoint)
- **Autor QA**: Ginger Sipion

## Estructura del Proyecto

```
retoJMeter-BID/
├── Archivos/           # Documentación y conclusiones
│   ├── conclusiones.txt
│   ├── InformeResultados.docx
│   └── README.txt
├── Proyectos/          # Scripts JMeter y configuraciones
│   ├── login_test.jmx
│   ├── users.csv
│   ├── summary.csv
│   └── report_folder/
└── Reportes/           # Reportes generados
    ├── report_folder/
    └── summary.csv
```

## Objetivos de las Pruebas

- Evaluar tiempos de respuesta bajo carga sostenida
- Validar tasa de error menor al 3%
- Medir throughput objetivo de 20 TPS
- Analizar comportamiento del endpoint de autenticación

## Requisitos

- Java JDK 11 o superior
- Apache JMeter 5.6.3
- Conexión a internet para acceder a FakestoreAPI

## Ejecución Rápida

```bash
# Modo línea de comandos
jmeter -n -t Proyectos/login_test.jmx -l summary.csv -e -o ./report_folder
```

## Métricas Evaluadas

- Throughput (TPS)
- Tiempo de respuesta promedio
- Percentiles 90, 95, 99
- Tasa de error
- Estabilidad bajo carga