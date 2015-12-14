# Step by Step Guide
## Set Up the Project from Scratch

* Install Omnet++ version 4.6
* clone one the following repositories
 * https://github.com/ruthoOmnetWin/sensorSim (windows)
 * https://github.com/ThomasRueckert/sensorSim (linux)
* chose the installed location as workspace and import all projects
 * (do not install INET)
 * ('General' > 'Existing Projects into Workspace')
 * import 'Application Clustering', 'Application Clustering Implementations', 'Mixim', 'SensorTechnology' and 'WakeUpRecv' one by one
* for a clean build right-click every project and choose 'build configurations'>'clean all' so you can build the projects by yourself
* when building the projects use the following direction:
 * build mixim first, it has no dependencies
 * build sensortechnology second, it only depends on mixim

## TroubleShooting

### shared libraries (dlls) can not be found (for example -lmixim)
* 