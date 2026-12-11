[English](README.md) · [Türkçe](README.tr.md) · [Deutsch](README.de.md) · [العربية](README.ar.md) · [Kurmancî](README.ku.md) · [Español](README.es.md) · [简体中文](README.zh-CN.md) · [日本語](README.ja.md)

# NextEnergy

**Estado: solo planificación y estructura inicial del repositorio. No se afirma que exista implementación, despliegue, hallazgos de investigación ni contratación. La Universidad de Harran es la primera sede piloto prevista, sujeta a aprobación institucional y ética; se empezará con datos sintéticos y, posteriormente, se invitará voluntariamente a agricultores.**

## Propósito
Servicio compartido de gestión e investigación energética para edificios del campus y explotaciones agrícolas, empezando por el seguimiento fotovoltaico.

## Apartados y alcance
Modelo de activos y contadores fotovoltaicos; generación, importación, exportación, consumo, estado de almacenamiento; balance y rendimiento energéticos; previsiones; producción anómala, mantenimiento y escenarios de costes.

## Preguntas de debate e investigación
- ¿Cuadran las lecturas de inversores y contadores con estimaciones PVGIS geolocalizadas, meteorología e incertidumbre?
- ¿Qué medidas mejoran el autoconsumo y la energía por unidad útil sin desplazar costes ni perjudicar la fiabilidad?
- ¿Qué evidencias distinguen suciedad, sombra, meteorología y fallos de equipos?

## Límites y responsabilidades
Gestiona métricas y escenarios energéticos. NextIoT aporta telemetría y un canal seguro de órdenes; NextGeo aporta contexto del emplazamiento; NextVision, evidencia visual autorizada; NextAI ofrece modelos opcionales mediante API. Sin despacho de red no autorizado, promesas de tarifas, control de baterías ni certificación de ingeniería eléctrica.

## Primer hito propuesto
Una instalación fotovoltaica y un contador de consumo sintéticos para un campus y una explotación agrícola; panel de solo lectura con kW, kWh, balance diario, alarmas simuladas y distinción clara entre previsiones y mediciones.

## Evaluación y aceptación propuestas
Cuadrar balances sintéticos de kWh con tolerancia de redondeo del 1 %; marcar mediciones ausentes en vez de tratarlas como cero; comparar MAE de las previsiones con la persistencia en días reservados; medir kWh por unidad y ahorro frente a una línea base verificada, no ingresos hipotéticos.

## Dependencias de diseño (no integración en tiempo de ejecución)
[NextIoT](https://github.com/human-centered-computing/nextiot) · [NextGeo](https://github.com/human-centered-computing/nextgeo) · [NextIntegration](https://github.com/human-centered-computing/nextintegration) · [NextData](https://github.com/human-centered-computing/nextdata) · [NextAI](https://github.com/human-centered-computing/nextai) · [NextVision](https://github.com/human-centered-computing/nextvision) · [NextReport](https://github.com/human-centered-computing/nextreport) · [NextNotify](https://github.com/human-centered-computing/nextnotify) · [NextRole](https://github.com/human-centered-computing/nextrole)

**Usuarios previstos:** [NextAgro](https://github.com/human-centered-computing/nextagro) · [NextWater](https://github.com/human-centered-computing/nextwater)

## Trabajos relacionados y referencias
- Repositorio independiente del producto: [NextEnergy](https://github.com/human-centered-computing/nextenergy)
- Análisis canónico: [NENERGY-A01](https://github.com/human-centered-computing/nextroadmap/blob/main/NextEnergy/ANALYSIS.md)
- Debate de investigación: [NextAgora / NextEnergy](https://github.com/human-centered-computing/nextagora/tree/main/discussions/next-energy)
- Especificación del marco: [NextEnergy](https://github.com/human-centered-computing/nextlife-framework/tree/main/NextEnergy)

Los enlaces canónicos de la rama principal estarán disponibles cuando se revisen y fusionen las solicitudes coordinadas de cambios de documentación.

**Referencias de origen (consultadas el 2026-12-06; candidatas, no versiones aprobadas):**
- [SunSpec Modbus](https://sunspec.org/modbus/)
- [SunSpec specifications](https://sunspec.org/specifications/)
- [JRC PVGIS user manual](https://joint-research-centre.ec.europa.eu/photovoltaic-geographical-information-system-pvgis/using-pvgis-5/pvgis-5-user-manual_en)

Antes de implementar, se deben registrar la persona responsable del mantenimiento y una persona revisora independiente. Preparado con ayuda de IA; las preguntas de investigación y los objetivos de aceptación son propuestas, no resultados.

Licencia de software predeterminada de HCC: AGPL-3.0. Los modelos, conjuntos de datos y recursos importados pueden tener otras licencias y permisos. No se han copiado código ni datos de terceros.
