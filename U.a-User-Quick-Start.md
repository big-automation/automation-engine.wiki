ATE is developed in Java language which supports multi platforms of scripting and execution. This page gives information about how to setup user environment on Windows or Linux (Ubuntu). For the other OS platforms, please follow the similar steps to construct. 

### Setup User Scripting Environment
1. Windows scripting environment

   Refer to [[U.a Setup Windows 7 ATE Scripting Environment]]

2. Ubuntu 14.04 scripting environment

   Refer to [[U.a Setup Ubuntu 14.04 ATE Scripting Environment]]

2. Mac OS 10.10 Yosemine scripting environment

   Refer to [[U.a Setup Mac OS ATE Scripting Environment]]

### Setup Script Execution Environment
ATE can be run in two execution environment, either Standalone Java execution env. or Maven execution env. which could be easily integrated with CI system, for example Jenkins. 

1. Setup standalone execution environment
  1. On Windows 7 

     Refer to [[U.a Setup Windows 7 ATE Standalone Execution Environment]]

  2. On Ubuntu 14.04

     Refer to [[U.a Setup Ubuntu 14.04 ATE Standalone Execution Environment]]

  2. On Mac 10.10

     Refer to [[U.a Setup Mac 10.10 ATE Standalone Execution Environment]]

2. Setup execution in Maven and Integrated with Jenkins.
  1. On Windows 7
  2. On Ubuntu 14.04

### Script examples
1. First simple example
2. Repeat test steps example
3. User input data example

Note1: Under Windows, Jenkins job has to be started in command line in order to let the browsers run correctly in graphic mode.

1. Jenkins is installed as a Windows service, and it is configured to start automatically upon boot. To start/stop them manually, use the service manager from the control panel, or the sc command line tool.

2. First stop the service of Jenkins

3. Go to the installation directory of Jenkins in command line window

4. Run java -jar jenkins.war