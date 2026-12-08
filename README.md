# Deli-rico administración

Sistema administrativo de la pastelería Deli-rico, hecho como una sola página HTML.

## Qué hace
- Pedidos con fecha de entrega, anticipo y saldo
- Entregas del día y de la semana
- Clientes con sus cumpleaños y fechas especiales (recordatorio por WhatsApp)
- Proveedores, materias primas, compras (tickets) e inventario
- Botón "Descargar respaldo" (solo dueño): baja todos los datos a un Excel
- Recetas con costo, margen y precio sugerido, y gastos fijos del mes (solo para el dueño)

## Cómo funciona hoy
`index.html` corre como artifact de Claude. Usa dos servicios que da Claude:
- `claude.use('db')`: base de datos de documentos (colecciones `pedidos`, `clientes`, `proveedores`, `materias`, `compras`, `recetas`, `ajustes` y `privado`).
- `claude.use('user')`: identifica si quien abre la app es el dueño.
- `claude.use('downloads')`: entrega el archivo de respaldo .xlsx (generado en el navegador, sin librerías).

La colección `privado` (márgenes y gastos fijos) tiene una regla para que solo el dueño la lea y escriba.

## Para correrla fuera de Claude
Hay que reemplazar esas dos llamadas por Firebase (Firestore y Authentication). La API de la base ya es casi igual a Firestore: `collection().doc().set/update/delete` y `onSnapshot`.
