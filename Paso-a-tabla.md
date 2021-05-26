## Aqui veremos las nuevas entidades que se crean debido a las reglas del paso a tabla.

<div align="center">
<table>
<thead>
  <tr>
    <th colspan="4">Paso a tabla</th>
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
    <td colspan="2"><a href="#IsaObjeto">Isa Objeto</a></td>
    <td colspan="2"><a href="#IsaEntrenador">Isa Entrenador</a></td>
  </tr>
  <tr>
    <td colspan="4"><a href="#ResultadoFinal">Resultado final</a></td>
  </tr>
</tbody>
</table>
</div>

<a id="PokemonTieneCaracteristicas"></a>
### Pokemon tiene caracteristicas

<div align="center"><img src="https://github.com/RubenGonz/PokemonDb/blob/main/Imagenes/Relaciones/PokemonTieneCaracteristicas.png"></div>

Tenemos una relacion 1:1 

Esto significa que se propaga la clave de un lado a otro.



<a id="PokemonTieneEstadisticasBase"></a>
### Pokemon tiene estadisticas base

![Pokemon tiene estadisticas](https://github.com/RubenGonz/PokemonDb/blob/main/Imagenes/Relaciones/PokemonTieneEstadisticasBase.png)

Tenemos una relacion 1:1 

Esto significa que se propaga la clave de un lado a otro.



<a id="PokemonEvolucionaPokemon"></a>
### Pokemon evoluciona a pokemon

![Pokemon evoluciona a pokemon](https://github.com/RubenGonz/PokemonDb/blob/main/Imagenes/Relaciones/PokemonEvolucionaPokemon.png)

Tenemos una relacion 1:N 

Esto significa que se crea una tabla nueva con las claves primarias de cada tabla y los atributos de la relacion.



<a id="PokemonEquipaObjeto"></a>
### Pokemon equipa objeto

![Pokemon equipa objeto](https://github.com/RubenGonz/PokemonDb/blob/main/Imagenes/Relaciones/PokemonEquipaObjeto.png)

Tenemos una relacion 1:N 

Esto significa que se crea una tabla nueva con las claves primarias de cada tabla y los atributos de la relacion.



<a id="PokemonConoceMovimiento"></a>
### Pokemon conoce moviniento

![Pokemon conoce movimiento](https://github.com/RubenGonz/PokemonDb/blob/main/Imagenes/Relaciones/PokemonConoceMovimiento.png)

Tenemos una relacion N:N 

Esto significa que se crea una tabla nueva con las claves primarias de cada tabla y los atributos de la relacion.



<a id="MovimientoPerteneceTipo"></a>
### Movimiento pertenece a tipo

![Movimiento pertenece a tipo](https://github.com/RubenGonz/PokemonDb/blob/main/Imagenes/Relaciones/MovimietnoPerteneceTipo.png)

Tenemos una relacion 1:N 

Esto significa que se crea una tabla nueva con las claves primarias de cada tabla y los atributos de la relacion, pero en este caso por comodidad de las tablas se ha propagado la clave de tipo a movimiento.



<a id="MovimientoProvocaEstado"></a>
### Movimientos provoca estado 

![Movimiento provoca estado ](https://github.com/RubenGonz/PokemonDb/blob/main/Imagenes/Relaciones/MovimientoProvocaEstado.png)

Tenemos una relacion 1:1 

Esto significa que se propaga la clave de un lado a otro.



<a id="EntrenadorEquipaObjeto"></a>
### Entrenador equipa objecto

![Entrenador equipa objecto](https://github.com/RubenGonz/PokemonDb/blob/main/Imagenes/Relaciones/EntrenadorEquipaObjeto.png)

Tenemos una relacion N:N 

Esto significa que se crea una tabla nueva con las claves primarias de cada tabla y los atributos de la relacion.



<a id="EntrenadorTienePokemon"></a>
### Entrenador tiene pokemon

![Entrenador tiene pokemon](https://github.com/RubenGonz/PokemonDb/blob/main/Imagenes/Relaciones/EntrenadorTienePokemon.png)

Tenemos una relacion N:N 

Esto significa que se crea una tabla nueva con las claves primarias de cada tabla y los atributos de la relacion.



<a id="PokemonPerteneceTipo"></a>
### Pokemon pertenece a tipo

![Pokemon pertenece a tipo](https://github.com/RubenGonz/PokemonDb/blob/main/Imagenes/Relaciones/PokemonPerteneceTipo.png)

Tenemos una relacion N:N 

Esto significa que se crea una tabla nueva con las claves primarias de cada tabla y los atributos de la relacion.



<a id="IsaObjeto"></a>
### Isa objecto

![Isa objecto](https://github.com/RubenGonz/PokemonDb/blob/main/Imagenes/Relaciones/IsaObjeto.png)

Tenemos una relacion 1:1 

Esto significa que se propaga la clave de un lado a otro, en este caso los hijos tendrian la clave del padre.



<a id="IsaEntrenador"></a>
### Isa entrenador

![Isa entrenador](https://github.com/RubenGonz/PokemonDb/blob/main/Imagenes/Relaciones/IsaEntrenador.png)

Tenemos una relacion 1:1 

Esto significa que se propaga la clave de un lado a otro, en este caso los hijos tendrian la clave del padre.



<a id="AltoMandoPerteneceTipo"></a>
### Alto mando pertenece a tipo

![Alto mando pertenece a tipo](https://github.com/RubenGonz/PokemonDb/blob/main/Imagenes/Relaciones/AltoMandoPerteneceTipo.png)

Tenemos una relacion 1:1 

Esto significa que se propaga la clave de un lado a otro.



<a id="MaquinaContieneMovimiento"></a>
### Maquina contiene movimiento

![Maquina contiene movimiento](https://github.com/RubenGonz/PokemonDb/blob/main/Imagenes/Relaciones/MaquinaContieneMovimiento.png)

Tenemos una relacion 1:1 

Esto significa que se propaga la clave de un lado a otro.



<a id="ResultadoFinal"></a>
## El resultado seria:

![Paso a tabla](https://github.com/RubenGonz/PokemonDb/blob/main/Imagenes/Diagramas/PasoATabla.png)