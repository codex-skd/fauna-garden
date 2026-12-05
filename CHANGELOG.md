# Changelog

## 1.0.4

- Eliminados los idiomas extra `es_ar`, `es_cl`, `es_uy` y `es_ve`; quedan `en_us` y los 12 idiomas de la pauta.
- Descripción del proyecto con la cabecera nueva y lista de idiomas corregida.

## 1.0.3

- Nuevas traducciones: portugués (Brasil), francés, alemán, italiano, ruso, polaco, japonés, coreano y chino (simplificado y tradicional); la pauta de 12 idiomas queda completa.

## 1.0.2

- Las semillas, anemonemals y esporas vuelven a teñirse en el inventario con los colores del huevo de aparición del animal (nueva fuente de tinte `fauna_garden:entity_egg`), como en 1.21.1.

## 1.0.1

- Restaurado el tinte de los cultivos con los colores de los huevos de aparición de los animales vanilla (principal en la capa base, secundario en la capa superior), como en 1.21.1. Los animales sin color conocido mantienen el color derivado de la entidad.

## 1.0.0

- Primera versión estable, probada en juego.
- Port a Fabric (Loader 0.19.5, Fabric API 0.155.3+26.1.2, Minecraft 26.1.2, Java 25); configuración en `config/fauna_garden.json`; los drops de hierba se añaden con `LootTableEvents.MODIFY`.
- JEI opcional: las semillas y esporas muestran un subtipo por cada animal guardado en el componente `fauna_garden:entity`.
- Las semillas y esporas ya no se tiñen con el color del huevo de aparición (en 26.x ese color no se expone); el overlay del cultivo usa un color derivado del animal.
- Los GameTests quedan fuera de la compilación (el framework de pruebas cambió); se verifican por RCON.

## 0.0.0-beta.1

- Port de Animal Crops a Minecraft 1.21.1 (Forge 52.1.x): cultivos, anemonemales, hongos y magnemones de animales, polen.
- Nuevo item Animal Fertilizer (harina de hueso + carne podrida).
- Textos en inglés y español (es_es, es_mx, es_ar, es_cl, es_uy, es_ve).
- Pack de recursos opcional "Simple Fauna Garden".
- Nuevo logo del mod.
