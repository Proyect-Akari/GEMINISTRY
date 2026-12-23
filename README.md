# Akari Mod — Fase 1 (NeoForge 1.21.11)

Base compilable e independiente de la **Fase 1** de *Akari Mod* (`modid: akarimod`), ambientado 14 años después del Tercer Impacto (*Rebuild of Evangelion*).

## Qué incluye esta Fase 1
- **Estructura Gradle / NeoForge (Java 21)** preparada con switches en `gradle.properties` para activar **GeckoLib**, **Curios** y **JEI** en la Fase 2 sin romper la compilación inicial.
- **Bloques y entorno base:**
  - `red_wasteland_soil` (Suelo del Páramo Rojo)
  - `cracked_concrete` (Hormigón Agrietado)
  - `rusted_rebar_block` (Bloque con Varillas Oxidadas)
  - `crystallized_core_fragment` (Fragmento de Núcleo Cristalizado — hiere, ralentiza y emite partículas de sangre si se pisa sin botas)
  - `dark_recoverable_substrate` (Sustrato Oscuro Recuperable)
  - `corroded_barrier_block` (Barrera Corroída de NERV)
  - `anti_l_pillar_core` (Núcleo de Pilar Anti-L — registra su posición global en `SavedData` y purifica un radio configurable en tiempo real)
- **Ítems funcionales:**
  - `worn_leather_boots` (Botas Altas de Cuero Desgastadas — bloquean daño de cristales)
  - `air_filter_improvised` (Filtro de Aire Improvisado — reduce/anula daño de Campo L consumiendo durabilidad)
  - `calming_tea` (Té Calmante de Ritsuko — sube cordura rápido y apaga voces/susurros con leve lentitud temporal)
  - `dry_herb_bundle` (Atado de Hierba Seca — calma leve; en `AkariConfig` puedes fijar edad narrativa `20` o `14` para adaptar textos/uso)
  - `akari_debug_scanner` (Escáner de Diagnóstico de Campo — clic derecho muestra exposición L, refugio, distancia al Pilar Anti-L, cordura y bonos activos de Forma de Gato)
- **Sistema Central: Cordura ↔ Forma de Gato (`CatFormSystem` + `SanitySystem`):**
  - Pulsa **`G`** para alternar **Forma de Gato** (hitbox reducida `0.6 × 0.75` para pasar por ductos de 1 bloque).
  - Déficit normalizado $d = 1 - S/100$ con escalado dinámico mediante `AttributeModifier`:
    - **Velocidad:** `+0%` a `+60%` (ajustada a la baja si llevas armadura pesada)
    - **Fuerza cuerpo a cuerpo:** `+0%` a `+95%` (más daño base de garra al estar desarmada)
    - **Velocidad de ataque:** `+0%` a `+35%`
    - **Agilidad:** reducción de daño por caída, mayor `SAFE_FALL_DISTANCE` y `STEP_HEIGHT`
  - **Riesgo/recompensa:** con cordura `< 25` aumenta el consumo de hambre; con cordura `<= 15` (configurable) un golpe fuerte puede disparar transformación involuntaria; en Forma de Gato no se usan terminales ni armas de fuego técnicas (preparado para Fase 4/5).
- **Rasgos felinos:** visión nocturna adaptativa en oscuridad total, caída silenciosa y daño por cristales sin botas.
- **Campo L + Persistencia (`AkariWorldData` + `LFieldManager`):**
  - Almacena fase de campaña (`0–4`), coordenadas/radios de Pilares Anti-L, cámaras destruidas y contador de incursiones.
  - Exposición exterior en `red_wasteland` / `vitreous_core_zone` (o bioma configurado) drena cordura y aplica daño/fatiga si no hay filtro ni refugio sólido sobre la cabeza.
- **Atmósfera y HUD:** niebla/tinte carmesí dinámico según bioma y cordura, partículas procedurales (`red_dust_particle`, `core_blood_particle`, `l_field_spark`) y HUD minimalista superior izquierdo.
- **Texturas 16×16 y traducciones completas:** `es_es.json` + `en_us.json`, más recetas, loot tables y biomas base (`red_wasteland`, `vitreous_core_zone`).

## Cómo compilar y probar
1. Descomprime esta carpeta y ábrela con **IntelliJ IDEA** (JDK 21 requerido).
2. Antes del primer sync de Gradle:
   - Abre `gradle.properties` y confirma el build exacto de **`neo_version`** para Minecraft `1.21.11` desde [https://projects.neoforged.net/](https://projects.neoforged.net/).
   - Copia también el Gradle Wrapper (`gradlew`, `gradlew.bat`, `gradle/wrapper/`) de un MDK oficial de NeoForge 1.21.11, o usa el Gradle integrado de IntelliJ IDEA (`./gradlew` no va embebido en este zip).
3. Ejecuta **`runClient`** desde IntelliJ o `gradle runClient`.
4. Para generar el `.jar` instalable: `gradle build` → aparecerá en `build/libs/akarimod-0.1.0-phase1.jar`.

## Checklist rápido de compatibilidad API (1.21.11)
Este proyecto se generó offline sin ejecutar Gradle contra el repositorio Maven de NeoForged. Si IntelliJ señala algún cambio de firma específico del parche exacto de **NeoForge 1.21.11**, revisa estos puntos concretos:
1. **`neo_version` en `gradle.properties`:** Reemplaza `21.11.0-beta` por el número exacto publicado para Minecraft `1.21.11` en [https://projects.neoforged.net/](https://projects.neoforged.net/) y copia el Gradle Wrapper (`gradlew`, `gradlew.bat`, `gradle/wrapper/`) desde el MDK oficial.
2. **`ResourceLocation` vs `Identifier`:** Si `1.21.11` usa `net.minecraft.resources.Identifier`, haz *Find & Replace* de `ResourceLocation` → `Identifier` en `src/main/java/com/akarimod/`.
3. **`@EventBusSubscriber` (`ClientSetup.java`):** En NeoForge `1.21.6+` se eliminó el parámetro `bus = EventBusSubscriber.Bus.MOD`; si da error, déjalo como `@EventBusSubscriber(modid = AkariMod.MOD_ID, value = Dist.CLIENT)`.
4. **`LayeredDraw.Layer` (`AkariHudOverlay.java`):** En `1.21.6+` puede haberse renombrado a `GuiLayer`.
5. **`onRemove` (`AntiLPillarCoreBlock.java`):** En `1.21.5+`, `BlockBehaviour.onRemove` pasó a `affectNeighborsAfterRemoval(BlockState, ServerLevel, BlockPos, boolean)`.
6. **`player.serverLevel()` / `level.isClientSide`:** En `1.21.6+` `ServerPlayer#level()` ya devuelve `ServerLevel`, y en `1.21.9+` el campo `level.isClientSide` puede ser método `level.isClientSide()`.
7. **`pack.mcmeta`:** Verifica `pack_format` / `min_format` y `max_format` para recursos de `1.21.11`.
8. **Niebla/cielo (`CrimsonFogHandler.java`):** Si `ViewportEvent.ComputeFogColor` cambió de firma en `1.21.11`, ajústalo al evento/atributo de niebla vigente del MDK.
9. **Sonidos `.ogg`:** `sounds.json` tiene los IDs listos para añadir archivos `.ogg` en `src/main/resources/assets/akarimod/sounds/` durante la Fase 6.

## Lista de pruebas de validación (Fase 1)
- [ ] El mundo carga y aparece la pestaña creativa **Akari Mod — Post-Tercer Impacto**.
- [ ] En el bioma `akarimod:red_wasteland`, la niebla se vuelve carmesí y aparecen partículas de polvo rojo.
- [ ] Fuera de un Pilar Anti-L y bajo cielo abierto, el **Escáner WILLE** muestra Campo L activo y la cordura baja gradualmente.
- [ ] Colocar un **Núcleo de Pilar Anti-L** purifica el radio configurado (`48` bloques por defecto) y detiene el drenaje.
- [ ] Pisar `crystallized_core_fragment` descalza hace daño, lentitud y partículas rojas; equipar `worn_leather_boots` lo bloquea.
- [ ] Pulsar **`G`** alterna **Forma de Gato** (hitbox reducida `0.60 × 0.75`); al bajar cordura (ej. `/akari sanity 15`) aumentan velocidad (`+0%` a `+60%`), daño (`+0%` a `+95%`) y velocidad de ataque (`+0%` a `+35%`).
- [ ] Tomar `calming_tea` recupera cordura y aplica lentitud breve.
