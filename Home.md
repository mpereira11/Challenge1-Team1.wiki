# Sistema IoT de Monitoreo Preventivo y de Emergencia

Bienvenidos a la documentación de nuestro proyecto para el **Challenge IoT**.  
Este espacio describe el **diseño ingenieril**, la **validación experimental**, los **aprendizajes** y la **documentación técnica** de la solución desarrollada por el equipo.

---

## Introducción
El proyecto consiste en un sistema de monitoreo **in-situ** que detecta condiciones de riesgo a partir de la **inclinación del terreno**, la **vibración** y la **humedad del suelo**, generando alertas preventivas y de emergencia a través de **notificación local** (LCD, LEDs, buzzer).

Este documento sigue la secuencia de la rúbrica de evaluación y presenta tanto el **proceso de diseño** como los **resultados obtenidos**.

---

## Objetivos
- Diseñar un sistema IoT que **integre múltiples señales** mediante fusión de sensores.  
- Implementar **umbrales de decisión** para diferenciar estados normales, preventivos y de emergencia.  
- Desarrollar un **prototipo funcional** con capacidad de validación experimental.  
- Documentar el proceso siguiendo **buenas prácticas de ingeniería** y estándares internacionales.

---

## Diseño Ingenieril
En esta sección se documenta el proceso de diseño según los criterios de la rúbrica.

1. **Restricciones del proyecto**  
   - [Restricciones de hardware y software](Restricciones)  
   - [Limitaciones y consideraciones del entorno](Restricciones#limitaciones)

2. **Arquitectura del sistema**  
   - [Diagrama general del sistema](Arquitectura)  
   - [Flujo de datos y componentes](Arquitectura#flujo)

3. **Fusión de sensores y lógica de decisión**  
   - [Algoritmo de fusión (Complementary Filter)](Algoritmo)  
   - [Umbrales preventivos y de emergencia](Algoritmo#umbrales)  
   - [Manejo de falsas alarmas](Algoritmo#validacion)

4. **Prototipo y firmware**  
   - [Código fuente comentado](Codigo)  
   - [Calibración y robustez](Codigo#calibracion)  
   - [Uso de librerías y estándares](Codigo#estandares)

---

## Validación Experimental
La validación cuantitativa es fundamental para demostrar desempeño.

- [Metodología de pruebas](Validacion#metodologia)  
- [Datos experimentales (CSV / gráficas)](Validacion#datos)  
- [Análisis de sensibilidad y especificidad](Validacion#analisis)  
- [Discusión de resultados](Validacion#discusion)

 **Video demostrativo**: [Ver en Teams/YouTube](link-al-video)  

---

## Documentación Técnica
- [Diagramas UML](Documentacion#uml)  
- [Referencias normativas y estándares aplicados](Documentacion#normas)  
- [Esquema de montaje y alimentación](Documentacion#montaje)  

---

## Autoaprendizaje y Reflexión
- [Nuevos conceptos aprendidos](Aprendizaje#conceptos)  
- [Dificultades y cómo las resolvimos](Aprendizaje#retos)  
- [Lecciones aprendidas y mejoras futuras](Aprendizaje#mejoras)

---

## Equipo
- **Integrantes**: nombres + roles  
- **Repositorio de código**: [GitHub Repo](link-repo)  
- **Contacto**: correo/Teams

---

## Referencias
Incluye artículos, datasheets, normas y documentación utilizada en el proyecto.  

- [IEEE 21451 - Smart Transducer Interface](https://standards.ieee.org)  
- [Datasheet MPU6050](https://invensense.tdk.com/products/motion-tracking/6-axis/mpu-6050/)  
- [ISO 31000 - Gestión de Riesgos](https://www.iso.org/iso-31000-risk-management.html)  
- Otros recursos citados en la wiki.

---

