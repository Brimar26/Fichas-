
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Ficha de Matemáticas - MateVida Digital</title>
    <style>
        body { font-family: Arial, sans-serif; background-color: #f4f4f9; padding: 20px; }
        .ficha-container { 
            background: white; 
            max-width: 800px; 
            margin: auto; 
            padding: 30px; 
            border: 1px solid #ddd; 
            border-radius: 8px;
            box-shadow: 0 4px 10px rgba(0,0,0,0.1);
        }
        .header-ficha { border-bottom: 2px solid #2ecc71; margin-bottom: 20px; padding-bottom: 10px; }
        h1 { color: #2c3e50; font-size: 24px; }
        .ejercicios-table { width: 100%; border-collapse: collapse; margin-top: 20px; }
        .ejercicios-table td { padding: 20px; border: 1px solid #eee; text-align: center; font-size: 20px; width: 50%; }
        
        /* Botón de impresión (no sale al imprimir) */
        .no-print { 
            text-align: center; 
            margin-top: 20px; 
        }
        .btn-print { 
            background: #2ecc71; color: white; border: none; padding: 12px 25px; 
            border-radius: 5px; cursor: pointer; font-size: 16px; font-weight: bold;
        }
        .btn-print:hover { background: #27ae60; }

        @media print {
            .no-print { display: none; }
            body { background: white; padding: 0; }
            .ficha-container { border: none; box-shadow: none; width: 100%; }
        }
    </style>
</head>
<body>

<div class="ficha-container">
    <div class="header-ficha">
        <h1>MateVida Digital: Guía de Ejercicios #01</h1>
        <p><strong>Tema:</strong> Operaciones Fundamentales (Suma y Resta)</p>
        <p><strong>Estudiante:</strong> __________________________________________</p>
    </div>

    <p>Resuelve las siguientes operaciones. Recuerda revisar bien las "llevadas".</p>

    <table class="ejercicios-table">
        <tr>
            <td> 456 <br> + 289 <br> <hr> </td>
            <td> 932 <br> - 457 <br> <hr> </td>
        </tr>
        <tr>
            <td> 1,250 <br> + 3,475 <br> <hr> </td>
            <td> 5,000 <br> - 1,284 <br> <hr> </td>
        </tr>
    </table>

    <div class="no-print">
        <hr>
        <p>¿Listo para trabajar? Puedes ver la guía aquí o imprimirla para tu cuaderno.</p>
        <button class="btn-print" onclick="window.print()">🖨️ Imprimir Guía de Ejercicios</button>
    </div>
</div>

</body>
</html>
