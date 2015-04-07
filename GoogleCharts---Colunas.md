### Exemplo
```html+php
<?php 
require "GoogleChartsColunas.class.php";

$obj = new GoogleChartsColunas();

/* Carrega Bibliotecas */
$obj->initGoogleJs();

/* Configuracao Colunas */
$obj->setColunas('
	[  ["Element", "", { role: "style" } ],
	["teste", 23, "#2f96b4"]
	]');
	
/* Configuracao ColunasView */
$obj->setColunasView('
	[0, 1,
		{
            calc: "stringify",
			sourceColumn: 1,
            type: "string",
            role: "annotation"
        },
    2]');	
	
/* Options */
$obj->setOptions('
	title: "Total de Dias",
    width: 1150,
    height:270,
    bar: {groupWidth: "55%"},
    legend: { position: "none" }
');	

/* Executa script no ID informado */
$obj->runScript("idGrafico");
?>

<!-- Saida HTML -->
<div id="idGrafico"> </div>
