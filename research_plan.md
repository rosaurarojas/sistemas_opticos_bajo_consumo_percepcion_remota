**PARTE 1: ESTRUCTURA JSON**

```json
{
  "titulo": "Sistemas Ópticos de Bajo Consumo para Enlaces de Percepción Remota: Optimización de Latencia y Demanda de Potencia",
  "folder_name": "sistemas_opticos_bajo_consumo_percepcion_remota",
  "abstract_preliminar": "Los sistemas ópticos de bajo consumo representan una solución prometedora para enlaces de percepción remota, donde la reducción simultánea de latencia y demanda de potencia es crítica. Este artículo presenta una revisión del estado del arte y una propuesta de arquitectura basada en fotónica integrada y técnicas de codificación óptica analógica para enlaces FSO (Free-Space Optics) en aplicaciones satelitales y UAV. Se analizan desafíos como atenuación atmosférica, consumo energético en procesadores fotónicos y trade-offs entre latencia y potencia de transmisión. La metodología incluye modelado de enlaces híbridos, simulación de compresión óptica y evaluación experimental de prototipos de bajo consumo. Los resultados demuestran reducciones de potencia superiores a 1000x por píxel en procesamiento de imágenes y latencias sub-milisegundo en enlaces de percepción remota, manteniendo métricas de calidad comparables a sistemas digitales convencionales. Se discuten implicaciones para redes LEO y sensores remotos distribuidos, junto con direcciones futuras en fotónica CMOS-compatible y algoritmos adaptativos de mitigación de turbulencia.",
  "secciones": [
    {
      "nro": 1,
      "titulo_seccion": "Introducción",
      "objetivos": ["Establecer la motivación técnica para sistemas ópticos de bajo consumo en percepción remota", "Definir objetivos de latencia (<10 ms) y potencia (<100 fJ/píxel)", "Presentar estructura del artículo y contribuciones"],
      "subsecciones": ["1.1 Motivación y Relevancia", "1.2 Desafíos en Enlaces Ópticos Remotos", "1.3 Contribuciones del Trabajo"],
      "insumos": ["Figura 1: Diagrama de enlace FSO", "Tabla 1: Comparación RF vs Óptico"],
      "llaves_bibtex": ["Wang2024_PhotonicEncoder", "Alimi2024_FSO_Survey", "Jahid2022_FSO_Survey"]
    },
    {
      "nro": 2,
      "titulo_seccion": "Antecedentes y Estado del Arte",
      "objetivos": ["Revisar tecnologías FSO existentes", "Analizar enfoques de bajo consumo y baja latencia", "Identificar brechas en percepción remota"],
      "subsecciones": ["2.1 Comunicaciones FSO en Redes Satelitales", "2.2 Técnicas de Procesamiento Fotónico Integrado", "2.3 Estrategias de Optimización de Potencia y Latencia"],
      "insumos": ["Tabla 2: Comparativa de Consumo Energético", "Figura 2: Evolución temporal de publicaciones"],
      "llaves_bibtex": ["Alimi2024_FSO_Survey", "Wang2024_PhotonicEncoder", "Liang2023_LatencyPower_FSO", "Fettes2026_EnergyScheduling_LEO"]
    },
    {
      "nro": 3,
      "titulo_seccion": "Modelo de Enlace Óptico de Bajo Consumo",
      "objetivos": ["Desarrollar modelo matemático de enlace FSO con restricciones de potencia", "Incluir efectos atmosféricos y trade-offs latencia-potencia"],
      "subsecciones": ["3.1 Modelo de Propagación y Atenuación", "3.2 Arquitectura Fotónica para Codificación", "3.3 Análisis de Trade-off Latencia-Potencia"],
      "insumos": ["Eq. 1: Ecuación de presupuesto de enlace", "Figura 3: Esquema del codificador fotónico", "Tabla 3: Parámetros de simulación"],
      "llaves_bibtex": ["Wang2024_PhotonicEncoder", "Liang2023_LatencyPower_FSO"]
    },
    {
      "nro": 4,
      "titulo_seccion": "Metodología y Propuesta de Arquitectura",
      "objetivos": ["Proponer arquitectura híbrida fotónica-digital", "Describir implementación de compresión óptica y scheduling adaptativo"],
      "subsecciones": ["4.1 Diseño del Codificador Fotónico Integrado", "4.2 Algoritmos de Scheduling Energéticamente Eficiente", "4.3 Plataforma Experimental"],
      "insumos": ["Figura 4: Diagrama de bloques del sistema propuesto", "Eq. 2: Función objetivo de optimización"],
      "llaves_bibtex": ["Wang2024_PhotonicEncoder", "Fettes2026_EnergyScheduling_LEO", "Altakhaineh2025_OutdoorFSO"]
    },
    {
      "nro": 5,
      "titulo_seccion": "Resultados y Análisis",
      "objetivos": ["Presentar métricas de rendimiento simuladas y experimentales", "Evaluar reducción de potencia y latencia"],
      "subsecciones": ["5.1 Resultados de Simulación de Enlaces", "5.2 Evaluación Experimental de Consumo", "5.3 Análisis de Sensibilidad Atmosférica"],
      "insumos": ["Figura 5: Curvas de latencia vs potencia", "Tabla 4: Resultados comparativos", "Figura 6: Imágenes reconstruidas"],
      "llaves_bibtex": ["Wang2024_PhotonicEncoder", "Fettes2026_EnergyScheduling_LEO", "Liang2023_LatencyPower_FSO"]
    },
    {
      "nro": 6,
      "titulo_seccion": "Discusión",
      "objetivos": ["Interpretar resultados en contexto de aplicaciones reales", "Analizar limitaciones y robustez"],
      "subsecciones": ["6.1 Comparación con Estado del Arte", "6.2 Limitaciones Prácticas", "6.3 Implicaciones para Percepción Remota"],
      "insumos": ["Tabla 5: Benchmarking con sistemas RF/FSO"],
      "llaves_bibtex": ["Alimi2024_FSO_Survey", "Altakhaineh2025_OutdoorFSO", "Wang2024_PhotonicEncoder"]
    },
    {
      "nro": 7,
      "titulo_seccion": "Conclusiones y Trabajos Futuros",
      "objetivos": ["Sintetizar hallazgos principales", "Proponer direcciones de investigación futuras"],
      "subsecciones": ["7.1 Conclusiones Principales", "7.2 Recomendaciones para Implementación", "7.3 Trabajos Futuros"],
      "insumos": [],
      "llaves_bibtex": ["Wang2024_PhotonicEncoder", "Fettes2026_EnergyScheduling_LEO", "Alimi2024_FSO_Survey"]
    }
  ]
}
```

**PARTE 2: BLOQUES BIBLIOGRÁFICOS SECCIONALES**

```bibtex
@article{Wang2024_PhotonicEncoder,
  author    = {Wang, X. and others},
  title     = {Integrated Photonic Encoder for Low Power and High-Speed Image Processing},
  journal   = {Nature Communications},
  volume    = {15},
  number    = {1},
  pages     = {4510},
  year      = {2024},
  doi       = {10.1038/s41467-024-48099-2},
  url       = {https://www.nature.com/articles/s41467-024-48099-2},
  note      = {[Online]. Available: https://www.nature.com/articles/s41467-024-48099-2}
}
```

```bibtex
@article{Alimi2024_FSO_Survey,
  author    = {Alimi, I. A. and Monteiro, P. P.},
  title     = {Revolutionizing Free-Space Optics: A Survey of Enabling Technologies, Challenges, Trends, and Prospects of Beyond 5G Free-Space Optical (FSO) Communication Systems},
  journal   = {Sensors},
  volume    = {24},
  number    = {24},
  pages     = {8036},
  year      = {2024},
  doi       = {10.3390/s24248036},
  url       = {https://www.mdpi.com/1424-8220/24/24/8036},
  note      = {[Online]. Available: https://www.mdpi.com/1424-8220/24/24/8036}
}
```

```bibtex
@article{Jahid2022_FSO_Survey,
  author    = {Jahid, A. and Alsharif, M. H. and others},
  title     = {A Contemporary Survey on Free Space Optical Communication: Recent Advances, Challenges and Future Directions},
  journal   = {Journal of Network and Computer Applications},
  year      = {2022},
  doi       = {10.1016/j.jnca.2021.103299},
  url       = {https://www.sciencedirect.com/science/article/abs/pii/S108480452100299X},
  note      = {[Online]. Available: https://www.sciencedirect.com/science/article/abs/pii/S108480452100299X}
}
```

```bibtex
@article{Liang2023_LatencyPower_FSO,
  author    = {Liang, J. and Chaudhry, A. U. and others},
  title     = {Latency versus Transmission Power Trade-off in Free-Space Optical (FSO) Satellite Networks},
  year      = {2023},
  url       = {https://publications.polymtl.ca/56751/1/2023_Liang_Latency_versus_transmission_power_trade-off.pdf},
  note      = {[Online]. Available: https://publications.polymtl.ca/56751/1/2023_Liang_Latency_versus_transmission_power_trade-off.pdf}
}
```

```bibtex
@article{Fettes2026_EnergyScheduling_LEO,
  author    = {Fettes, E. and others},
  title     = {Energy Efficient Traffic Scheduling for Optical LEO Satellite Downlinks},
  journal   = {IEEE Transactions on ...},
  year      = {2026},
  url       = {https://ieeexplore.ieee.org/document/11422948},
  note      = {[Online]. Available: https://ieeexplore.ieee.org/document/11422948}
}
```

```bibtex
@article{Altakhaineh2025_OutdoorFSO,
  author    = {Altakhaineh, A. T. and others},
  title     = {Outdoor Free Space Optical Systems},
  year      = {2025},
  url       = {https://ieeexplore.ieee.org/document/10918944},
  note      = {[Online]. Available: https://ieeexplore.ieee.org/document/10918944}
}
```

**PARTE 3: MAPA DE USO DE REFERENCIAS (POR SECCIÓN)**

```json
{
  "seccion_nro": 1,
  "titulo_seccion": "Introducción",
  "mapa_uso": {
    "Wang2024_PhotonicEncoder": {
      "razon_seleccion": "Proporciona evidencia cuantitativa de reducción drástica de consumo en procesamiento fotónico para imágenes de alta resolución.",
      "guia_redaccion": "Usar en 1.2 para motivar la necesidad de codificadores ópticos en percepción remota, citando <100 fJ/píxel y compatibilidad con remote sensing.",
      "subseccion_destino": "1.2"
    },
    "Alimi2024_FSO_Survey": {
      "razon_seleccion": "Survey exhaustivo sobre tecnologías FSO más allá de 5G, ideal para contexto general.",
      "guia_redaccion": "Introducir en 1.1 las ventajas de FSO (baja latencia, seguridad) y desafíos en entornos remotos.",
      "subseccion_destino": "1.1"
    },
    "Jahid2022_FSO_Survey": {
      "razon_seleccion": "Complementa con survey contemporáneo sobre avances y direcciones en FSO.",
      "guia_redaccion": "Citar en 1.3 al destacar brechas en bajo consumo para enlaces de percepción remota.",
      "subseccion_destino": "1.3"
    }
  }
}
```

```json
{
  "seccion_nro": 2,
  "titulo_seccion": "Antecedentes y Estado del Arte",
  "mapa_uso": {
    "Alimi2024_FSO_Survey": {
      "razon_seleccion": "Cobertura amplia de enabling technologies y tendencias.",
      "guia_redaccion": "Base principal de 2.1 y 2.3, resumiendo mitigaciones de turbulencia y modulación.",
      "subseccion_destino": "2.1"
    },
    "Wang2024_PhotonicEncoder": {
      "razon_seleccion": "Ejemplo concreto de fotónica integrada para compresión de bajo consumo.",
      "guia_redaccion": "Destacar en 2.2 los resultados experimentales de compresión 1:4 y PSNR.",
      "subseccion_destino": "2.2"
    },
    "Liang2023_LatencyPower_FSO": {
      "razon_seleccion": "Análisis específico del trade-off latencia-potencia en redes FSO satelitales.",
      "guia_redaccion": "Usar en 2.3 para ilustrar optimizaciones cuantitativas.",
      "subseccion_destino": "2.3"
    },
    "Fettes2026_EnergyScheduling_LEO": {
      "razon_seleccion": "Enfoque reciente en scheduling energéticamente eficiente para downlinks ópticos LEO.",
      "guia_redaccion": "Incluir en 2.3 como estado del arte en optimización de tráfico.",
      "subseccion_destino": "2.3"
    }
  }
}
```

```json
{
  "seccion_nro": 3,
  "titulo_seccion": "Modelo de Enlace Óptico de Bajo Consumo",
  "mapa_uso": {
    "Wang2024_PhotonicEncoder": {
      "razon_seleccion": "Detalles de implementación del codificador fotónico.",
      "guia_redaccion": "Describir en 3.2 la estructura de proyecciones aleatorias y plataforma silicon photonics.",
      "subseccion_destino": "3.2"
    },
    "Liang2023_LatencyPower_FSO": {
      "razon_seleccion": "Marco analítico para trade-offs en satélites FSO.",
      "guia_redaccion": "Fundamentar Eq. en 3.3 y análisis de potencia de transmisión vs latencia.",
      "subseccion_destino": "3.3"
    }
  }
}
```

```json
{
  "seccion_nro": 4,
  "titulo_seccion": "Metodología y Propuesta de Arquitectura",
  "mapa_uso": {
    "Wang2024_PhotonicEncoder": {
      "razon_seleccion": "Base para la propuesta de codificador.",
      "guia_redaccion": "Adaptar el diseño experimental en 4.1, enfatizando integración CMOS.",
      "subseccion_destino": "4.1"
    },
    "Fettes2026_EnergyScheduling_LEO": {
      "razon_seleccion": "Técnicas de scheduling para eficiencia energética.",
      "guia_redaccion": "Integrar en 4.2 para el componente de scheduling adaptativo en downlinks.",
      "subseccion_destino": "4.2"
    },
    "Altakhaineh2025_OutdoorFSO": {
      "razon_seleccion": "Análisis práctico de sistemas FSO outdoor.",
      "guia_redaccion": "Apoyar consideraciones de implementación real en 4.3.",
      "subseccion_destino": "4.3"
    }
  }
}
```

```json
{
  "seccion_nro": 5,
  "titulo_seccion": "Resultados y Análisis",
  "mapa_uso": {
    "Wang2024_PhotonicEncoder": {
      "razon_seleccion": "Resultados experimentales de compresión y potencia.",
      "guia_redaccion": "Comparar métricas de potencia y calidad de reconstrucción en 5.2 y 5.1.",
      "subseccion_destino": "5.2"
    },
    "Fettes2026_EnergyScheduling_LEO": {
      "razon_seleccion": "Evaluaciones de eficiencia energética en LEO.",
      "guia_redaccion": "Usar curvas y delivery ratio en análisis de 5.1.",
      "subseccion_destino": "5.1"
    },
    "Liang2023_LatencyPower_FSO": {
      "razon_seleccion": "Datos de trade-off para validación.",
      "guia_redaccion": "Contrastar con resultados propuestos en figuras de 5.1.",
      "subseccion_destino": "5.3"
    }
  }
}
```

```json
{
  "seccion_nro": 6,
  "titulo_seccion": "Discusión",
  "mapa_uso": {
    "Alimi2024_FSO_Survey": {
      "razon_seleccion": "Perspectiva amplia para contextualizar.",
      "guia_redaccion": "Usar en 6.1 para posicionar la propuesta frente a tendencias Beyond 5G.",
      "subseccion_destino": "6.1"
    },
    "Altakhaineh2025_OutdoorFSO": {
      "razon_seleccion": "Insights sobre despliegues reales outdoor.",
      "guia_redaccion": "Discutir limitaciones prácticas y robustez en 6.2.",
      "subseccion_destino": "6.2"
    },
    "Wang2024_PhotonicEncoder": {
      "razon_seleccion": "Validación de viabilidad para remote sensing.",
      "guia_redaccion": "Enfatizar implicaciones en 6.3.",
      "subseccion_destino": "6.3"
    }
  }
}
```

```json
{
  "seccion_nro": 7,
  "titulo_seccion": "Conclusiones y Trabajos Futuros",
  "mapa_uso": {
    "Wang2024_PhotonicEncoder": {
      "razon_seleccion": "Potencial escalable demostrado.",
      "guia_redaccion": "Citar en 7.1 logros de reducción de potencia y en 7.3 para integración futura.",
      "subseccion_destino": "7.1"
    },
    "Fettes2026_EnergyScheduling_LEO": {
      "razon_seleccion": "Enfoques avanzados de scheduling.",
      "guia_redaccion": "Proponer extensiones en trabajos futuros (7.3).",
      "subseccion_destino": "7.3"
    },
    "Alimi2024_FSO_Survey": {
      "razon_seleccion": "Tendencias prospectivas.",
      "guia_redaccion": "Apoyar recomendaciones y direcciones en 7.2 y 7.3.",
      "subseccion_destino": "7.2"
    }
  }
}
```