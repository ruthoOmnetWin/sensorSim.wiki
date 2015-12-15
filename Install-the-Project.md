# Step by Step Guide
## Set Up the Project from Scratch

* Install Omnet++ version 4.5 from here
 * https://omnetpp.org/component/jdownloads/category/32-release-older-versions?Itemid=-1
 * (you may need to search on different pages until you find it)
* clone one the following repositories
 * https://github.com/ruthoOmnetWin/sensorSim (windows)
 * https://github.com/ThomasRueckert/sensorSim (linux)
* chose the installed location as workspace and import all projects
 * (do not install INET)
 * ('General' > 'Existing Projects into Workspace')
 * import 'Application Clustering', 'Application Clustering Implementations', 'Mixim', 'SensorTechnology' and 'WakeUpRecv' one by one
* for a clean build right-click every project and choose 'clean project'
* when all projects are cleaned up right click them and choose 'build project'
* when building the projects use the following direction:
 * build mixim first, it has no dependencies
 * build sensortechnology second, it only depends on mixim
 * then build applicationclustering and wakeuprecv
 * build applicationclusteringimplementations last

## TroubleShooting

### shared libraries (dlls) can not be found (for example -lmixim)
* you may need to delete the given mixim module and install it again by yourself