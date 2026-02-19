# Recommendation_Systems_Amazon
Construir un sistema de recomendación de productos para clientes de Amazon basado en sus calificaciones previas.   El sistema utiliza datos etiquetados de reseñas de productos para extraer insights y recomendar artículos relevantes, mejorando la experiencia de compra y aumentando la conversión.


# Amazon Product Recommendation System

## Objetivo
Construir un sistema de recomendación de productos para clientes de Amazon basado en sus calificaciones previas.  
El sistema utiliza datos etiquetados de reseñas de productos para extraer insights y recomendar artículos relevantes, mejorando la experiencia de compra y aumentando la conversión.

---

## Conclusiones Principales ✅
- **User-User models**: presentan dificultades con datos dispersos y usuarios nuevos (cold-start), lo que los hace menos confiables.
- **Item-Item models**: funcionan mejor para usuarios con historial suficiente, especialmente cuando se optimizan.
- **SVD y SVD Optimized**: son los más robustos, ofreciendo predicciones confiables incluso en escenarios de cold-start.
- **Optimización de hiperparámetros**: mejora el RMSE y la calidad de las recomendaciones, confirmando su valor en modelos Item-Item y SVD.

---

## Recomendaciones de Negocio 📌
1. **Modelo principal**: desplegar **SVD Optimized** como motor de recomendación por su rendimiento consistente en distintos tipos de usuarios.
2. **Fallback**: usar **Item-Item Optimized** para usuarios con historial rico de interacciones, ideal para recomendaciones en tiempo real.
3. **Evitar User-User**: no depender de este modelo, especialmente para usuarios nuevos o con baja actividad.
4. **Estrategia híbrida**: combinar SVD y Item-Item para equilibrar personalización y escalabilidad.
5. **Monitoreo dinámico**: usar indicadores de fiabilidad (ej. `was_impossible`) para cambiar de modelo o recurrir a recomendaciones basadas en popularidad.

---

## Implicaciones Técnicas
- **Modelos evaluados**: User-User, Item-Item, SVD, SVD Optimized.
- **Métricas clave**: RMSE y calidad de recomendaciones.
- **Hallazgo**: la optimización de hiperparámetros es crítica para mejorar precisión y robustez.

---

## Impacto en el Negocio
- **Personalización**: recomendaciones más precisas aumentan la satisfacción del cliente.
- **Escalabilidad**: modelos híbridos permiten manejar grandes volúmenes de usuarios y productos.
- **Conversión**: al recomendar productos relevantes, se incrementa la probabilidad de compra.
- **Eficiencia**: asignación inteligente de recursos computacionales según tipo de usuario.

---

## Conclusión
El sistema de recomendación basado en **SVD Optimized** ofrece la mejor combinación de precisión, robustez y aplicabilidad en escenarios de cold-start.  
La estrategia híbrida con **Item-Item Optimized** asegura un balance entre personalización y escalabilidad, permitiendo a Amazon mejorar la experiencia de compra y maximizar la conversión de clientes.
