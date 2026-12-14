# Hogarmio Category Predictor Demo

Prototipo público de interfaz para una herramienta interna de consulta de categorías de Mercado Libre México (MLM).

## Estado actual

- Página demostrativa estática.
- Permite introducir un título y explorar un ejemplo visual de los resultados.
- Los candidatos, nombres de categorías y atributos de la vista previa son ilustrativos; no son resultados oficiales.
- La página todavía no llama a la API de Mercado Libre.
- No solicita ni almacena credenciales, tokens o datos de cuenta.
- No crea, modifica ni publica artículos.

## Integración prevista

La versión conectada consultará el predictor oficial:

`GET https://api.mercadolibre.com/sites/MLM/domain_discovery/search?q={TITULO}&limit=3`

La llamada requiere un Access Token en el encabezado `Authorization: Bearer`. Las credenciales y los tokens deberán manejarse en un backend seguro, nunca exponerse en el JavaScript público del navegador.

Después de elegir una categoría, la aplicación podrá consultar sus atributos mediante:

`GET https://api.mercadolibre.com/categories/{CATEGORY_ID}/attributes`

## Publicar con GitHub Pages

1. Abre **Settings → Pages** en este repositorio.
2. En **Build and deployment**, selecciona **Deploy from a branch**.
3. Selecciona la rama **main** y la carpeta **/(root)**.
4. Pulsa **Save**.

La URL esperada será:

https://sry12101-svg.github.io/hogarmio-category-predictor-demo/

La disponibilidad puede tardar unos minutos después de activar Pages.
