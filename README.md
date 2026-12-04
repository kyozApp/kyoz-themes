# Kyoz

Dos variantes oscuras para [Zed](https://zed.dev): una de fondo profundo para
habitaciones tenues y otra de carbón más claro para espacios iluminados.

## Variantes

| Tema          | Apariencia | Fondo     |
| ------------- | ---------- | --------- |
| **Kyoz**      | Oscuro     | `#24252B` |
| **Kyoz Día**  | Oscuro     | `#2B2C33` |

## Paleta

| Rol            | Kyoz      | Kyoz Día   |
| -------------- | --------- | ---------- |
| Fondo          | `#24252B` | `#2B2C33`  |
| Editor         | `#292A30` | `#33353C`  |
| Texto          | `#D0D0CB` | `#DEDED9`  |
| Texto atenuado | `#A09BAD` | `#AAA8B3`  |
| Acento         | `#AA9BD6` | `#AA9BD6`  |
| Palabra clave  | `#C292B5` | `#C292B5`  |
| Función        | `#8FBA9A` | `#8FBA9A`  |
| Cadena         | `#C7B982` | `#C7B982`  |
| Tipo           | `#8FAEC8` | `#8FAEC8`  |
| Comentario     | `#9693A1` | `#AAA8B3`  |
| Error          | `#D18F8B` | `#D18F8B`  |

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

Para usar Kyoz como tema oscuro predeterminado:

```json
{
  "theme": {
    "mode": "dark",
    "dark": "Kyoz"
  }
}
```

## Desarrollo

- Los temas se definen en `themes/kyoz.json` según el
  [esquema de Zed](https://zed.dev/schema/themes/v0.2.0.json).
- Tras editarlos, reconstruye la extensión desde `zed: extensions`
  (menú `⋯` → **Rebuild**).
