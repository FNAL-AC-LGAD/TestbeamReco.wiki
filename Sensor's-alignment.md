The alignment is an iterative process developed to define the geometry of the sensors under test in order to obtain their best performance.

After taking data, every sensor must get an individual class defined in a Geometry file. The attributes of the class object are defined by default [here](https://github.com/FNAL-AC-LGAD/TestbeamReco/blob/master/interface/Geometry.h). Recent sensors are added in separate files by their data-taking year, here: [2022](https://github.com/FNAL-AC-LGAD/TestbeamReco/blob/master/interface/Geometry2022.h) and [2023](https://github.com/FNAL-AC-LGAD/TestbeamReco/blob/master/interface/Geometry2023.h).

## Workflow diagram

![AlignmentWorkflow](https://github.com/FNAL-AC-LGAD/TestbeamReco/assets/31975787/b395d250-a9c4-4f70-a5e1-6875f65f74cf)
**Fig. 1:** Diagram of the process with the "analyzer option" elements bordered with a dashed line and the Python scripts in rectangles with the `.py` extension.

## About the attributes
Every entry in Geometry has a code name for the sensor, defined in [sampleCollections](https://github.com/FNAL-AC-LGAD/TestbeamReco/blob/master/test/sampleCollections.cfg).

Since the program was made with different shapes and configurations in mind, some attributes are too general and their interpretation could vary depending on the sensor.
Moreover, certain names are referencing a specific distribution, say, a strip or a pad sensor.
If one of these attributes is not required, its default value should work.

### First iteration
The initial configuration should get mostly real geometrical or 'physical' information about the sensor.
Some of these elements are: `indexToGeometryMap`, `geometry`, `acLGADChannelMap`, `stripWidth`, `pitch`, `numLGADchannels`, `lowGoodStripIndex`, `highGoodStripIndex`, `xBinSize`, `yBinSize`, `isHorizontal`.

* `stripWidth` and `pitch`: Size of the metal section (e.g., perpendicular to the longer direction in strips) and distance between the center of two neighbors, respectively. Both are in _millimeters_.

Other elements are related to the Telescope (tracking system), the initial reconstruction process in raw files, and specific requirements from the campaign.
For example, `photekSignalThreshold`, `uses2022Pix`, `enablePositionReconstruction`, `minPixHits`, `minStripHits`, `CFD_threshold`.

<!-- > **_NOTE:_**  -->