## Aqui veremos las entidades principales con sus atributos

<div align="center">
<table>
<thead>
  <tr>
    <th colspan="4">Especificaciones</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td><a href="#Pokemon">Pokemon</a></td>
    <td><a href="#Movimiento">Movimiento</a></td>
    <td><a href="#Objeto">Objeto</a></td>
    <td><a href="#ObjetoComun">Objeto_comun</a></td>
  </tr>
  <tr>
    <td><a href="#Maquina">Maquina</a></td>
    <td><a href="#Pokeball">Pokeball</a></td>
    <td><a href="#Caracteristica">Caracteristica</a></td>
    <td><a href="#EstadisticaBase">Estadistica_base</a></td>
  </tr>
  <tr>
    <td><a href="#Estado">Estado</a></td>
    <td><a href="#Entrenador">Entrenador</a></td>
    <td><a href="#Villano">Villano</a></td>
    <td><a href="#LiderGimnasio">Lider_gimnasio</a></td>
  </tr>
  <tr>
    <td><a href="#Entrenador_casual">Entrenador_casual</a></td>
    <td><a href="#CampeonLiga">Campeon_liga</a></td>
    <td><a href="#AltoMando">Alto_mando</a></td>
    <td><a href="#Tipo">Tipo</a></td>
  </tr>
</tbody>
</table>
</div>

<a id="Pokemon"></a>
## Pokémon 

Es una entidad fuerte  y tiene estos atributos:

<table>
<thead>
  <tr>
    <th>Imagen</th>
    <th>Atributos</th>
    <th>Descripcion</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td rowspan="2"><img src="https://github.com/RubenGonz/PokemonDb/blob/main/Imagenes/Entidades/Pokemon.png"/></td>
    <td>Numero_pokedex</td>
    <td>Es un numero que es unico por pokemon</td>
  </tr>
  <tr>
    <td>Nombre</td>
    <td>Es el nombre con el que se le llama a un pokemon</td>
  </tr>
</tbody>
</table>

<a id="Movimiento"></a>
## Movimiento

Es una entidad debil ya que depende de que la haga un pokemon y tiene estos atributos:

<table>
<thead>
  <tr>
    <th>Imagen</th>
    <th>Atributos</th>
    <th>Descripcion</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td rowspan="6"><img src="https://github.com/RubenGonz/PokemonDb/blob/main/Imagenes/Entidades/Movimiento.png"/></td>
    <td>Id</td>
    <td>Es un identificador que se le ha puesto a los movimientos para identificarlos</td>
  </tr>
  <tr>
    <td>Nombre</td>
    <td>Es el nombre por el que un entrenador indica al pokemon lo que quiere que haga</td>
  </tr>
  <tr>
    <td>Categoría</td>
    <td>Es una de los tres posibles tipos de movimiento que puede haber que son los de contacto, los de distancia y los de estado</td>
  </tr>
  <tr>
    <td>PP</td>
    <td>Es el numero de usos que puede hacer un pokémon de un movimiento</td>
  </tr>
  <tr>
    <td>Potencia</td>
    <td>Es el numero que indica el porcentaje de la fuerza del movimiento con respecto a la fuerza del pokemon</td>
  </tr>
  <tr>
    <td>Precisión</td>
    <td>Es el numero que indica el porcentaje de acierto del movimiento</td>
  </tr>
</tbody>
</table>

<a id="Objeto"></a>
## Objeto

Dentro de objetos tenemos varios tipos diferenciados que tratamos como otras entidades ( ISA):

<table>
<thead>
  <tr>
    <th>Imagen</th>
    <th>Atributos</th>
    <th>Descripcion</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td rowspan="3"><img src="https://github.com/RubenGonz/PokemonDb/blob/main/Imagenes/Entidades/Objeto.png"/></td>
    <td>Id_objeto</td>
    <td>Es un identificador que se le ha puesto a los objeto para identificarlos</td>
  </tr>
  <tr>
    <td>Nombre</td>
    <td>Es el nombre del objeto</td>
  </tr>
  <tr>
    <td>Modo_obtención</td>
    <td>Es el modo que consigues el objeto</td>
  </tr>
</tbody>
</table>

Objeto es padre de una Isa.

Dentro de la ISA entran :

<a id="ObjetoComun"></a>
## Objetos_comunes

Objetos_comunes: Es el tipo de objeto más habitual.

<table>
<thead>
  <tr>
    <th>Imagen</th>
    <th>Atributos</th>
    <th>Descripcion</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td rowspan="2"><img src="https://github.com/RubenGonz/PokemonDb/blob/main/Imagenes/Entidades/ObjetoComun.png"/></td>
    <td>Id_objeto_comun</td>
    <td>Es un identificador que se le ha puesto a los objetos comunes para identificarlos que corresponde con el identificador del objeto padre</td>
  </tr>
  <tr>
    <td>Efecto</td>
    <td>Es una descripcion de la utilidad del objeto</td>
  </tr>
</tbody>
</table>


<a id="Maquina"></a>
## Maquina

Maquina: Es una máquina que hace aprender a un pokémon un movimiento en específico pero se gasta.

<table>
<thead>
  <tr>
    <th>Imagen</th>
    <th>Atributos</th>
    <th>Descripcion</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td rowspan="2"><img src="https://github.com/RubenGonz/PokemonDb/blob/main/Imagenes/Entidades/Maquina.png"/></td>
    <td>Id_maquina</td>
    <td>Es un identificador que se le ha puesto a las maquinas para identificarlas que corresponde con el identificador del objeto padre</td>
  </tr>
  <tr>
    <td>Id_movimiento</td>
    <td>Es el identificador del movimiento que contiene</td>
  </tr>
</tbody>
</table>

<a id="Pokeball"></a>
## Pokeball

Pokeball: Es una esfera que sirve para capturar a los pokemon.

<table>
<thead>
  <tr>
    <th>Imagen</th>
    <th>Atributos</th>
    <th>Descripcion</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td rowspan="2"><img src="https://github.com/RubenGonz/PokemonDb/blob/main/Imagenes/Entidades/Pokeball.png"/></td>
    <td>Id_pokeball</td>
    <td>Es un identificador que se le ha puesto a las pokeballs para identificarlas que corresponde con el identificador del objeto padre</td>
  </tr>
  <tr>
    <td>Ratio</td>
    <td>Es un numero decimal que indica la posibilidad de que el pokemon sea capturado</td>
  </tr>
</tbody>
</table>

<a id="Caracteristica"></a>
## Característica

Es una entidad débil que depende de “Pokemon” y que tiene estos atributos:

<table>
<thead>
  <tr>
    <th>Imagen</th>
    <th>Atributos</th>
    <th>Descripcion</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td rowspan="6"><img src="https://github.com/RubenGonz/PokemonDb/blob/main/Imagenes/Entidades/Caracteristicas.png"/></td>
    <td>Id</td>
    <td>Es un identificador que se le ha puesto a las caractersiticas para identificarlas</td>
  </tr>
  <tr>
    <td>Peso</td>
    <td>Es un numero que indica cuanto pesa un pokémon</td>
  </tr>
  <tr>
    <td>Altura</td>
    <td>Es un numero que indica cuanto mide un pokémon</td>
  </tr>
  <tr>
    <td>Especie</td>
    <td>Es el nombre de la especie de pokemon a la que pertenece</td>
  </tr>
  <tr>
    <td>Habilidad</td>
    <td>Es el nombre de la habilidad del pokémon</td>
  </tr>
  <tr>
    <td>Categoría</td>
    <td>Es un atributo que divide los pokémon en legendarios, semi-legendarios,comunes o iniciales</td>
  </tr>
</tbody>
</table>

<a id="EstadisticaBase"></a>
## Estadisticas_base

Es una entidad débil que depende de “Pokemon” y que tiene estos atributos:

<table>
<thead>
  <tr>
    <th>Imagen</th>
    <th>Atributos</th>
    <th>Descripcion</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td rowspan="7"><img src="https://github.com/RubenGonz/PokemonDb/blob/main/Imagenes/Entidades/EstadisticasBase.png"/></td>
    <td>Id_estadisticas_base</td>
    <td>Es un identificador que se le ha puesto a las estadisticas para identificarlas</td>
  </tr>
  <tr>
    <td>Ps_base</td>
    <td>Es el numero que indica la cantidad de vida que tiene un pokemon</td>
  </tr>
  <tr>
    <td>Ataque_base</td>
    <td>Es el numero que indica la cantidad de ataque fisico que tiene un pokemon</td>
  </tr>
  <tr>
    <td>Defensa_base</td>
    <td>Es el numero que indica la cantidad de defensa fisica que tiene un pokemon</td>
  </tr>
  <tr>
    <td>Ataque_especial_base</td>
    <td>Es el numero que indica la cantidad de ataque a distancia que tiene un pokemon</td>
  </tr>
  <tr>
    <td>Defensa_especial_base</td>
    <td>Es el numero que indica la cantidad de defensa a distancia que tiene un pokemon</td>
  </tr>
  <tr>
    <td>Velocidad_base</td>
    <td>Es un numero que indica la velocidad que tiene un pokemon</td>
  </tr>
</tbody>
</table>

<a id="Estado"></a>
## Estado

Es una entidad debil ya que depende de los movimientos y que tiene estos atributos:

<table>
<thead>
  <tr>
    <th>Imagen</th>
    <th>Atributos</th>
    <th>Descripcion</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td rowspan="4"><img src="https://github.com/RubenGonz/PokemonDb/blob/main/Imagenes/Entidades/Estado.png"/></td>
    <td>Id_estado</td>
    <td>Es un identificador que se le ha puesto a los estados para identificarlos</td>
  </tr>
  <tr>
    <td>Nombre</td>
    <td>Es el nombre por el que se le conoce al estado</td>
  </tr>
  <tr>
    <td>Persistencia</td>
    <td>Es un numero, 1 o 2 donde se indica si el estado es duradero o pasajero</td>
  </tr>
  <tr>
    <td>Efecto</td>
    <td>Es una descripcion que describe lo que ocasiona el estado</td>
  </tr>
</tbody>
</table>

<a id="Entrenador"></a>
## Entrenador

Dentro de entrenador tenemos varios tipos diferenciados que tratamos como otras entidades ( ISA):

<table>
<thead>
  <tr>
    <th>Imagen</th>
    <th>Atributos</th>
    <th>Descripcion</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td rowspan="2"><img src="https://github.com/RubenGonz/PokemonDb/blob/main/Imagenes/Entidades/Entrenador.png"/></td>
    <td>Id_entredador</td>
    <td>Es un identificador que se le ha puesto a los entrenadores para identificarlos</td>
  </tr>
  <tr>
    <td>Nombre</td>
    <td>Es el nombre por el que se le conoce al entrenador</td>
  </tr>
</tbody>
</table>

Entrenador es padre de una Isa.

Dentro de la ISA entran :

<a id="Villano"></a>
## Villano 

Villano: Es un entrenador que tiene fines malvados.

<table>
<thead>
  <tr>
    <th>Imagen</th>
    <th>Atributos</th>
    <th>Descripcion</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td rowspan="2"><img src="https://github.com/RubenGonz/PokemonDb/blob/main/Imagenes/Entidades/Villano.png"/></td>
    <td>Id_entrenador</td>
    <td>Es un identificador que se le ha puesto a los villanos para identificarlos que corresponde con el identificador del entrenador padre</td>
  </tr>
  <tr>
    <td>Proposito</td>
    <td>Es una descripcion del propósito que tiene el villano</td>
  </tr>
</tbody>
</table>

<a id="LiderGimnasio"></a>
## Lider_gimnasio

Lider_gimnasio: Es un entrenador que lidera un gimnasio y combate contra otros entrenadores para ver si es digno de su medalla.

<table>
<thead>
  <tr>
    <th>Imagen</th>
    <th>Atributos</th>
    <th>Descripcion</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td rowspan="2"><img src="https://github.com/RubenGonz/PokemonDb/blob/main/Imagenes/Entidades/LiderGimnasio.png"/></td>
    <td>Id_entrenador</td>
    <td>Es un identificador que se le ha puesto a los lideres de gimnasio para identificarlos que corresponde con el identificador del entrenador padre</td>
  </tr>
  <tr>
    <td>Medalla</td>
    <td>El numero de medalla que le da a los entrenadores casuales</td>
  </tr>
</tbody>
</table>

<a id="EntrenadorCasual"></a>
## Entrenador_casual

Entrenador_casual: Es el entrenador mas comun que se mueve por el mapa con el fin de vencer al campeon.

<table>
<thead>
  <tr>
    <th>Imagen</th>
    <th>Atributos</th>
    <th>Descripcion</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td rowspan="2"><img src="https://github.com/RubenGonz/PokemonDb/blob/main/Imagenes/Entidades/EntrenadorCasual.png"/></td>
    <td>Id_entrenador</td>
    <td>Es un identificador que se le ha puesto a los entrenadores casuales para identificarlos que corresponde con el identificador del entrenador padre</td>
  </tr>
  <tr>
    <td>Cantidad_medallas</td>
    <td>Es la cantidad de medallas que el entrenador ha conseguido</td>
  </tr>
</tbody>
</table>

<a id="CampeonLiga"></a>
## Campeon_liga

Campeon_liga: Es el entrenador mas fuerte de la region.

<table>
<thead>
  <tr>
    <th>Imagen</th>
    <th>Atributos</th>
    <th>Descripcion</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td rowspan="2"><img src="https://github.com/RubenGonz/PokemonDb/blob/main/Imagenes/Entidades/CampeonLiga.png"/></td>
    <td>Id_entrenador</td>
    <td>Es un identificador que se le ha puesto a los campeones de liga para identificarlos que corresponde con el identificador del entrenador padre</td>
  </tr>
  <tr>
    <td>Region</td>
    <td>Region de donde son campeones</td>
  </tr>
</tbody>
</table>

<a id="AltoMando"></a>
## Alto_mando

Alto_mando: Son los entrenadores que protegen al campeon de liga.

<table>
<thead>
  <tr>
    <th>Imagen</th>
    <th>Atributos</th>
    <th>Descripcion</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td rowspan="2"><img src="https://github.com/RubenGonz/PokemonDb/blob/main/Imagenes/Entidades/AltoMando.png"/></td>
    <td>Id_entrenador</td>
    <td>Es un identificador que se le ha puesto a los alto mando para identificarlos que corresponde con el identificador del entrenador padre</td>
  </tr>
  <tr>
    <td>Tipo_principal</td>
    <td>El tipo principal de los pokemon que usan</td>
  </tr>
</tbody>
</table>


<a id="Tipo"></a>
## Tipo

Es una entidad fuerte y tiene estos atributos:

<table>
<thead>
  <tr>
    <th>Imagen</th>
    <th>Atributos</th>
    <th>Descripcion</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td rowspan="2"><img src="https://github.com/RubenGonz/PokemonDb/blob/main/Imagenes/Entidades/Tipo.png"/></td>
    <td>Nombre</td>
    <td>Nombre identificatorio del tipo</td>
  </tr>
  <tr>
    <td>Color</td>
    <td>Color principal con el que se le representa</td>
  </tr>
</tbody>
</table>