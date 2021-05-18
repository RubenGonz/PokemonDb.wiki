## Modelo relacional

Aqui veremos las relaciones que hay en el modelo relacional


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









### Isa objecto

![isa objecto](https://github.com/RubenGonz/PokemonDb/blob/develop/Imagenes/isa%20Objecto.png)

### Isa objecto
![isa entrenador](https://github.com/RubenGonz/PokemonDb/blob/develop/Imagenes/isa%20entrenador.png)

### Modelo relaciona completo
![Modelo Relaciona](https://github.com/RubenGonz/PokemonDb/blob/develop/Imagenes/Modelo%20Relacional.png)