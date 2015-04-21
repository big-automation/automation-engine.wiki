### Setup User Scripting Environment
1. Windows scripting environment

2. Linux scripting environment

### Setup Script Execution Environment
ATE can be run in two execution environment, either Standalone Java execution env. or Maven execution env. which could be easily integrated with CI system, for example Jenkins. 

1. Setup standalone execution environment
  1. On Windows
  2. On Linux

2. Setup execution in Maven and Integrated with Jenkins.
  1. On Windows
  2. On Linux

### Script examples
1. First simple example
2. Repeat test steps example
3. User input data example



Note1: Under Windows, Jenkins job has to be started in command line in order to let the browsers run correctly in graphic mode.

1. Jenkins is installed as a Windows service, and it is configured to start automatically upon boot. To start/stop them manually, use the service manager from the control panel, or the sc command line tool.

2. First stop the service of Jenkins

3. Go to the installation directory of Jenkins in command line window

4. Run java -jar jenkins.war