
 ## Pokémon 

Es una entidad fuerte  y tiene estos atributos:

| Atributos |Descripcion|
| ------------- | ------------- |
| Numero_pokedex |Es un numero que es unico por pokemon. |
| Nombre | Es el nombre con el que se le llama a un pokemon.   |


## Movimiento

 es una entidad debil ya que depende de que la haga un pokemon y tiene estos atributos:

| Atributos |Descripcion|
| ------------- | ------------- |
| Id |Es un identificador que se le ha puesto a los movimientos para identificarlos. |
| Nombre |Es el nombre por el que un entrenador indica al pokemon lo que quiere que haga.|
| Categoría |Es una de los tres posibles tipos de movimiento que puede haber que son los de contacto, los de distancia y los de estado |
| PP |Es el numero de usos que puede hacer un pokémon de un movimiento.|
| Potencia |Es el numero que indica el porcentaje de la fuerza del movimiento con respecto a la fuerza del pokemon. |
| Precisión | Es el numero que indica el porcentaje de acierto del movimiento.|

## Objeto

Dentro de objetos tenemos varios tipos diferenciados que tratamos como otras entidades ( ISA):

pero objecto tiene atributos :

| Atributos |Descripcion|
| ------------- | ------------- |
| Id_objeto |Es un identificador que se le ha puesto a los objeto para identificarlos.|
| Nombre |Es el nombre del objeto.|
|Modo_obtención|Es el modo que consigues el objeto|

Objeto es padre de una Isa.

Dentro de la ISA entran :

## Objetos_comunes

Objetos_comunes: Es el tipo de objeto más habitual.

| Atributos |Descripcion|
| ------------- | ------------- |
| Id_objeto_comun |Es un identificador que se le ha puesto a los objetos comunes para identificarlos que corresponde con el identificador del objeto padre. |
| Efecto|Es una descripcion de la utilidad del objeto.|

##  Maquina

Maquina: Es una máquina que hace aprender a un pokémon un movimiento en específico pero se gasta.

| Atributos |Descripcion|
| ------------- | ------------- |
| Id_maquina_tecnica |Es un identificador que se le ha puesto a las maquinas para identificarlas que corresponde con el identificador del objeto padre. |
| Id_movimiento|Es el identificador del movimiento que contiene.|

## Pokeball

Pokeball: Es una esfera que sirve para capturar a los pokemon.

| Atributos |Descripcion|
| ------------- | ------------- |
| Id_pokeball |Es un identificador que se le ha puesto a las pokeballs para identificarlas que corresponde con el identificador del objeto padre. |
| Ratio|Es un numero decimal que indica la posibilidad de que el pokemon sea capturado.|

## Característica

Es una entidad débil que depende de “Pokemon” y que tiene estos atributos:

| Atributos |Descripcion|
| ------------- | ------------- |
| Id |Es un identificador que se le ha puesto a las caractersiticas para identificarlas.|
| Peso|Es un numero que indica cuanto pesa un pokémon|
|Altura|Es un numero que indica cuanto mide un pokémon|
|Especie|Es el nombre de la especie de pokemon a la que pertenece|
|Habilidad|Es el nombre de la habilidad del pokémon|
|Categoría| Es un atributo que divide los pokémon en legendarios, semi-legendarios,comunes o iniciales|

## Estadisticas_base

Es una entidad débil que depende de “Pokemon” y que tiene estos atributos:

| Atributos |Descripcion|
| ------------- | ------------- |
| Id_estadisticas_base |Es un identificador que se le ha puesto a las estadisticas para identificarlas.|
| Ps_base| Es el numero que indica la cantidad de vida que tiene un pokemon |
|Ataque_base|Es el numero que indica la cantidad de ataque fisico que tiene un pokemon  |
|defensa_base|Es el numero que indica la cantidad de defensa fisica que tiene un pokemon  |
|Ataque_especial_base|Es el numero que indica la cantidad de ataque a distancia que tiene un pokemon |
|Defensa_especial_base|Es el numero que indica la cantidad de defensa a distancia que tiene un pokemon |
|Velocidad_base|Es un numero que indica la velocidad que tiene un pokemon|

## Estado

Es una entidad debil ya que depende de los movimientos y que tiene estos atributos:

| Atributos |Descripcion|
| ------------- | ------------- |
| Id_estado |Es un identificador que se le ha puesto a las estadisticas para identificarlas.|
| Nombre|Es el nombre por el que se le conoce al estado|
|Persistencia| Es un numero, 1 o 2 donde se indica si el estado es duradero o pasajero |
|Efecto|Es una descripcion que describe lo que ocasiona el estado |

## Entrenador

Dentro de entrenador tenemos varios tipos diferenciados que tratamos como otras entidades ( ISA):

pero objecto tiene entrenador :

| Atributos |Descripcion|
| ------------- | ------------- |
| Id_entredador|Es un int que actúa como la primary key de la entidad entredaror|
| Nombre|Es un varchar con el que nos referimos al nombre delentrenador|

dentro de la ISA entran :

#### Villano 

| atributos |Descripcion|
| ------------- | ------------- |
| Id_entrenador|Es un int que actúa como la primary key de la entidad entredaror|
| Proposito |Es una descripcion del propósito que tiene el villano|

#### Lider_gimnasio

| atributos |Descripcion|
| ------------- | ------------- |
| Id_entrenador|Es un int que actúa como la primary key de la entidad entredaror|
| Medalla |El numero de medalla que tiene |

#### Entrenador_casual

| atributos |Descripcion|
| ------------- | ------------- |
| Id_entrenador|Es un int que actúa como la primary key de la entidad entredaror|
| Cantidad_medallas ||

#### Campeon_liga

| atributos |Descripcion|
| ------------- | ------------- |
| Id_entrenador|Es un int que actúa como la primary key de la entidad entredaror|
| Region ||

#### Alto_mando

| atributos |Descripcion|
| ------------- | ------------- |
| Id_entrenador|Es un int que actúa como la primary key de la entidad entredaror|
| Tipo_principal ||

### Tipo

Es una entidad   y tiene estos atributos:

| atributos |Descripcion|
| ------------- | ------------- |
| nombre||
| Color||
