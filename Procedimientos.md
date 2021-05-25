#Los procedimientos y vistas de PokemonDb : 

<table>
<thead>
  <tr>
    <th rowspan="5"><a href="#Procedimiento">Procedimientos</a></th>
    <td><a href="#InformacionPokemon">InformacionPokemon</a></td>
  </tr>
  <tr>
    <td><a href="#MovimientosDePokemon">MovimientosDePokemon</a></td>
  </tr>
  <tr>
    <td><a href="#EvolucionDePokemon">EvolucionDePokemon</a></td>
  </tr>
  <tr>
    <td><a href="#PokemonsDeEntrenador">PokemonsDeEntrenador</a></td>
  </tr>
  <tr>
    <td><a href="#PokemonDeTipo">PokemonDeTipo</a></td>
  </tr>
</thead>
<tbody>
  <tr>
    <th rowspan="5"><a href="#Vista">Vistas</a></th>
    <td><a href="#PokemonStarters">PokemonStarters</a></td>
  </tr>
  <tr>
    <td><a href="#MovimientosConEstado">MovimientosConEstado</a></td>
  </tr>
  <tr>
    <td><a href="#EntrenadorCon8Medallas">EntrenadorCon8Medallas</a></td>
  </tr>
  <tr>
    <td><a href="#PokemonConObjetos">PokemonConObjetos</a></td>
  </tr>
  <tr>
    <td><a href="#PokemonEvoluciona">PokemonEvoluciona</a></td>
  </tr>
</tbody>
</table>


<a id="Procedimiento"></a>
# Procedimientos : 

<a id="InformacionPokemon"></a>
## InformacionPokemon

Procedimiento que enseña todo de un pokemon al pasarle el nombre del pokemon:

Enseña su numeroPokedex, el nombre, su peso , su altura , la especie , la habilidad principal, la categoria a la que pertenece, la vida, su ataque fisico, su defensa fisica, el ataque especial, la defensa especial y su velocidad. 

Por ejemplo al escribir:

Call InformacionPokemon("Dragonite");

El resultado de la consulta seria:

![InformacionPokemon](https://github.com/RubenGonz/PokemonDb/blob/main/Imagenes/Wiki/InformacionPokemon.png)


<a id="MovimientosDePokemon"></a>
## MovimientosDePokemon

Procedimiento que muestra los movimientos de un pokemon 

Enseña los movimientos de un pokemon, tenga los que tenga.

Por ejemplo al escribir:
 
Call MovimientosDePokemon("Dragonite");

El resultado de la consulta seria:

![MovimientosDePokemon](https://github.com/RubenGonz/PokemonDb/blob/main/Imagenes/Wiki/MovimientosDePokemon.png)


<a id="EvolucionDePokemon"></a>
## EvolucionDePokemon

Procedimiento que muestra la evolucion de un pokemon

Enseña el nombre del pokemon introducido, el nombre de la evolucion del pokemon y el modo en el que evoluciona.  

Por ejemplo al escribir:

Call EvolucionDePokemon("Kadabra");

El resultado de la consulta seria:

![EvolucionDePokemon](https://github.com/RubenGonz/PokemonDb/blob/main/Imagenes/Wiki/EvolucionDePokemon.png)


<a id="PokemonsDeEntrenador"></a>
## PokemonsDeEntrenador

Procedimiento que muestra los pokemon de un entrenador

Enseña los nombres de los pokemon del entrenador que le introducimos y nos especifica la cantidad de estos que tiene. 

Por ejemplo al escribir:

Call PokemonsDeEntrenador("Giovanni");

El resultado de la consulta seria:

![PokemonsDeEntrenador](https://github.com/RubenGonz/PokemonDb/blob/main/Imagenes/Wiki/PokemonsDeEntrenador.png)


<a id="PokemonDeTipo"></a>
## PokemonDeTipo

Procedimiento que enseña los nombres de los pokemon de un tipo indicado

Enseña los nombres de los pokemon que pertenezcan al tipo y el tipo

Por ejemplo al escribir:

Call PokemonDeTipo("Fuego"); 

El resultado de la consulta seria:

![PokemonDeTipo](https://github.com/RubenGonz/PokemonDb/blob/main/Imagenes/Wiki/PokemonDeTipo.png)


***

<a id="Vista"></a>
# Vista: 


<a id="PokemonStarters"></a>
## PokemonStarters

Vista de los nombres de los pokemon que tienen como categoria "starter"

Enseña el nombre de los pokemon y la categoria del mismo

Por ejemplo al escribir:

Select * from PokemonStarters;

El resultado de la consulta seria:

![PokemonStarters](https://github.com/RubenGonz/PokemonDb/blob/main/Imagenes/Wiki/PokemonStarters.png)


<a id="MovimientoConEstado"></a>
## MovimientoConEstado

Vista de los movimientos que provocan estado

Enseña los nombres de los movimientos que provocan estado y el nombre del estado que provocan

Por ejemplo al escribir:

Select * from MovimientoConEstado;

El resultado de la consulta seria:

![MovimientoConEstado](https://github.com/RubenGonz/PokemonDb/blob/main/Imagenes/Wiki/MovimientoConEstado.png)


<a id="EntrenadoresCon8Medallas"></a>
## EntrenadoresCon8Medallas

Vista de los entrenadores con todas las medallas

Enseña el nombre de los entrenadores con todas las 8 medallas e indica la cantidad de medallas al lado 

Por ejemplo al escribir:

Select * from EntrenadoresCon8Medallas;

El resultado de la consulta seria:

![EntrenadoresCon8Medallas](https://github.com/RubenGonz/PokemonDb/blob/main/Imagenes/Wiki/EntrenadoresCon8Medallas.png)


<a id="PokemonConObjetos"></a>
## PokemonConObjetos

Vista de los pokemon que equipan objetos

Enseña el nombre del pokemon y el objeto que quipa consigo

Por ejemplo al escribir:

Select * from PokemonConObjetos;

El resultado de la consulta seria:

![PokemonConObjetos](https://github.com/RubenGonz/PokemonDb/blob/main/Imagenes/Wiki/PokemonConObjetos.png)


<a id="PokemonEvoluciona"></a>
## PokemonEvoluciona

Vista de los pokemon que evolucionan con piedra

Enseña el nombre del pokemon y al lado el modo en el que evoluciona 

Por ejemplo al escribir:

Select * from PokemonEvoluciona;

El resultado de la consulta seria:

![PokemonEvoluciona](https://github.com/RubenGonz/PokemonDb/blob/main/Imagenes/Wiki/PokemonEvolucionaConPiedra.png)