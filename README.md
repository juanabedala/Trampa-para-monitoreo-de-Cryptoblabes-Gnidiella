# 🍇 Trampa Inteligente IoT y Visión Artificial para Monitoreo de *Cryptoblabes gnidiella* en Viñedos

Sistema autónomo de monitoreo remoto en tiempo real para la detección y conteo automatizado de adultos de polilla del racimo (*Cryptoblabes gnidiella*) en viticultura, combinando hardware IoT impreso en 3D con conectividad 4G y modelos de visión por computadora en la nube.

---

## 🌱 Problema Agronómico y Solución

* **El Problema:** *Cryptoblabes gnidiella* es una plaga clave en viñedos cuya dinámica poblacional requiere un seguimiento constante. El monitoreo tradicional con trampas de feromonas exige recorridas frecuentes a campo para realizar conteos manuales, lo que implica altos costos operativos y demoras en la detección de picos poblacionales.
* **La Solución:** Una trampa inteligente autónoma instalada directamente en el viñedo que atrae, captura y fotografía los insectos de forma horaria, enviando las imágenes vía red celular **4G** a un servidor donde un modelo de **Inteligencia Artificial** realiza el conteo automático de adultos para determinar umbrales de daño y decidir el momento oportuno de aplicación fitosanitaria.

---

## 🏗️ Arquitectura del Sistema

El ecosistema funciona de extremo a extremo en cuatro etapas:

1. **Captura Física (Hardware 3D + Feromona):** Estructura diseñada y fabricada mediante **impresión 3D** resistente a la intemperie, equipada con un dispensador de feromona sexual específica en la base para la atracción selectiva de adultos de *C. gnidiella*.
2. **Adquisición y Telemetría (Edge / IoT 4G):** Electrónica embarcada en el techo de la trampa con cámara enfocada hacia la base de captura. Programa el encendido, captura **1 fotografía por hora** y la transmite mediante conectividad **4G** hacia la nube, optimizando el consumo energético.
3. **Procesamiento e Inferencia (Cloud AI):** El servidor recibe las imágenes y ejecuta un modelo personalizado de visión artificial entrenado específicamente para identificar y contabilizar adultos de *Cryptoblabes gnidiella*, discriminándolos de otros insectos no objetivo o restos vegetales.
4. **Toma de Decisiones Agronómicas:** El registro histórico y horario de capturas permite visualizar la curva de vuelo de la plaga y alertar cuando se supera el umbral de intervención para realizar aplicaciones dirigidas y eficientes.

---

## 💻 Stack Tecnológico

* **Diseño Mecánico:** Modelado CAD e Impresión 3D (estructura modular para campo).
* **Electrónica y Conectividad:** Microcontrolador / sistema embebido, módulo de cámara de alta definición y módem celular **4G**.
* **Inteligencia Artificial:** Visión por computadora / Deep Learning para detección y conteo de objetos en servidor.
* **Aplicación:** Manejo Integrado de Plagas (MIP) y Agricultura de Precisión en viticultura.

---

## 📸 Prototipo en Campo

![Trampa inteligente IoT instalada en viñedo](https://www.neuro.uy/imagesPublicas/TrampaInsectos.png)
*Unidad prototipo impresa en 3D con electrónica 4G integrada instalada en espaldera de viñedo.*

---

## 🔒 Nota sobre Propiedad Intelectual

> **Todos los derechos reservados.** Por motivos de propiedad intelectual y desarrollo comercial, los archivos de diseño 3D (CAD/STL), el firmware del dispositivo embebido, la arquitectura del servidor y los pesos del modelo entrenado se mantienen en repositorios privados. Disponible para demostraciones técnicas o consultas de vinculación tecnológica.

---

## 👤 Autor

**Juan Abedala**  
*Ingeniero Agrónomo | Posgrado en Robótica e Inteligencia Artificial*  
* GitHub: [@Juanabedala](https://github.com/Juanabedala)
