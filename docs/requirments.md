## Problem Statement
This is a CO2/air quality monitor for me to use on my desk while I'm studying or working to alert when I need to ventilate my room by measuring the CO2 concentration. This is because increased carbon dioxide levels in my workspace has scientific consequences for productivity and health, including drowsiness, headaches and loss of attention, while increased room temperature can also decrease productivity.

### Sources:
[1] (2022, April 7). Carbon Dioxide (CO2) and Employee Productivity: All You Need To Know. Disruptive Technologies. https://www.disruptive-technologies.com/explore/carbon-dioxide-co2-employee-productivity]
[2] Seppänen, O. (2006). Room Temperature and Productivity in Office Work. Healthy Buildings 2006 Conference, 1.

## Functional Requirements
* This system shall measure the CO2 concentration in parts per million (ppm) and the temperature in degrees Celsius (°C).
* This system shall trigger a flashing red light or beeping audio when the carbon dioxide concentration exceeds 1000 ppm or the temperature exceeds 22°C.
* This system shall record the readings to a web dashboard every 60 seconds using my home Wi-Fi.
* This system shall have an interactive screen on an OLED screen with external physical push buttons for me to quickly select displays and readings on the physical device without needing to access the web dashboard.
* This system's dashboard shall show a line graph of the CO2 and temperature levels throughout the day at hourly time intervals as well as historical data from up to 24h ago.

## Non-functional requirements
* The budget for this system is up to £100 for hardware.
* The accuracy of the CO2 sensor shall be around the typical ±(40 ppm + 5%) while thermistor accuracy shall be around ±1.5°C.
* The monitor will have continuous USB power from mains or from a computer, and it will automatically reconnect when the home Wi-Fi drops out.
* The device should be around 150x80x150 mm on my desk (the cross-section will be the same footprint as a standard phone) and will have grills on the front to let air and heat from the room reach both sensors.
* There will be two compartments for the microcontroller and sensors to thermally isolate the components and prevent reading intereference.