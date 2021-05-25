#Los procedimientos y vistas de PokemonDb : 

<table>
<thead>
  <tr>
    <th colspan="2">Tenemos:</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td><a href="#Procedimiento">Procedimiento </td>
    <td><a href="#Vista">Vista</td>
  </tr>
</tbody>
</table>

<a id="Procedimiento"></a>
# Procedimientos : 

## InformacionPokemon

Procedimiento que enseña todo de un pokemon al pasarle el nombre del pokemon:

Enseña su numeroPokedex, el nombre, su peso , su altura , la especie , la habilidad principal, la categoria a la que pertenece, la vida, su ataque fisico, su defensa fisica, el ataque especial, la defensa especial y su velocidad. 

Por ejemplo al escribir:

Call InformacionPokemon("Dragonite");

El resultado de la consulta seria:

![InformacionPokemon](https://github.com/RubenGonz/PokemonDb/blob/main/Imagenes/Wiki/InformacionPokemon.png)


## MovimientosDePokemon

Procedimiento que muestra los movimientos de un pokemon 
te enseña los movimientos  de un pokemon 
ejemplo: 

Call MovimientosDePokemon("  ");  lo que va entre comillas es el nombre de pokemon 

![MovimientosDePokemon](https://github.com/RubenGonz/PokemonDb/blob/main/Imagenes/Wiki/MovimientosDePokemon.png)

Procedimiento que muestra la evolucion de un pokemon
te enseña la evolucion de un pokemon si es por intercambió , nivel , piedra  
ejemplo:

Call EvolucionDePokemon("  ");  lo que va entre comillas es el nombre de pokemon 

![EvolucionDePokemon](https://github.com/RubenGonz/PokemonDb/blob/main/Imagenes/Wiki/EvolucionDePokemon.png)

Procedimiento que muestra los pokemon de un entrenador
te enseña los pokemon de un entrenador la cantidad que tiene si son repetidos 
ejemplo:

![PokemonsDeEntrenador](https://github.com/RubenGonz/PokemonDb/blob/main/Imagenes/Wiki/PokemonsDeEntrenador.png)

Procedimiento que enseña los pokemon de un tipo
te enseña los tipo de un pokemon
ejemplo:

Call PokemonDeTipo("  ");  lo que va entre comillas es el Tipo 

![PokemonDeTipo](https://github.com/RubenGonz/PokemonDb/blob/main/Imagenes/Wiki/PokemonDeTipo.png)


***

<a id="Vista"></a>
### Vista: 

Vista de los pokemon que son starters
Te enseña todo los pokemon que son starters
ejemplo:

![PokemonStarters](https://github.com/RubenGonz/PokemonDb/blob/main/Imagenes/Wiki/PokemonStarters.png)

Vista de los movimientos que provocan estado
Te enseña todo los los movimientos que provocan estado
ejemplo:

![MovimientoConEstado](https://github.com/RubenGonz/PokemonDb/blob/main/Imagenes/Wiki/MovimientoConEstado.png)

Vista de los entrenadores con todas las medallas
Te enseña todo entrenadores con todas las medallas , el máximo de medallas son 8 
ejemplo:

![EntrenadoresCon8Medallas](https://github.com/RubenGonz/PokemonDb/blob/main/Imagenes/Wiki/EntrenadoresCon8Medallas.png)

Vista de los pokemon que equipan objeto
Te enseña todo los pokemon que tiene objeto
ejemplo:

![PokemonConObjetos](https://github.com/RubenGonz/PokemonDb/blob/main/Imagenes/Wiki/PokemonConObjetos.png)

Vista de los pokemon que evolucionan con piedra
Te enseña todo los pokemon  que evolucionan con una  piedra 
ejemplo:

![PokemonEvoluciona](https://github.com/RubenGonz/PokemonDb/blob/main/Imagenes/Wiki/PokemonEvolucionaConPiedra.png)