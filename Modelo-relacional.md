## Aqui veremos las relaciones que hay en el modelo relacional

<table>
<thead>
  <tr>
    <th colspan="4">Modelo relacional</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td>Pokemon tiene características</td>
    <td>Pokemon tiene estadísticas</td>
    <td>Pokemon evoluciona pokemon</td>
    <td>Pokemon equipa objeto</td>
  </tr>
  <tr>
    <td>Pokemon conoce movimiento</td>
    <td>Movimiento pertenece tipo</td>
    <td>Movimiento provoca estado</td>
    <td>Entrenador equipa objeto</td>
  </tr>
  <tr>
    <td>Entrenador tiene pokemon</td>
    <td>Pokemon pertenece tipo</td>
    <td>Alto mando pertenece tipo</td>
    <td>Maquina contiene movimiento</td>
  </tr>
  <tr>
    <td colspan="2">Isa Objeto</td>
    <td colspan="2">Isa Entrenador</td>
  </tr>
  <tr>
    <td colspan="4">Resultado final</td>
  </tr>
</tbody>
</table>

### Pokemon tiene caracteristicas

![Pokemon tiene caracteristicas](https://github.com/RubenGonz/PokemonDb/blob/main/Imagenes/Relaciones/PokemonTieneCaracteristicas.png)

Un pokemon puede tener unas unicas caracteristicas distintivas.

Las caracteristicas son unicas y siempre estan presentes.


### Pokemon tiene estadisticas

![Pokemon tiene estadisticas](https://github.com/RubenGonz/PokemonDb/blob/main/Imagenes/Relaciones/PokemonTieneEstadisticasBase.png)

Un pokemon puede tener unas unicas estadisticas distintivas.

Las estadisticas son unicas y siempre estan presentes.


### Pokemon evoluciona a pokemon

![Pokemon evoluciona a pokemon](https://github.com/RubenGonz/PokemonDb/blob/main/Imagenes/Relaciones/PokemonEvolucionaPokemon.png)

Un pokemon puede evolucionar a otro pokemon o puede no evolucionar.

Las pokemon puede no haber evolucionado o haber evolucionado de varios pokemon.


### Pokemon equipa objeto

![Pokemon equipa objeto](https://github.com/RubenGonz/PokemonDb/blob/main/Imagenes/Relaciones/PokemonEquipaObjeto.png)

Un pokemon puede tener 1 objeto o ninguno.

Un objeto puede ser tenido por ningun pokemon o por muchos.


### Pokemon conoce moviniento

![Pokemon conoce movimiento](https://github.com/RubenGonz/PokemonDb/blob/main/Imagenes/Relaciones/PokemonConoceMovimiento.png)

Un pokemon conoce como minimo un movimiento.

Un movimiento puede ser conocido por muchos pokemon.


### Movimiento pertenece a tipo

![Movimiento pertenece a tipo](https://github.com/RubenGonz/PokemonDb/blob/main/Imagenes/Relaciones/MovimietnoPerteneceTipo.png)

Un movimiento tiene unicamente un tipo y es obligatorio.

Un tipo puede ser tenido por ningun movimiento o por muchos movimientos.


### Movimientos provoca estado 

![Movimiento provoca estado ](https://github.com/RubenGonz/PokemonDb/blob/main/Imagenes/Relaciones/MovimientoProvocaEstado.png)

Un movimiento puede ocasionar un unico estado o no provocarlo.

Un estado puede ser provocado por un movimiento como minimo para que este estado exista o puede ser provocado por varios movimientos.


### Entrenador equipa objecto

![Entrenador equipa objecto](https://github.com/RubenGonz/PokemonDb/blob/main/Imagenes/Relaciones/EntrenadorEquipaObjeto.png)

Un entrenador puede que no lleve objetos o puede llevar varios.

Un objeto puede que no lo lleve nadie o pueden llevarlo muchos entrenadores.


### Entrenador tiene pokemon

![Entrenador tiene pokemon](https://github.com/RubenGonz/PokemonDb/blob/main/Imagenes/Relaciones/EntrenadorTienePokemon.png)

Un entrenador tiene que tener un pokemon como minimo o varios.

Un pokemon puede ser tenido por ningun o un unico entrenador.


### Pokemon pertenece a tipo

![Pokemon pertenece a tipo](https://github.com/RubenGonz/PokemonDb/blob/main/Imagenes/Relaciones/PokemonPerteneceTipo.png)

Un pokemon tiene uno o varios tipos.

Un tipo puede ser tenido por ningun pokemon o por muchos pokemons.


### Isa objecto

![Isa objecto](https://github.com/RubenGonz/PokemonDb/blob/main/Imagenes/Relaciones/IsaObjeto.png)

Es una Isa donde todos los hijos contienen los atributos de esta y donde cuando se pertenezca a esta solo se podrá pertenecer a uno de los hijos.


### Isa entrenador

![Isa entrenador](https://github.com/RubenGonz/PokemonDb/blob/main/Imagenes/Relaciones/IsaEntrenador.png)

Es una Isa donde todos los hijos contienen los atributos de esta y donde cuando se pertenezca a esta solo se podrá pertenecer a uno de los hijos.


### Alto mando pertenece a tipo

![Alto mando pertenece a tipo](https://github.com/RubenGonz/PokemonDb/blob/main/Imagenes/Relaciones/AltoMandoPerteneceTipo.png)

Un entrenador de alto mando tiene un unico tipo.

Un tipo puede ser tenido un unico entrenador de alto mando.


### Maquina contiene movimiento

![Maquina contiene movimiento](https://github.com/RubenGonz/PokemonDb/blob/main/Imagenes/Relaciones/MaquinaContieneMovimiento.png)

Una maquina contiene un unico movimietno siempre.

Un movimiento puede ser contenido o no por una maquina.


### El resultado final seria: 
![Modelo Relacional](https://github.com/RubenGonz/PokemonDb/blob/main/Imagenes/Diagramas/ModeloRelacional.png)