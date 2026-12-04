# Kyoz

Dos variantes oscuras para [Zed](https://zed.dev): una de fondo profundo para
habitaciones tenues y otra de carbón más claro para espacios iluminados.

## Variantes

| Tema          | Apariencia | Fondo     |
| ------------- | ---------- | --------- |
| **Kyoz**      | Oscuro     | `#24252B` |
| **Kyoz Día**  | Oscuro     | `#33343B` |

## Paleta

| Rol            | Kyoz      | Kyoz Día   |
| -------------- | --------- | ---------- |
| Fondo          | `#24252B` | `#33343B`  |
| Editor         | `#292A30` | `#393B43`  |
| Texto          | `#D0D0CB` | `#D4D3CE`  |
| Texto atenuado | `#A09BAD` | `#B7B5C0`  |
| Acento         | `#AA9BD6` | `#B9ADE0`  |
| Palabra clave  | `#C292B5` | `#D1A3C4`  |
| Función        | `#8FBA9A` | `#9ECAA5`  |
| Cadena         | `#C7B982` | `#D7C994`  |
| Tipo           | `#8FAEC8` | `#9BBBD7`  |
| Comentario     | `#9693A1` | `#B7B5C0`  |
| Error          | `#D18F8B` | `#D89692`  |

## Instalación

1. Abre `zed: extensions` y busca **Kyoz**.
2. Pulsa **Install**.
3. Elige el tema con `theme selector: toggle` (`cmd-k cmd-t` / `ctrl-k ctrl-t`).

### Extensión de desarrollo

Para probar cambios localmente:

1. Clona el repositorio.
2. En `zed: extensions`, pulsa **Install Dev Extension** y elige la carpeta del
   repositorio.

## Uso

Para usar Kyoz Día como tema oscuro predeterminado:

```json
{
  "theme": {
    "mode": "dark",
    "dark": "Kyoz Día"
  }
}
```

## Desarrollo

- Los temas se definen en `themes/kyoz.json` según el
  [esquema de Zed](https://zed.dev/schema/themes/v0.2.0.json).
- Tras editarlos, reconstruye la extensión desde `zed: extensions`
  (menú `⋯` → **Rebuild**).
