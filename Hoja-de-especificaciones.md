
 ## Pokémon 

Es una entidad fuerte  y tiene estos atributos:

| atributos |Descripcion|
| ------------- | ------------- |
| Numero_pokedex |Es un int que actúa como la primary key de la entidad pokémon. |
| Nombre | Es un int que actúa como la primary key de la entidad pokémon.    |



## Movimiento

 es una entidad ..  y  tiene estos atributos:

| atributos |Descripcion|
| ------------- | ------------- |
| Id |Es un int que actúa como la primary key de la entidad movimiento. |
| Nombre |Es un varchar con el que nos referimos al nombre del movimiento.|
| Categoría |Es un enum que tiene las dos posibles categorías de un movimiento, |
| PP |Es un int con la cantidad de usos que puede hacer un pokémon de un movimiento.|
| Potencia |Es un int con la potencia del movimiento. |
| Precisión | Es un int con la precisión del movimiento.|

## Objeto

Dentro de objetos tenemos varios tipos diferenciados que tratamos como otras entidades ( ISA):

pero objecto tiene atributos :

| atributos |Descripcion|
| ------------- | ------------- |
| Id_objeto |Es un int que actúa como la primary key de la entidad objeto. |
| Nombre |Es un varchar con el que nos referimos al nombre del movimiento.|
|Modo_obtención|Es el modo que consigues el objeto|

dentro de la ISA entran :

 #### Objetos_comunes

Objetos_comunes: Es el tipo de objeto más habitual.

| atributos |Descripcion|
| ------------- | ------------- |
| Id_objeto_comun |Es un int que actúa como la primary key de la entidad objeto_comun. |
| Efecto|Es un varchar con el que nos referimos al efecto que tiene .|

####  Maquina

Maquina: Es una máquina que hace aprender a un pokémon un movimiento en específico pero se gasta.

| atributos |Descripcion|
| ------------- | ------------- |
| Id_maquina_tecnica |Es un int que actúa como la primary key de la entidad maquina_tecnica . |
| Id_movimiento|Es un int que actúa como la foreing key de la entidad movimiento .|

#### Pokeball


| atributos |Descripcion|
| ------------- | ------------- |
| Id_pokeball |Es un int que actúa como la primary key de la entidad objeto |
| Ratio|Es un float que es el porcentaje que tiene la pokeball en aciertos|



## Característica

 Es una entidad débil que depende de “Pokemon” y que tiene estos atributos:

| atributos |Descripcion|
| ------------- | ------------- |
| Id |Es un int que actúa como la primary key de la entidad característica|
| Peso|Es un float con el peso del pokémon|
|Altura|Es un float con la altura del pokémon|
|Especie| Es un varchar con el nombre de la especie del pokémon|
|Habilidad|Es un varchar con el nombre de la habilidad del pokémon|
|Categoría| Es un enum que divide los pokémon en legendarios, comunes, iniciales|


## Estadisticas_base

Es una entidad débil que depende de “Pokemon” y que tiene estos atributos:

| atributos |Descripcion|
| ------------- | ------------- |
| Id_estadisticas_base |Es un int que actúa como la primary key de la entidad estadisticas_base|
| Ps_base| Es un int son los puntos de salud del pokemon |
|Ataque_base|Es un int el ataque que tiene un pokemon  |
|defensa_base|Es un int la defensa que tiene un pokemon  |
|Ataque_especial_base|Es un int el ataque especial que tiene un pokemon|
|Defensa_especial_base|Es un int la defensa especial que tiene un pokemon |
|Velocidad_base|Es un int la velocidad que tiene un pokemon|

## Estado

Es una entidad  y que tiene estos atributos:

| atributos |Descripcion|
| ------------- | ------------- |
| Id_estado |Es un int que actúa como la primary key de la entidad estadisticas_base|
| Nombre|Es un varchar con el que nos referimos al nombre del movimiento|
|Persistencia| Es boolean puede tener duración  o no el estado |
|Efecto|Es un varchar describe lo que ocasiona  |

## Entrenador

Dentro de entrenador tenemos varios tipos diferenciados que tratamos como otras entidades ( ISA):

pero objecto tiene entrenador :

| atributos |Descripcion|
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
