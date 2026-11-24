# Pruebas y evidencias

## Casos de prueba
| Caso | Procedimiento | Resultado esperado |
|---|---|---|
| Crear producto | Registrar producto en administración | Aparece en catálogo y persistencia |
| Modificar precio | Editar desde administración | Catálogo recibe el cambio |
| Comprar | Añadir producto al carrito y confirmar | Se registra pedido y actualiza stock |
| CQRS | Comparar tablas command y query | Se observa separación de lectura/escritura |
| Kafka | Consultar registros de publicación/consumo | Evento se transmite al Query Service |
| Broadcast | Abrir dos pestañas y editar producto | Ambas reciben actualización sin recargar |

## Capturas del proyecto


