### **setHeader($tipo);**

```html+php

/**
*  Função para configurar codificação da página
*  @access public 
*  @param string $tipo = ('UTF-8' ou 'ISO')
*/

/* Require class arquivo */
require "Essenciais.class.php";

/* Instancia classs */
$obj = new Essenciais();

/* Run Função */
$obj->setHeader("UTF-8");




 