# Kyoz

Temas oscuro y claro para [Zed](https://zed.dev): modernos, de bajo contraste y
pensados para reducir la fatiga visual en sesiones prolongadas.

## Variantes

| Tema           | Apariencia | Fondo     |
| -------------- | ---------- | --------- |
| **Kyoz**       | Oscuro     | `#1F1E28` |
| **Kyoz Light** | Claro      | `#F2F0E8` |

## Paleta

| Rol            | Kyoz      | Kyoz Light |
| -------------- | --------- | ---------- |
| Fondo          | `#1F1E28` | `#F2F0E8`  |
| Editor         | `#25242F` | `#FAF8F2`  |
| Texto          | `#E4E4DF` | `#3D3D38`  |
| Texto atenuado | `#9A95B0` | `#6F6F66`  |
| Acento         | `#A896E6` | `#644AC9`  |
| Palabra clave  | `#C486B8` | `#A3144D`  |
| Función        | `#7FCF8F` | `#14710A`  |
| Cadena         | `#D6D67E` | `#846E15`  |
| Tipo           | `#6ABFB5` | `#036A96`  |
| Comentario     | `#857CA8` | `#635D97`  |
| Error          | `#E09A8A` | `#CB3A2A`  |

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

Para seguir la apariencia del sistema:

```json
{
    "theme": {
        "mode": "system",
        "dark": "Kyoz",
        "light": "Kyoz Light"
    }
}
```

## Desarrollo

- Los temas se definen en `themes/kyoz.json` según el
  [esquema de Zed](https://zed.dev/schema/themes/v0.2.0.json).
- Tras editarlos, reconstruye la extensión desde `zed: extensions`
  (menú `⋯` → **Rebuild**).
