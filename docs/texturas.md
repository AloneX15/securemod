# Cambiar y animar las texturas de SecureMod

Todas las texturas del mod son PNG de **16×16** y están en:

```
src/main/resources/assets/securemod/textures/
├── block/
└── item/
```

> No edites nada dentro de `versions/*/build/generated/`: se regenera en cada compilación y pierdes los cambios.
> Los recursos de `src/main/resources/` se comparten entre todas las versiones (26.1.2 y 26.2) vía Stonecutter.

---

## 1. Qué se puede cambiar

### Bloques (`textures/block/`)

| Textura | Qué es | Se usa en |
|---|---|---|
| `keypad.png` / `keypad_on.png` | Cara frontal del teclado (apagado / activado) | Bloque `keypad` e ítem `keypad` |
| `card_reader.png` / `card_reader_on.png` | Cara frontal del lector de tarjetas | Bloque e ítem `card_reader` |
| `biometric_scanner.png` / `biometric_scanner_on.png` | Cara frontal del escáner biométrico | Bloque e ítem `biometric_scanner` |
| `security_panel_side.png` | Lados y base de los tres paneles de arriba | `keypad`, `card_reader`, `biometric_scanner` (y sus `_on`) |
| `passcode_barrel_side.png` | Lados del barril con clave | `passcode_barrel` |
| `passcode_barrel_top.png` | Tapa cerrada | `passcode_barrel` |
| `passcode_barrel_top_open.png` | Tapa abierta | `passcode_barrel_open` |
| `passcode_barrel_bottom.png` | Base | `passcode_barrel` |
| `reinforced_oak_door_top.png` / `_bottom.png` | Mitad superior / inferior de la puerta de roble | `reinforced_oak_door` (todas las variantes abierta/cerrada) |
| `reinforced_iron_door_top.png` / `_bottom.png` | Mitad superior / inferior de la puerta de hierro | `reinforced_iron_door` (todas las variantes) |
| `reinforced_iron_trapdoor.png` | Trampilla de hierro | `reinforced_iron_trapdoor` (arriba, abajo, abierta) |
| `reinforced_oak_planks.png` | Tablones reforzados | `reinforced_oak_fence_gate` (y sus variantes), partículas de `passcode_chest` |

### Ítems (`textures/item/`)

| Textura | Ítem |
|---|---|
| `keycard_lv1.png` … `keycard_lv5.png` | Tarjetas de acceso nivel 1 a 5 |
| `padlock.png` | Candado |
| `card_writer.png` | Grabador de tarjetas |
| `admin_tool.png` | Herramienta de admin |
| `universal_modifier.png` | Modificador universal |
| `universal_block_remover.png` | Eliminador universal de bloques |
| `reinforced_oak_door.png` | Ítem de la puerta de roble |
| `reinforced_iron_door.png` | Ítem de la puerta de hierro |

### Notas sobre casos especiales

- **Ítems de los paneles** (`keypad`, `card_reader`, `biometric_scanner`): reutilizan la textura del bloque (`textures/block/...`). Al cambiar la textura del bloque cambia también el ítem.
- **`passcode_chest`**: su modelo JSON solo define la partícula (`reinforced_oak_planks`). El aspecto del cofre en sí no viene de un PNG de `textures/`, así que **no se cambia solo con sustituir un PNG**. Revisa el renderer del bloque en el código antes de tocarlo.
- **`reinforced_oak_fence_gate`**: no tiene PNG propio, usa `reinforced_oak_planks.png`.

---

## 2. Cómo cambiar una textura

1. Pinta tu textura en Blockbench (o en el editor que uses).
2. Guárdala como PNG con **el mismo nombre** que la original y del **mismo tamaño** (16×16), o con un tamaño proporcional (32×32, 64×64…) si quieres más detalle.
3. Sustituye el archivo en `textures/block/` o `textures/item/`.
4. Recompila:

```
./gradlew build
```

Si cambias el nombre de un archivo, actualiza también el JSON del modelo que lo usa (`models/block/*.json` o `models/item/*.json`), donde aparece como `securemod:block/<nombre>` o `securemod:item/<nombre>`.

### Probar rápido sin recompilar

Crea un resource pack con la misma ruta (`assets/securemod/textures/block/keypad.png`), actívalo en el juego y recarga con **F3 + T**.

---

## 3. Cómo animar una textura

Minecraft anima texturas sin código: solo necesita una **tira de fotogramas** y un archivo `.mcmeta`.

### Paso 1: la tira de fotogramas

Apila los fotogramas en vertical en un solo PNG. Todos deben ser cuadrados y del mismo tamaño.

| Fotogramas | Tamaño del PNG (base 16×16) |
|---|---|
| 2 | 16×32 |
| 4 | 16×64 |
| 8 | 16×128 |

Con resolución 32×32 serían 32×64, 32×128, etc. La altura debe ser siempre un múltiplo exacto del ancho.

### Paso 2: el archivo `.mcmeta`

Debe llamarse igual que el PNG más `.mcmeta` y estar en la misma carpeta. Ejemplo para `keypad_on.png`:

`textures/block/keypad_on.png.mcmeta`

```json
{
  "animation": {
    "frametime": 4,
    "interpolate": false
  }
}
```

| Campo | Qué hace |
|---|---|
| `frametime` | Ticks que dura cada fotograma (20 ticks = 1 segundo). |
| `interpolate` | `true` mezcla suavemente entre fotogramas. |
| `frames` | Opcional. Orden y tiempos personalizados. |

Ejemplo con orden propio (ida y vuelta) y tiempo individual:

```json
{
  "animation": {
    "frametime": 3,
    "frames": [0, 1, 2, 3, 2, 1]
  }
}
```

```json
{
  "animation": {
    "frames": [
      { "index": 0, "time": 20 },
      { "index": 1, "time": 4 },
      { "index": 2, "time": 4 }
    ]
  }
}
```

### Paso 3: nada más

Los modelos JSON **no se tocan**: siguen apuntando a la misma textura y Minecraft detecta la animación por sí mismo.

### Ideas por bloque

- **`keypad_on`, `card_reader_on`, `biometric_scanner_on`**: animación de pantalla o parpadeo al activarse. Es el lugar ideal, porque solo se anima cuando el bloque está activo.
- **`keypad`, `card_reader`, `biometric_scanner`**: luz de espera o pantalla en reposo.
- **`security_panel_side`**: ten en cuenta que afecta a los tres paneles a la vez.
- **`passcode_barrel_top_open`**: efecto de brillo al estar abierto.

---

## 4. Modelos 3D propios con Blockbench

Si además de la textura quieres cambiar la forma:

1. Crea el modelo en formato **Java Block/Item**.
2. Expórtalo a `models/block/<nombre>.json` (o `models/item/` para ítems).
3. Comprueba que las rutas de textura sean `securemod:block/<nombre>` y que el PNG exista.
4. Ten en cuenta que los paneles comparten el modelo `security_panel.json` (una pieza plana de 10×2×12 con las texturas `#front` y `#side`). Si lo cambias, afecta a los tres.

---

## 5. Errores habituales

| Síntoma | Causa probable |
|---|---|
| Textura rosa y negra (faltante) | Nombre o ruta del PNG distintos a los del modelo. |
| Error de animación en el log | La altura del PNG no es múltiplo del ancho, o los fotogramas no son cuadrados. |
| La animación no se mueve | El `.mcmeta` no está junto al PNG o su nombre no coincide exactamente (`nombre.png.mcmeta`). |
| El cambio no aparece | Estás editando `build/generated/` en lugar de `src/main/resources/`, o no has recompilado/recargado. |
| Cambié un panel y se cambiaron los tres | `security_panel_side.png` y `security_panel.json` son compartidos. |
