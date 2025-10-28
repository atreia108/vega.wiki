Welcome to the first part of this tutorial series  which covers the basics of using [Vega](https://www.github.com/atreia108/vega) - an open-source Java library designed to simplify the development of HLA simulations that conform to the SpaceFOM standard.

In this part, we will set up a local development environment for this tutorial, which could also hopefully serve as a useful starting point for your own simulation(s).

## Getting Started

### Acquiring the Master and Reference Frame Publisher Federates

Assuming that you or your team is affiliated with the Simulation Exploration Experience (SEE) program, you will have access or can request access to the [SEE repository](https://github.com/FlaSpaceInst/SEE-Sim-Smackdown/tree/master) hosted by the [Florida Space Institute](https://github.com/FlaSpaceInst) organization. For the purpose of this tutorial, we are interested in the `SpaceMaster` and `SpaceReferenceFramePublisher` (hereby referred to as SRFP) federates. These will be our Master and Root Reference Frame Publisher federates (see end of page).

The download link for the `SpaceMaster` is provided in the `Federates/PitchSpaceMaster.txt` file. The SRFP is located in the same directory as `SpaceMaster`; you will most likely have to clone the entire repository to get the SRFP federate (huge download size, I know).

#### SpaceMaster

Once the SpaceMaster is downloaded, extract the ZIP file into a convenient location. Only the `SpaceMaster` directory is relevant to us. Inside the `conf` directory, make changes to the following fields:

```
master.federation.federationname = "SEETestEnvironment"
...
master.federation.rootreferenceframepublisher = "SpaceReferenceFramePublisher"
```

All this really does is tell the program that: (a) Our test federation execution will be called "SEETestEnvironment". (b) The root reference frame publisher for this SpaceFOM-compliant federation will be called "SpaceReferenceFramePublisher".

#### SpaceReferenceFramePublisher

Once you've downloaded the contents of the entire repository, move the SRFP directory to a convenient place so that it can be opened in the Eclipse IDE. Depending on whether or not you've created a dedicated workspace for this tutorial (recommended approach), the project can be opened by clicking on `File > Open Projects from File System > Directory` and navigating to the SRFP directory's location. The project should now show up in your Package/Project Explorer view.

At this point, Eclipse probably has the project marked with bright red crosses because of missing library references. Right click on the SRFP project and select `Properties > Java Build Path > Classpath > Add External JARs`. You will want to navigate to where your Pitch pRTI is installed and find these JAR files: `booster1516.jar`, `prti1516e.jar`, and `prticore.jar`. On a Windows host, this is typically in `C:\Program Files\prti1516e\lib` and `~/Applications/prti1516e/lib` on macOS (as for Linux users, you're probably well aware of where it is and how to find it if you don't).

Just like we did for SpaceMaster, we need to make a small change to the configuration of SRFP. In the `conf` directory of SRFP, there should be a file called `conf.json`, where the `federationName` field has to be changed to `SEETestEnvironment`.

There is unfortunately a workaround we need to use to avoid the `Unable to make field private final java.lang.String
java.io.File.path` problem with the Java Runtime in Eclipse (credit to a previous Brunel SEE team for figuring this out).

Edit the Eclipse VM arguments by clicking on `Window > Preferences > Java > Installed JREs`. Here you want to select the JRE that's being actively used by Eclipse for executing your Java program, and click on the `Edit` button which should bring up the JRE Definition window. Add the argument `--add-opens=java.base/java.io-ALL-UNNAMED` in the `Default VM arguments` field and click Finish.

Keep in mind that before executing the SRFP, your system firewall has to be turned off as this is a requirement of the SEE HLA Starter Kit library which was used to write the federate. You can immediately turn it back on after starting the program because it is checked only once at runtime.

### Setting up the Example Projects

We will be using certain example projects that were created to go along with this tutorial, and are accessible in [this](https://www.github.com/atreia108/vega-tutorial) repository. Clone the repository and move the `mapviewer` and `operation` project folders to a convenient location. The remaining `outpost` project is just the finished product that we will be creating in this tutorial. You can keep it around as reference in case things go south in your version and aren't sure why.

Like before, open up these projects in Eclipse: `File > Open Projects from File System > Directory`. Navigate to where the project folders are located and import them into the workspace. Similar to how we did it for SRFP, add the `booster1516.jar`, `prti1516e.jar`, and `prticore.jar` to the Java Build Path for both projects.

### Creating our Project

Now for the exciting part: creating your simulation. Start by downloading the latest release of the Vega framework from [GitHub](https://github.com/atreia108/vega/releases). Next, create a new Eclipse project: `File > New > Java Project` and give it the name `outpost`. Ensure that the execution environment version JRE is equivalent to or greater than JavaSE-21 (minimum requirement to use Vega) and the `Create module-info.java file` option is unchecked. After creating the project, add the pRTI and newly-downloaded Vega JAR libraries to the project build path as you have done previously.

Vega simulations will require certain resources that need to be loaded at runtime. We'll create a dedicated folder to house them: right-click on the `outpost` folder and select `File > New > Folder` and call it `resources`. Inside `resources`, create one more folder called `foms`. This will come in handy if you decide to add extensions to the SpaceFOM, and can be placed in here. The `resources` folder needs to be on the classpath in order to be found, navigate to the project build path and select `Classpath`, then `Add Class Folder`. Select the `resources` folder inside `outpost` and click `Finish`.

We're almost done. Every Vega project has to specify a project file that contains information about parameters like simulation connection settings, object and interaction classes to be published/subscribed etc. in the (generally) easy-to-understand XML format. The benefit of this is that the burden of doing those tasks is shifted to the framework. You only need to specify the information that's needed. Without getting into a scary level of detail for now, create a new File inside in the `resources` folder called `Project.xml` with the following code in it:

```xml
<?xml version="1.0" encoding="UTF-8" ?>
<!-- Our parent tag is the Simulation which has the name Outpost. All child tags specify information about it. -->
<Simulation Name="Outpost">
    <!-- Connect to the RTI which is being hosted by our local system (this could be another remote IP address) on port 8989. The federation is called is SEETestEnvironment. -->
    <RtiConfiguration Host="localhost" Port="8989" Federation="SEETestEnvironment" />
    <!-- We're using the ECS paradigm under the hood for representing our simulated entities. -->
    <!-- The framework needs to know how much space to set aside for them. -->
    <!-- Even if you you'll be using only 1-2 entities, don't set low values here as interactions are ALSO entities; you may risk running out of space if a lot of them get sent in a short span of time. -->
    <Engine MinEntities="1000" MaxEntities="5000" />
</Simulation>
```

### Optional

This segment is completely optional, but highly recommended to enhance your experience when working with the Vega framework (not an exaggeration in the slightest).

#### Logging with Log4j2

Vega comes with decent logging support through Log4j. Logging is especially useful for honing in on problems with your simulation that need to be fixed. The following configuration taken from the [Log4j documentation](https://logging.apache.org/log4j/2.x/manual/installation.html) suffices for most cases. Create a new file in the `resources` folder called `log4j2.properties` and paste the code below. The next time you run your program, the console will be populated with diagnostic information.

```
appender.0.type = Console
appender.0.name = CONSOLE
appender.0.layout.type = PatternLayout
appender.0.layout.pattern = %d [%t] %5p %c{1.} - %m%n
rootLogger.level = INFO
rootLogger.appenderRef.0.ref = CONSOLE
```

#### LiveDocs in Eclipse

Combing through documentation on your web browser may be rather cumbersome. It would be very ideal to view the JavaDocs directly in the Eclipse editor. Thankfully, this is rather trivial to setup:

* Go into the project's Java Build Path settings and expand the Vega JAR file in the classpath. Select the `Javadoc Location` field and click Edit.
* With the Javadoc URL option selected, enter `https://atreia108.github.io/vega/` into the location path field.
* Clicking on the validate button should be met with a positive response by Eclipse that the docs, in fact, do exist at the supplied URL. You can check that this works by, for example, creating a class that extends from `ASpaceFomSimulation` and hovering over the `extends ASpaceFomSimulation` section, and some info about the class should appear.

At this point, Eclipse should automatically load helpful documentation for the Vega library on-the-fly. Quite neat.

## Conclusion

Perfect, everything we need is now in place! In the [next part](), we'll take a moment to understand important concepts of the Vega framework. See you there.

---
### External Reading

SISO SpaceFOM Standard Version 1.0 p.28 (https://cdn.ymaws.com/www.sisostandards.org/resource/resmgr/standards_products/siso-std-018-2020_srfom.pdf)