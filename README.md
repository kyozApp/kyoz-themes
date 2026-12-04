# Kyoz

Temas oscuro y claro para [Zed](https://zed.dev): modernos, de bajo contraste y
pensados para reducir la fatiga visual en sesiones prolongadas.

## Variantes

| Tema           | Apariencia | Fondo     |
| -------------- | ---------- | --------- |
| **Kyoz**       | Oscuro     | `#222129` |
| **Kyoz Light** | Claro      | `#EFEDE7` |

## Paleta

| Rol            | Kyoz      | Kyoz Light |
| -------------- | --------- | ---------- |
| Fondo          | `#222129` | `#EFEDE7`  |
| Editor         | `#282730` | `#F6F4EE`  |
| Texto          | `#D8D6D1` | `#44433F`  |
| Texto atenuado | `#A09BAD` | `#74716B`  |
| Acento         | `#AA9BD6` | `#6555AB`  |
| Palabra clave  | `#C292B5` | `#986F89`  |
| Función        | `#8FC49B` | `#4F805C`  |
| Cadena         | `#D0C58F` | `#887543`  |
| Tipo           | `#91AFCB` | `#4F7198`  |
| Comentario     | `#928BA7` | `#77738F`  |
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
