# STM32CubeIDE

## About the IDE

As with any other IDE, the STM32CubeIDE faciciltates the developement of Programs. It features tools for debugging, a menu in which you can import example projects, an ioc-file for code generation and many other things. We will present you some features that you need to work on your own project. 

## Import a project

Once you launch the STM32CubeIDE you can import new projects. First locate the column on the lefthand above which "Project Explorer" is written. Rightclick on any free space and choose import. The most used options for us were "General > Exisitng Projects into Workspace" or "General > Import STM32Cube Example"
* If you import an existing project navigate to the folder which includes the .project file. If there are nested projects choose the folder with the top-level .project-file.
* If you import an example choose the board you are using (in our case the NUCLEO-L552ZE-Q). Please note that there is a rider named "Example" which contain something you can reuse. We used FreeRTOS_SecureIOToggle_TustZone, which might be easier to start with if you want to continue with our project. Afterwards you can choose whether TrustZone should be enabled and if you would like to configure the PINs with there default configuration.

## Build and Launch a project

To build your project, choose the project click on the arrow next to the hammer, choose your build configuration and then click the hammer. Once the project is build, you may run or debug the project, according to the build configuration.
If you run a project which contains other projects (such as the FreeRTOS_SecureIOToggle_TrustZone), you must consider the dependencies. If you import examples there is a readme specifiying the details on how to build and launch. Otherwise the following isntructions should build and flash every project correctly:
1. Select the Project containing the Secure.elf
2. At the top of the CubeIDE, click the arrow next to the Debug- or Run-Icon > Configurations, click on the Startup Rider > add xxxx/NonSecure.elf
3. Click Apply, close the window
4. Build the secure project
5. Build the NonSecure project
6. Select the Secure-Project and hit Debug/Run

## Configure the .ioc file

The STM32CubeIDE offers automatic code generation, which can be used by configuring the .ioc-File. What needs to be considered when generating code depends - of course - on the application that is developed, so we can't tell you what you exactly have to do, but we will explain you how we configured the .ioc-file to use FreeRTOS on the one hand and to enable interrupts on the other hand.
After changes have been made to the .ioc-file save it and the code generation should take place.

### Enable FreeRTOS

Once you open the .ioc-File in the, navigate to the point Middleware on the left hand side of the provided GUI. There you choose FreeRTOS and choose the interface you want to use. Once you have chosen a CMSIS version you have the option to configure other parameters. Mainly interessting for our application is the configuration of the "Tasks and Queues" rider. Here you can add new tasks and configure already exisitng tasks.
A more extensive description and other things you should consider can be found in the page about [FreeRTOS](/HannesGitH/SWP_Telematik/wiki/FreeRTOS/)

### Enable Interrupts

Before you can enable Interrupts you have to configure the coresponding pin to generate Interrupts. To do so, choose the pin in the picture on the right hand side and in the dropdown menu choose GPIO_EXTIXX. In our case we wanted the user Button to generate interrupts. We searched in the documentation for the coressponding pin (PC13) and choose in the menu GPIO_EXTI13.
Now, open the System Core dropdown menu on the lefthand side of the GUI and choose, there select GPIO, search for the pin you have configured beforehand, select it and assign the pin a context (secure or nonsecure). We didn't need to change anything about the GPIO mode, but you might do so. In a last step choose the rider NVIC in the GPIO-view and enable Interrupts. Once you auto-generate code there should be a designated code segment in the stm32l5xx_it.c file in which you may write your interrupt handling.

## Add custom files

If you need to add files manually to the project, you should use already use directories in which already source-code exists. That way you avoid the must problems arisng with the IDE not findnig your file. If, on the other hand, you want to use an external library that you want to add manually, you need to add the paths to the to the project. You do so by right clicking on the blue project file in the IDE > Properties > C/C++ General > Paths and Symbols, there you can add header files that are neede.
Note: For sourcecode, you still need to add links or files as described above

## Usage of NonSecure Callable functions

The main goal of the project was to demonstrate how TrustZone protects a LED which we have successfully demonstrated. In this chapter we will look into the most important functionality that makes TrustZone work correctly: NonSecure Callable functions.
If you are writng an application in the NonSecure area, you might need to invocate a service of the secure area. To gain that privilege, one calls a function marked as NonSecure Callable (NSC). For that purpose any project generated with TrustZone features a file called "secure_nsc.c". In there are some functions defined with the macro "secureportNON_SECURE_CALLABLE", this is the prefix every function needs, if one wants to add NSC-Functions. New NSC-Functions should be added there.
After that the header file with the defined function must be included. It doesn't matter that the file is in the secure project meaning that you can use the funtions in the NonSecure project without any further steps.

### Further technical explanation and possible attack