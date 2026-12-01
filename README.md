# Comparador de pólizas Todo Riesgo – Cavca Agencia de Seguros

Página web estática con la que los asesores comerciales de Cavca comparan hasta 3 productos premium de seguros Todo Riesgo para autos y descargan el cuadro en PDF para enviarlo por WhatsApp.

- Todo funciona en el navegador. No necesita servidor, cuenta ni inicio de sesión.
- El PDF se arma en el navegador con jsPDF y jsPDF-AutoTable, cargados desde cdnjs.
- Se pueden compartir enlaces con productos ya elegidos, por ejemplo `.../#sura-bolivar-axa`.

## Actualizar la base de coberturas
Los datos están en `index.html`, dentro de `const D = {...}`. Cuando llegue un Excel nuevo hay que regenerar ese bloque, revisar las diferencias contra la versión anterior y, una vez aprobadas, subir el `index.html` actualizado.

Base actual: Excel "Productos Auto que se Cotizarán para 2027", del 30 de noviembre de 2026.

> Resumen informativo. Las coberturas, límites y deducibles definitivos son los del clausulado y la póliza que emita cada aseguradora.
