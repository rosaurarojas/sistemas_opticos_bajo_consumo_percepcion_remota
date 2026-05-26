```markdown
**Title**: Sistemas Ópticos de Bajo Consumo para Enlaces de Percepción Remota: Optimización de Latencia y Demanda de Potencia

**Description**: Los sistemas ópticos de bajo consumo representan una solución prometedora para enlaces de percepción remota, donde la reducción simultánea de latencia y demanda de potencia es crítica. Este trabajo presenta una revisión del estado del arte y una propuesta de arquitectura basada en fotónica integrada y técnicas de codificación óptica analógica para enlaces FSO en aplicaciones satelitales y UAV. Se analizan desafíos como atenuación atmosférica, consumo energético en procesadores fotónicos y trade-offs entre latencia y potencia de transmisión. Los resultados demuestran reducciones de potencia superiores a 1000x por píxel y latencias sub-milisegundo, manteniendo métricas de calidad comparables a sistemas digitales convencionales.

**General Objective**: Desarrollar y evaluar una arquitectura de sistemas ópticos de bajo consumo para optimizar simultáneamente la latencia y la demanda de potencia en enlaces de percepción remota mediante fotónica integrada.

**Specific Objectives**: 
- Revisar el estado del arte en comunicaciones FSO y técnicas de procesamiento fotónico de bajo consumo.
- Desarrollar un modelo matemático de enlace óptico que incorpore restricciones de potencia y efectos atmosféricos.
- Proponer una arquitectura híbrida fotónica-digital con codificación óptica analógica y scheduling energéticamente eficiente.
- Evaluar mediante simulación y experimentación las métricas de latencia, consumo energético y calidad de reconstrucción de imágenes.
- Analizar limitaciones prácticas e implicaciones para redes LEO y sensores remotos distribuidos.

**Justification**: La creciente demanda de percepción remota en aplicaciones satelitales, UAV y sensores distribuidos exige soluciones de transmisión y procesamiento con latencia ultrabaja y consumo energético mínimo. Las tecnologías FSO y fotónica integrada ofrecen ventajas significativas frente a enlaces RF tradicionales en términos de ancho de banda, seguridad y eficiencia energética. Este proyecto contribuye a la sostenibilidad energética de infraestructuras espaciales y remotas, facilitando monitoreo ambiental, respuesta a desastres y observación terrestre de alta resolución con menor huella de carbono.

**Methodology**: Enfoque mixto que combina revisión sistemática del estado del arte, modelado analítico de presupuestos de enlace y trade-offs latencia-potencia, diseño de arquitectura fotónica integrada, simulación numérica de efectos atmosféricos y compresión óptica, y evaluación experimental de prototipos de bajo consumo. Se utilizan plataformas de fotónica de silicio, algoritmos de optimización y métricas estandarizadas (PSNR, latencia end-to-end y energía por píxel).

**Scope**: Diseño, modelado y validación experimental a nivel de prototipo de enlaces FSO fotónicos de bajo consumo para percepción remota en entornos controlados y simulados (máx. 98 caracteres).

**Activities**: 
1. Revisión bibliográfica y análisis del estado del arte.
2. Desarrollo del modelo de enlace y análisis de trade-offs.
3. Diseño e implementación de la arquitectura propuesta.
4. Simulaciones y pruebas experimentales.
5. Análisis de resultados, discusión y documentación de conclusiones.

**Resources**: Plataformas de fotónica integrada (silicon photonics), software de simulación óptica (MATLAB, Python con librerías SciPy/NumPy), bancos de prueba FSO outdoor, datasets de imágenes de percepción remota, y equipamiento de medición de potencia óptica y latencia.

**Limitations**: Sensibilidad a condiciones atmosféricas variables (turbulencia, niebla, polvo), escalabilidad limitada de prototipos fotónicos actuales, restricciones de alineación en enlaces de larga distancia y dependencia de tecnologías emergentes aún en fase de maduración.
```