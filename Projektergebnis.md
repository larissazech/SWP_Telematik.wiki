## [Getting Started](/HannesGitH/SWP_Telematik/wiki/getting_started)
Falls es dabei, oder kurz danach noch Probleme gibt, schaut im [Trouble-Shooting-Guide](https://github.com/HannesGitH/SWP_Telematik/wiki/double-trouble-%3F)

## Projekt
Die Idee war es, einen Demonstrator zu bauen, der eines der PSA-Features Demonstriert, zu Auswahl standen die IDAU/SAU oder der GTZC. 
Die Grundidee, auf der die HArdwaresicherheit hier basiert ist eine klare Trennung von Secure (S) und Non-Secure (NS) (siehe [Docs](https://www.st.com/resource/en/application_note/dm00625692-stm32l5-series-trustzone-features-stmicroelectronics.pdf), Abschnitt 5.2)
So können als Secure markierte Bereiche nicht aus dem Non-Secure bereich verwendet werden.

Wir haben uns vorerst für den GTZC, also den **G**lobal-**T**rust**Z**one-**C**ontroller entschieden. <sub><sup>(die Entscheidungen dazu können unter #60, aber auch #54, #70, #65, #35,#36, #57 nachvollzogen werden)</sup></sub> 
Der GTZC kümmert sich um die Teilung des GPIOs zwischen Non-Secure und Secure.

Das Projekt lässt sich grob in 2 Teile teilen:

### LED Control
Auf dem Board selber existieren 3 LEDs, je eine für jede Farbdimension.
Hinzu kommt aber noch der vom p9813 gesteuerte 12v RGB Streifen (siehe [Startup#LEDs](https://github.com/HannesGitH/SWP_Telematik/wiki/getting_started#mehr-pepp-durch-mehr-leds)).
Dieser wird mithilfe des [P9813Controller](https://github.com/HannesGitH/SWP_Telematik/blob/dev/Demonstrator/Secure/Src/p9813Controller.cpp)s gesteuert.
Beide Varianten wurden in dem [LEDController](https://github.com/HannesGitH/SWP_Telematik/blob/dev/Demonstrator/Secure/Src/LEDController.cpp) zusammengefasst. Dieser kann nun in einem Projekt ohne TZ von überall verwendet werden. Ist TZ aktiviert, so können nur die Funktionen, die über [Secure, NonSecureCallable](https://github.com/HannesGitH/SWP_Telematik/blob/dev/Demonstrator/Secure_nsclib/secure_nsc.h) (markiert durch `secureportNON_SECURE_CALLABLE`) freigegeben sind, aufgerufen werden. Ein direktes Verwenden der GPIO-Pins aus NS wird durch den GTZC verhindert, Da diese bei Initialisierung des LEDControllers als Secure definiert werden.

### Threads, Angriff und Interrupts

In order to design the demonstrator more interactive we chose to create the attack after the user pushed the blue USER button. We explained how to enable interrupts in the section about [STM32CubeIDE](https://github.com/HannesGitH/SWP_Telematik/wiki/STM32CubeIDE). Besides enabling the interrupt and disable some features of CMSIS (see section about [FreeRTOS](https://github.com/HannesGitH/SWP_Telematik/wiki/FreeRTOS), "Creation of Tasks") we manually created a thread. This Thread was handwritten, as auto-generated threads are created before the Scheduler of FreeRTOS starts.
This thread tries to toggle the leds which are marked marked as secure (see above) via a nonsecure function (BSP_LED_Toggle which mainly controls HAL_GPIO_TogglePin).
To check that the board is actually running correctly and doesn't run into any faults there are two autmatically generated threads which toggle the green and blue LED through a NSC-Function. It is required to call osDelay after every function call to make sure the LEDs are actually blinking and are not permanently on.