### Esta App esta dedicada a hacer consulta de la  [base de datos de pokemonDb](https://github.com/RubenGonz/PokemonDb/wiki/PokemonDb-base-de-datos)

Las consultas pueden ser de buscar a eliminar , insertar  y modificar .

la aplicación tiene com el patron  mvc 


la aplicación va estar distribuida por lo siguiente : 
 
Api : 

> |Villano|EntrenadorCasual|AltoMando|
> |------------|-----------|-----------|
> |Villano|EntrenadorCasual|AltoMando|
> |LiderGimnasio|CampeonLiga|Entrenador|
> |EntrenadorEquipa|Objeto|Pokeball|
> |ObjetoComun|Maquina|PokemonEquipa|
> |Pokemon|Tiene|Evoluciona|
> |Caracteristicas|EstadisticasBase|Pertenece|
> |Conoce|Estado|Tipo|
> |Movimiento|Provoca|

controller : 

Este componente es el que responde a la interacción (eventos) que hace el usuario en la interfaz y realiza las peticiones al modelo para pasar estos a la vista. 
> PokemonController


exception
> PokemonException

modelo : 

Es donde esta toda la lógica del negocio, la representación de todo el sistema incluido la interacción con una base de datos, si es que el programa asi lo requiere.
> PokemonModelo


vista : 

Representa la interfaz de usuario y todas las herramientas con las cuales el usario hace uso del programa.
> App

