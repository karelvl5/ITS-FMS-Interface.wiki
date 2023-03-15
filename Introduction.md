# Scope and objective ITS-FMS interface

With the ITS-FMS interface, a set of C-ITS use cases, based on the use cases defined by the Talking Traffic project, are being linked to Fleet Management Systems, with a specific focus towards logistics operators. The set of use cases involve:
* Smart traffic jam warnings;
* Road hazard warnings;
* Early warning messages from emergency and rescue services;
* Information provision from traffic signals (iVRI)
* Priority allocation at traffic signals;
* Provisioning of information from variable message signs above the road;
* ...

This set of applications is characterized by low-latency services that make use of cellular communication services. They are called ITS (intelligent transport systems) services within this context and form the scope of what is specified in this document.
Currently, on the Connected Transport Corridors, several of these ITS services are already provided in-truck via a 4G wireless data connection. However, this is currently only possible via stand-alone smartphone iOS/Android apps, which communicate the route and position of the truck directly to a cloud service provider. 

The use of a separate stand-alone apps for ITS services in trucks is if often seen as undesirable.  A truck driver must interact with multiple in-truck devices with specific functions (order processing, tolling, navigation etc.). Each device can distract the driver from paying attention to the road which could lead to unsafe situations. By integrating ITS services within the already existing fleet management systems (on-board units), no additional devices are added and the impact on the driver’s road attention is minimized. Secondly, this also provides an opportunity for an FMS to scale-up ITS services more easily within their fleet. Thirdly, the existing fleet management systems have access to a much wider set of vehicle- and position-related data types than the stand-alone apps. Other data types such as driveline type, emissions data, vehicle combination weights and axles loads may be used in future applications for intelligent access to cities. 
