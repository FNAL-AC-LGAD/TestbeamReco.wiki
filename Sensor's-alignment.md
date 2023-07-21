The alignment is an iterative process developed to define the geometry of the sensors under test in order to obtain their best performance.

Whenever a sensor is tested, we collect information from the sensor through an oscilloscope and with an external tracker (aka. Telescope for the reference of hit position and the MCP-PMT or Photek for the timing reference). The data is saved in branches in a set of raw root files. They are pre-processed to get derived quantities from the sensor's response, such as the interaction time (`LP2_50` variable, for instance).

The framework requires every sensor to get an individual class defined in a Geometry file. The attributes of the class object are defined and got their default values [here](https://github.com/FNAL-AC-LGAD/TestbeamReco/blob/master/interface/Geometry.h). New sensors are added in separate files, labeled by their data-taking year, here: [2022](https://github.com/FNAL-AC-LGAD/TestbeamReco/blob/master/interface/Geometry2022.h) and [2023](https://github.com/FNAL-AC-LGAD/TestbeamReco/blob/master/interface/Geometry2023.h).

## Workflow diagram

![AlignmentWorkflow](https://github.com/FNAL-AC-LGAD/TestbeamReco/assets/31975787/b395d250-a9c4-4f70-a5e1-6875f65f74cf)
**Fig. 1:** Diagram of the process with the "analyzer option" elements bordered with a dashed line and the Python scripts in rectangles with the `.py` extension.

## About the attributes
Every entry in Geometry has a code name for the sensor, defined in [sampleCollections](https://github.com/FNAL-AC-LGAD/TestbeamReco/blob/master/test/sampleCollections.cfg).

Since the program was created to deal with different sensors' shapes and configurations, some attributes are too general and their interpretation could vary depending on the sensor.
Moreover, certain names reference a specific distribution, such as a strip or pad sensor.
If one of these attributes is not required, its default value should work.

### First iteration
The initial configuration should get mostly geometrical or 'physical' information about the sensor (like the number of channels `numLGADchannels`, dimensions such as `stripWidth` and `pitch`, etc.), and tracking or campaign specifications (such as the minimum number of layers hit in the external tracking system: `minPixHits` and `minStripHits`, signal threshold of time reference `photekSignalThreshold`, etc.)

For a complete explanation of the variables and when and how to use them, check [here (WIP)](https://github.com/FNAL-AC-LGAD/TestbeamReco/wiki).

<!-- > Add this in that new page:
Some of these elements are: `indexToGeometryMap`, `geometry`, `acLGADChannelMap`, `stripWidth`, `pitch`, `numLGADchannels`, `lowGoodStripIndex`, `highGoodStripIndex`, `xBinSize`, `yBinSize`, `isHorizontal`.
* `stripWidth` and `pitch`: Size of the metal section (e.g., perpendicular to the longer direction in strips) and distance between the center of two neighbors, respectively. Both are in _millimeters_.
Other elements are related to the Telescope (tracking system), the initial reconstruction process in raw files, and specific requirements from the campaign.
For example, `photekSignalThreshold`, `uses2022Pix`, `enablePositionReconstruction`, `minPixHits`, `minStripHits`, `CFD_threshold`. 


After having these parameters set, 

 -->

<!-- > **_NOTE:_**  -->