## Aqui veremos las relaciones que hay en el modelo relacional

<div align="center">
<table>
<thead>
  <tr>
    <th colspan="4">Modelo relacional</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td><a href="#PokemonTieneCaracteristicas">Pokemon tiene características</a></td>
    <td><a href="#PokemonTieneEstadisticasBase">Pokemon tiene estadísticas base</a></td>
    <td><a href="#PokemonEvolucionaPokemon">Pokemon evoluciona pokemon</a></td>
    <td><a href="#PokemonEquipaObjeto">Pokemon equipa objeto</a></td>
  </tr>
  <tr>
    <td><a href="#PokemonConoceMovimiento">Pokemon conoce movimiento</a></td>
    <td><a href="#MovimientoPerteneceTipo">Movimiento pertenece tipo</a></td>
    <td><a href="#MovimientoProvocaEstado">Movimiento provoca estado</a></td>
    <td><a href="#EntrenadorEquipaObjeto">Entrenador equipa objeto</a></td>
  </tr>
  <tr>
    <td><a href="#EntrenadorTienePokemon">Entrenador tiene pokemon</a></td>
    <td><a href="#PokemonPerteneceTipo">Pokemon pertenece tipo</a></td>
    <td><a href="#AltoMandoPerteneceTipo">Alto mando pertenece tipo</a></td>
    <td><a href="#MaquinaContieneMovimiento">Maquina contiene movimiento</a></td>
  </tr>
  <tr>
    <th colspan="2"><a href="#IsaObjeto">Isa Objeto</a></th>
    <th colspan="2"><a href="#IsaEntrenador">Isa Entrenador</a></th>
  </tr>
  <tr>
    <th colspan="4"><a href="#ResultadoFinal">Resultado final</a></th>
  </tr>
</tbody>
</table>
</div>

<a id="PokemonTieneCaracteristicas"></a>
### Pokemon tiene caracteristicas

![Pokemon tiene caracteristicas](https://github.com/RubenGonz/PokemonDb/blob/main/Imagenes/Relaciones/PokemonTieneCaracteristicas.png)

Un pokemon puede tener unas unicas caracteristicas distintivas.

Las caracteristicas son unicas y siempre estan presentes.



<a id="PokemonTieneEstadisticasBase"></a>
### Pokemon tiene estadisticas base

![Pokemon tiene estadisticas](https://github.com/RubenGonz/PokemonDb/blob/main/Imagenes/Relaciones/PokemonTieneEstadisticasBase.png)

Un pokemon puede tener unas unicas estadisticas distintivas.

Las estadisticas son unicas y siempre estan presentes.



<a id="PokemonEvolucionaPokemon"></a>
### Pokemon evoluciona a pokemon

![Pokemon evoluciona a pokemon](https://github.com/RubenGonz/PokemonDb/blob/main/Imagenes/Relaciones/PokemonEvolucionaPokemon.png)

Un pokemon puede evolucionar a otro pokemon o puede no evolucionar.

Las pokemon puede no haber evolucionado o haber evolucionado de varios pokemon.



<a id="PokemonEquipaObjeto"></a>
### Pokemon equipa objeto

![Pokemon equipa objeto](https://github.com/RubenGonz/PokemonDb/blob/main/Imagenes/Relaciones/PokemonEquipaObjeto.png)

Un pokemon puede tener 1 objeto o ninguno.

Un objeto puede ser tenido por ningun pokemon o por muchos.



<a id="PokemonConoceMovimiento"></a>
### Pokemon conoce moviniento

![Pokemon conoce movimiento](https://github.com/RubenGonz/PokemonDb/blob/main/Imagenes/Relaciones/PokemonConoceMovimiento.png)

Un pokemon conoce como minimo un movimiento.

Un movimiento puede ser conocido por muchos pokemon.



<a id="MovimientoPerteneceTipo"></a>
### Movimiento pertenece a tipo

![Movimiento pertenece a tipo](https://github.com/RubenGonz/PokemonDb/blob/main/Imagenes/Relaciones/MovimietnoPerteneceTipo.png)

Un movimiento tiene unicamente un tipo y es obligatorio.

Un tipo puede ser tenido por ningun movimiento o por muchos movimientos.



<a id="MovimientoProvocaEstado"></a>
### Movimientos provoca estado 

![Movimiento provoca estado ](https://github.com/RubenGonz/PokemonDb/blob/main/Imagenes/Relaciones/MovimientoProvocaEstado.png)

Un movimiento puede ocasionar un unico estado o no provocarlo.

Un estado puede ser provocado por un movimiento como minimo para que este estado exista o puede ser provocado por varios movimientos.



<a id="EntrenadorEquipaObjeto"></a>
### Entrenador equipa objecto

![Entrenador equipa objecto](https://github.com/RubenGonz/PokemonDb/blob/main/Imagenes/Relaciones/EntrenadorEquipaObjeto.png)

Un entrenador puede que no lleve objetos o puede llevar varios.

Un objeto puede que no lo lleve nadie o pueden llevarlo muchos entrenadores.



<a id="EntrenadorTienePokemon"></a>
### Entrenador tiene pokemon

![Entrenador tiene pokemon](https://github.com/RubenGonz/PokemonDb/blob/main/Imagenes/Relaciones/EntrenadorTienePokemon.png)

Un entrenador tiene que tener un pokemon como minimo o varios.

Un pokemon puede ser tenido por ningun o un unico entrenador.



<a id="PokemonPerteneceTipo"></a>
### Pokemon pertenece a tipo

![Pokemon pertenece a tipo](https://github.com/RubenGonz/PokemonDb/blob/main/Imagenes/Relaciones/PokemonPerteneceTipo.png)

Un pokemon tiene uno o varios tipos.

Un tipo puede ser tenido por ningun pokemon o por muchos pokemons.



<a id="IsaObjeto"></a>
### Isa objecto

![Isa objecto](https://github.com/RubenGonz/PokemonDb/blob/main/Imagenes/Relaciones/IsaObjeto.png)

Es una Isa donde todos los hijos contienen los atributos de esta y donde cuando se pertenezca a esta solo se podrá pertenecer a uno de los hijos.



<a id="IsaEntrenador"></a>
### Isa entrenador

![Isa entrenador](https://github.com/RubenGonz/PokemonDb/blob/main/Imagenes/Relaciones/IsaEntrenador.png)

Es una Isa donde todos los hijos contienen los atributos de esta y donde cuando se pertenezca a esta solo se podrá pertenecer a uno de los hijos.



<a id="AltoMandoPerteneceTipo"></a>
### Alto mando pertenece a tipo

![Alto mando pertenece a tipo](https://github.com/RubenGonz/PokemonDb/blob/main/Imagenes/Relaciones/AltoMandoPerteneceTipo.png)

Un entrenador de alto mando tiene un unico tipo.

Un tipo puede ser tenido un unico entrenador de alto mando.



<a id="MaquinaContieneMovimiento"></a>
### Maquina contiene movimiento

![Maquina contiene movimiento](https://github.com/RubenGonz/PokemonDb/blob/main/Imagenes/Relaciones/MaquinaContieneMovimiento.png)

Una maquina contiene un unico movimietno siempre.

Un movimiento puede ser contenido o no por una maquina.



<a id="ResultadoFinal"></a>
### El resultado final seria: 

![Modelo Relacional](https://github.com/RubenGonz/PokemonDb/blob/main/Imagenes/Diagramas/ModeloRelacional.png)