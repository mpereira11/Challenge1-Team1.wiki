# Sistema IoT de Monitoreo Preventivo y de Emergencia

Bienvenidos a la documentación de nuestro proyecto para el Challenge IoT.  
Este espacio describe el diseño ingenieril, la validación experimental, los aprendizajes y la documentación técnica de la solución desarrollada por el equipo.

---

## Introducción
El proyecto consiste en un sistema de monitoreo in-situ que detecta condiciones de riesgo a partir de la inclinación del terreno, la vibración y la humedad del suelo, generando alertas preventivas y de emergencia a través de notificación local (LCD, LEDs, buzzer).

Este documento sigue la secuencia de la rúbrica de evaluación y presenta tanto el proceso de diseño como los resultados obtenidos.

---

## Objetivos
- Diseñar un sistema IoT que integre múltiples señales mediante fusión de sensores.  
- Implementar umbrales de decisión para diferenciar estados normales, preventivos y de emergencia.  
- Desarrollar un prototipo funcional con capacidad de validación experimental.  
- Documentar el proceso siguiendo buenas prácticas de ingeniería y estándares internacionales.

---

## Diseño Ingenieril
En esta sección se documenta el proceso de diseño según los criterios de la rúbrica.

1. Restricciones del proyecto  
   - [Restricciones de hardware y software](https://github.com/mpereira11/Challenge1-Team1/wiki/Soluci%C3%B3n-Propuesta)  

2. Arquitectura del sistema  
   - [Diagrama general del sistema](https://github.com/mpereira11/Challenge1-Team1/wiki/Soluci%C3%B3n-Propuesta#arquitectura-propuesta)  
   - [Flujo de datos y componentes](https://github.com/mpereira11/Challenge1-Team1/wiki/Soluci%C3%B3n-Propuesta#diagramas-uml)

3. Prototipo y firmware  
   - [Algoritmo de fusión](https://github.com/mpereira11/Challenge1-Team1/wiki/Soluci%C3%B3n-Propuesta#implementaci%C3%B3n-del-c%C3%B3digo-fuente)  
   - [Umbrales preventivos y de emergencia](https://github.com/mpereira11/Challenge1-Team1/wiki/Soluci%C3%B3n-Propuesta#flujo-de-funcionamiento)
---

## Validación Experimental
La validación cuantitativa es fundamental para demostrar desempeño.

- [Metodología de pruebas](https://github.com/mpereira11/Challenge1-Team1/wiki/Protocolo-de-pruebas)  
- [Discusión de resultados](https://github.com/mpereira11/Challenge1-Team1/wiki/Resultados-y-An%C3%A1lisis)

 Video demostrativo: [Ver en YouTube](https://youtu.be/Bb1FJJxWq5c)  

---

## Documentación Técnica
- [Diagramas UML](https://github.com/mpereira11/Challenge1-Team1/wiki/Soluci%C3%B3n-Propuesta#desarrollo-te%C3%B3rico-modular)  
- [Referencias normativas y estándares aplicados](https://github.com/mpereira11/Challenge1-Team1/wiki/Soluci%C3%B3n-Propuesta#est%C3%A1ndares-de-dise%C3%B1o)  
- [Esquema de montaje y alimentación](https://github.com/mpereira11/Challenge1-Team1/wiki/Soluci%C3%B3n-Propuesta#esquema-de-montaje-f%C3%ADsico)  

---

## Autoaprendizaje y Reflexión
- [Nuevos conceptos aprendidos](https://github.com/mpereira11/Challenge1-Team1/wiki/Conclusiones#aprendizajes-y-reflexiones)  
- [Dificultades y cómo las resolvimos](https://github.com/mpereira11/Challenge1-Team1/wiki/Resultados-y-An%C3%A1lisis#configuraci%C3%B3n-experimental)  
- [Lecciones aprendidas y mejoras futuras](https://github.com/mpereira11/Challenge1-Team1/wiki/Resultados-y-An%C3%A1lisis#resultados-y-an%C3%A1lisis)

---

## Equipo
- Integrantes:
* Martin Pereira Alcande
* Nicolás Muñoz Sendoya
* Nicolás Cáceres Parra.

### Actas de reuniónes

* [Acta_de_Reunion_3.pdf](https://github.com/user-attachments/files/21961411/Acta_de_Reunion_3.pdf)
* [Acta_de_Reunion_2.pdf](https://github.com/user-attachments/files/21961414/Acta_de_Reunion_2.pdf)
* [Acta_de_Reunion_1.pdf](https://github.com/user-attachments/files/21961415/Acta_de_Reunion_1.pdf)


---

## Referencias
Incluye artículos, datasheets, normas y documentación utilizada en el proyecto.  

> - Torres, B. A. (2012). Deslizamientos en taludes inducidos por altas precipitaciones en vías intermunicipales en Colombia. Recuperado de, 198441822.
> - Gosteva, T. P., & Moreno, M. A. G. (2021). Análisis de variables físicas relacionadas con taludes de tierra. DESARROLLO E INNOVACIÓN EN INGENIERÍA, 109.
> - Serna, E. (2021). Desarrollo e innovación en ingeniería. ANTIOQUIA: INSTITUTO ANTIOQUEÑO DE INVESTIGACION.
> - Normas y estándares de cableado estructurado.
> - IEEE Std 1100 – Recommended Practice for Powering and Grounding Electronic Equipment.
> - Bohórquez, L., Martínez, S., & Gallego, H. A. (2012). Diseño y construcción de un prototipo autónomo para la práctica experimental de laboratorios de física. Scientia et Technica, 17(52), 155–164.
> - IPC-2221 – Generic Standard on Printed Board Design.
> - Lozano Ruiz, J. A. (2022). Lineamientos de documentación de código para proyectos de software. Universidad Distrital.
> - Narváez-Narváez, D. (2023). Deuda de la documentación en el desarrollo ágil de software. SciELO.
> - ISO/IEC/IEEE 24765:2017 – Systems and software engineering — Vocabulary.
> - IEEE 829 – Standard for Software Test Documentation.
> - Galeano, G. Programación de sistemas embebidos en C.
> - Uchimura, T., Towhata, I., Wang, L., Nishie, S., Yamaguchi, H., Seko, I., & Qiao, J. (2015). Precaution and early warning of surface failure of slopes using tilt sensors. Soils and Foundations, 55, 1086-1099. https://doi.org/10.1016/J.SANDF.2015.09.010.
> - Sheikh, M., Nakata, Y., & Shitano, M. (2021). Rainfall-induced unstable slope monitoring and early warning through tilt sensors. Soils and Foundations. https://doi.org/10.1016/j.sandf.2021.05.010.
> - Giri, P., Ng, K., & Phillips, W. (2018). Laboratory simulation to understand translational soil slides and establish movement criteria using wireless IMU sensors. Landslides, 15, 2437-2447. https://doi.org/10.1007/s10346-018-1055-4.
> - Sandhya, K., Lalitha, R., VaraLakshmi, J., Mittakandala, K., & Student, H. (2025). IoT-Enabled Real-Time Landslide Monitoring using Waterbody Sensors. 2025 5th International Conference on Trends in Material Science and Inventive Materials (ICTMIM), 1150-1153. https://doi.org/10.1109/ICTMIM65579.2025.10988011.
---
