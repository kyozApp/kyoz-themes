# Kyoz

Dos variantes oscuras para [Zed](https://zed.dev), inspiradas en la paleta de
Dracula Pro con acentos moderados: una de fondo profundo para habitaciones
tenues y otra más clara para espacios iluminados.

## Variantes

| Tema          | Apariencia | Fondo     |
| ------------- | ---------- | --------- |
| **Kyoz**      | Oscuro     | `#22212C` |
| **Kyoz Día**  | Oscuro     | `#322F3C` |

## Paleta

| Rol            | Kyoz      | Kyoz Día   |
| -------------- | --------- | ---------- |
| Fondo          | `#22212C` | `#322F3C`  |
| Editor         | `#282630` | `#3B3946`  |
| Texto          | `#D4D2DC` | `#D8D6DE`  |
| Texto atenuado | `#A49CBE` | `#AFA9C2`  |
| Acento         | `#A997E5` | `#B3A3E8`  |
| Palabra clave  | `#D49BB8` | `#D9A6C1`  |
| Función        | `#99C58F` | `#A4C99A`  |
| Cadena         | `#D7C980` | `#D8CD99`  |
| Tipo           | `#A8B5DD` | `#ABBCE0`  |
| Comentario     | `#A49CBE` | `#AFA9C2`  |
| Error          | `#D8968B` | `#DCA097`  |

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
