# Vega Simulation Project Format

The Vega framework uses its own file format, which is an XML schema, for defining the HLA object and interaction classes that are to be published/subscribed by the federate as well as other miscellaneous properties. Every HLA federate authored with the framework requires a project file that adheres to the rules explained below.

## Example

Here's a sample project file for a federate that simulates a satellite that orbits the moon and communicates with vehicles on the lunar surface.
```xml
<?xml version="1.0" encoding="UTF-8" ?>
<Simulation Name="Satellite">
    <RtiConfiguration Host="localhost" Port="8989" Federation="SEETestEnvironment" />
    <Engine MinEntities="100" MaxEntities="250" MinComponents="100" MaxComponents="250"/>
    <FomModules>
        <Fom FilePath="resources/foms/SatSimFOM.xml" />
    </FomModules>
    <RequiredObjects>
        <Object Name="LunarRover" />
    </RequiredObjects>
    <ObjectClasses>
        <ObjectClass Name="HLAobjectRoot.PhysicalEntity" Archetype="satsim.archetypes.PhysicalEntity">
            <Attribute Name="name" Sharing="PublishSubscribe">
                <DataConverter Source="satsim.converters.HLAunicodeStringConverter" Trigger="0" />
            </Attribute>
            <Attribute Name="type" Sharing="PublishSubscribe">
                <DataConverter Source="satsim.converters.HLAunicodeStringConverter" Trigger="1" />
            </Attribute>
            <Attribute Name="status" Sharing="Subscribe">
                <DataConverter Source="satsim.converters.HLAunicodeStringConverter" Trigger="2" />
            </Attribute>
            <Attribute Name="state" Sharing="Publish">
                <DataConverter Source="satsim.converters.SpaceTimeCoordinateStateConverter" />
            </Attribute>
        </ObjectClass>
    </ObjectClasses>
    <InteractionClasses>
        <InteractionClass Name="HLAinteractionRoot.SpacecraftInfoRequest" Archetype="satsim.archetypes.SpacecraftInfoRequest" Sharing="Publish">
            <Parameter Name="name">
                <DataConverter Source="satsim.converters.HLAunicodeStringConverter" Trigger="3" />
            </Parameter>
            <Parameter Name="position">
                <DataConverter Source="satsim.converters.PositionConverter" />
            </Parameter>
        </InteractionClass>
    </InteractionClasses>
</Simulation>
```

## Top-Level Elements

### Simulation

The "root" element for the project file. The following mandatory attribute is required for this element:

* `Name`: The name to be used when connecting as a federate.

### RtiConfiguration

The configuration of the RTI that is running the HLA federation that the simulation needs to connect to. The following mandatory attributes are required for this element:

* `Host`: The name of the system hosting the federation.
* `Port`: The port number of the system hosting the federation.
* `Federation`: Name of the federation execution.

### Engine (Optional)

Settings for the [ECS engine](https://javadoc.io/doc/com.badlogicgames.ashley/ashley/latest/index.html) used by the simulation. Not defining this element will prompt the framework to roll with stored defaults. 

> [!WARNING]
> It is advised to provide a calculated value for these attributes, particularly because interactions can pile up (as entities) in the [interaction queue](https://atreia108.github.io/vega/io/github/atreia108/vega/core/HLAInteractionQueue.html). Otherwise, the simulation may run out of memory partway during execution.

The following attributes are supported for this element:

* `MinEntities` (Default: 1000): Initial number of pre-allocated entities.
* `MaxEntities` (Default: 5000): Maximum number of simulated entities.
* `MinComponents` (Default: 75): Initial size for the pool of each component type.
* `MaxComponents` (Default: 500): Maximum size for the pool of each component type.

### FomModules (Optional)

FOM extensions used by the simulation that need to be passed to the RTI immediately upon joining the federation. FOM files to be included are defined as `Fom` elements.

#### Fom

Definition of a FOM file. The following mandatory attributes are required for this element:

* `FilePath`: Absolute path to the FOM file.

### RequiredObjects (Optional)

As per the late-joiner initialization sequence in the [SpaceFOM p.80](https://cdn.ymaws.com/www.sisostandards.org/resource/resmgr/standards_products/siso-std-018-2020_srfom.pdf), this element defines objects that the simulation should wait to discover prior to beginning execution. Required objects are defined as `Object` elements.

#### Object

Definition of a required object. The following attribute is supported for this element:

* `Name`: The name of the HLA object instance that needs to be discovered.

### ObjectClasses (Optional)

HLA object classes that have to be declared to the RTI immediately upon joining the federation. An object class is defined as an `ObjectClass` element.

#### ObjectClass

An HLA object class that is to be declared to the RTI at runtime. The following attributes are supported for this element:

* `Name` (Mandatory): **Full** name of the object class such as `HLAobjectRoot.PhysicalEntity`.
* `Archetype` (Optional): The qualifying name of the archetype used to generate the ECS representation of a remote entity of this class. E.g., The Java class representing the archetype is `PhysicalEntity` and it resides in the `org.see.brunel.archetypes` package. Therefore, the value for this attribute will be `org.see.brunel.archetypes.PhysicalEntity`. 

> [!NOTE]
> If all of an object class' attributes are to be published only, defining an archetype is not necessary.

#### Attribute

The object class element also includes `Attribute` element(s) to define the attributes of the class. The following mandatory (XML) attributes are required for this element:

* `Name`: The name of the object class attribute.
* `Sharing`: The intent of using this attribute in the simulation i.e., whether it will be published, subscribed or both. Only `Publish`, `Subscribe`, and `PublishSubscribe` are valid values for this (XML) attribute.

An attribute is further required to have an associated `DataConverter` as a child element. See below for more on this topic.

### InteractionClasses (Optional)

HLA interaction classes that have to be declared to the RTI immediately upon joining the federation. An interaction class is defined as an `InteractionClass` element.

#### InteractionClass

An HLA interaction class that is to be declared to the RTI at runtime. The following attributes are supported for this element:

* `Name` (Mandatory): **Full** name of the interaction class such as `HLAinteractionRoot.SpacecraftInfoRequest`.
* `Archetype` (Optional): The qualifying name of the archetype used to generate the ECS representation of an interaction of this class. E.g., the Java class representing the archetype is `SpacecraftInfoRequest` and it resides in the `org.see.brunel.archetypes` package. Therefore, the value for this attribute will be `org.see.brunel.archetypes.SpacecraftInfoRequest`.
* `Sharing` (Mandatory): The intent of using this interaction in the simulation i.e., whether it will be published, subscribed or both. Only `Publish`, `Subscribe`, and `PublishSubscribe` are valid values for this attribute.

> [!NOTE]
> If the interaction class is to be published only, defining an archetype is not necessary.

#### Parameter

The interaction class element also includes `Parameter` element(s) to define the parameters of the class. The following mandatory attribute is required for this element:

* `Name`: The name of the interaction class parameter.

A parameter is further required to have an associated `DataConverter` as a child element. See below for more on the topic.

### DataConverter

HLA data is encoded into byte streams. Federates that publish data must encode its contents before sending it to the RTI. Subsequently, federates that receive data from the RTI must decode the data from that byte stream for use with a supported programming language such as C++/Java. 

Hence, the framework requires object class attributes and interaction class parameters to specify a `DataConverter` that can encode/decode their data. A data converter can be defined using a `DataConverter` element. The following attributes are supported for this element:

* `Source` (Mandatory): The qualifying name of the Java class for this data converter. E.g., The class representing the data converter is `HLAunicodeStringConverter` and it resides in the `org.see.brunel.converters` package. Therefore, the value for this attribute will be `org.see.brunel.converters.HLAunicodeStringConverter`.
* `Trigger` (Optional): Only required if this data converter is a [multi-converter](https://atreia108.github.io/vega/io/github/atreia108/vega/core/IMultiDataConverter.html). The trigger is the value that will be passed to the `encode()` and `decode()` methods. 

> [!CAUTION]
> Accidental repetition of trigger values across different object/interaction classes may cause the wrong cases to be executed leading to undefined behavior. The framework will only complain about duplicate trigger values in the *same* object/interaction class.