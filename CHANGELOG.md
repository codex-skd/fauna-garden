# Changelog

## 1.0.5

- Eliminados los idiomas extra `es_ar`, `es_cl`, `es_uy` y `es_ve`; quedan `en_us` y los 12 idiomas de la pauta.
- Metadatos NeoForge: `logoFile` pasa a `iconFile` (sin el aviso de carga).
- Descripción del proyecto con la cabecera nueva y lista de idiomas corregida.

## 1.0.4

- Paso a NeoForge 26.3.0.115 (FML 12.0.16): la 1.0.3 fallaba al arrancar con `NoSuchFieldError` porque `ModConfig.Type.SERVER` ya no existe. La configuración se registra ahora como `SYNCED`.
- La configuración pasa de `<mundo>/serverconfig/fauna_garden-server.toml` a `config/fauna_garden-synced.toml` (global de la instancia; se puede sobrescribir por mundo en `<mundo>/serverconfig/fauna_garden-synced.toml`). Los valores guardados en el fichero antiguo no se migran.
- Requiere NeoForge 26.3.0.115 o superior. Rama nueva `minecraft/26.3/neoforge-26.3.0.115/production`.

## 1.0.3

- Nuevas traducciones: portugués (Brasil), francés, alemán, italiano, ruso, polaco, japonés, coreano y chino (simplificado y tradicional); la pauta de 12 idiomas queda completa.

## 1.0.2

- Las semillas, anemonemals y esporas vuelven a teñirse en el inventario con los colores del huevo de aparición del animal (nueva fuente de tinte `fauna_garden:entity_egg`), como en 1.21.1.

## 1.0.1

- Restaurado el tinte de los cultivos con los colores de los huevos de aparición de los animales vanilla (principal en la capa base, secundario en la capa superior), como en 1.21.1. Los animales sin color conocido mantienen el color derivado de la entidad.

## 1.0.0

- Primera versión estable, probada en juego.
- Port a NeoForge 26.3.0.26-beta (Minecraft 26.3, Java 25): definiciones de ítem nuevas, renderizado con render states, ValueInput/ValueOutput en el bloque con entidad y pack_format con min/max.
- JEI opcional: las semillas y esporas muestran un subtipo por cada animal guardado en el componente `fauna_garden:entity`.
- Las semillas y esporas ya no se tiñen con el color del huevo de aparición (en 26.x ese color no se expone); el overlay del cultivo usa un color derivado del animal.
- Los GameTests quedan fuera de la compilación (el framework de pruebas cambió); se verifican por RCON.

## 0.0.0-beta.1

- Port de Animal Crops a Minecraft 1.21.1 (Forge 52.1.x): cultivos, anemonemales, hongos y magnemones de animales, polen.
- Nuevo item Animal Fertilizer (harina de hueso + carne podrida).
- Textos en inglés y español (es_es, es_mx, es_ar, es_cl, es_uy, es_ve).
- Pack de recursos opcional "Simple Fauna Garden".
- Nuevo logo del mod.
