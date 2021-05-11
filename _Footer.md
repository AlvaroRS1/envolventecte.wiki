# Importación de archivos IDF generados para simulación energética con EnergyPlus.
_Hay disponibles varias versiones de EnergyPlus, para esta entrada voy a centrarme en la versión V9.0_

## Espacios del edificio 

!-   ===========  ALL OBJECTS IN CLASS: ZONE ===========

Zone,
    ,                 	!- Name
    ,          		!- Direction of Relative North {deg}
    ,			!- X,Y,Z  {m}
    ,                   !- Type
    ,                   !- Multiplier
    ,           	!- Ceiling Height {m}
    ,                   !- Volume {m3}
    ,                   !- Floor Area {m2}
    ,                   !- Zone Inside Convection Algorithm
    ,                   !- Zone Outside Convection Algorithm
    ;                   !- Part of Total Floor Area

Aspectos relevantes a almacenar en tabla de Espacios del edificio:
* **Nombre**.
* Los datos de **altura**, **volumen **y **superficie **pueden estar completos o no.
* **Type**: no se emplea (aunque se podría estudiar indicar el tipo de espacio; Acondicionado - 0, No acondicionado - 1, No habitable - 2).
* **Part of Total Floor Area**: Podria servir para indicar espacios excluidos de la envolvente térmica.

Los espacios se definen geométricamente por los cerramientos que lo componen; calculo de altura, volumen y superficie.
Para generalizar la caracterización del tipo de espacio:
### Espacios no habitables:
No contienen un objeto asignado al espacio que simule ocupación.
* El objeto básico que simula la ocupación es **People**: 

!-   ===========  ALL OBJECTS IN CLASS: PEOPLE ===========

People,
    ,       	!- Name
    ,           !- Zone or ZoneList Name
    ,  		!- Number of People Schedule Name
    ,           !- Number of People Calculation Method
    ,           !- Number of People
    ,           !- People per Zone Floor Area {person/m2}
    ,           !- Zone Floor Area per Person {m2/person}
    ,           !- Fraction Radiant
    ,           !- Sensible Heat Fraction
    ,           !- Activity Level Schedule Name
    ,           !- Carbon Dioxide Generation Rate {m3/s-W}
    ,           !- Enable ASHRAE 55 Comfort Warnings
    ,           !- Mean Radiant Temperature Calculation Type
    ,           !- Surface Name/Angle Factor List Name
    ,           !- Work Efficiency Schedule Name
    ,  		!- Clothing Insulation Calculation Method
    ,           !- Clothing Insulation Calculation Method Schedule Name
    ,           !- Clothing Insulation Schedule Name
    ,           !- Air Velocity Schedule Name
    ;           !- Thermal Comfort Model 1 Type

_Este objeto puede estar asociado a una zona o a una lista de zonas_

* Otra posibilidad es el objeto **OtherEquipment**:
!-   ===========  ALL OBJECTS IN CLASS: OTHEREQUIPMENT ===========

OtherEquipment,
    ,                        !- Name
    ,                        !- Fuel Type
    ,                        !- Zone or ZoneList Name
    ,                        !- Schedule Name
    ,          		     !- Design Level Calculation Method
    ,                        !- Design Level {W}
    ,                        !- Power per Zone Floor Area {W/m2}
    ,                        !- Power per Person {W/person}
    ,                        !- Fraction Latent
    ,                        !- Fraction Radiant
    ,                        !- Fraction Lost
    ,                        !- Carbon Dioxide Generation Rate {m3/s-W}
    ;                        !- End-Use Subcategory

### Espacios habitable no acondicionados:
Los espacios habitables acondicionados cuentan con termostatos. (A no ser que estemos tratando con edificios pasivos sin sistemas de climatización)
* El objeto básico que simula los termostatos es **ThermostatSetpoint:DualSetpoint,**:  

!-   ===========  ALL OBJECTS IN CLASS: THERMOSTATSETPOINT:DUALSETPOINT ===========

ThermostatSetpoint:DualSetpoint,
    ,  !- Name
    ,  !- Heating Setpoint Temperature Schedule Name
    ;  !- Cooling Setpoint Temperature Schedule Name
