Here you will find a set of Java classes comprising some useful functionalities to access the OCB-COMET instances.

* [Common OCB-COMET REST API Calls](https://umubox.um.es/index.php/s/x8dc2zPwOhzU01D)
* [COMET Votality Calculator](https://umubox.um.es/index.php/s/h3sNmgG1IbxTM3s)

In the UMU pilot, in order to automatically feed a OCB-COMET instance with new sensor data, we developed a mechanism that comprises two parts:
* A [reader](https://umubox.um.es/index.php/s/HjbpbSE3jON15mK) in Java in charge of reading from a certain source (e.g. directly from the sensors or from an external database) the raw sensor data. This reader generates a set of csv files with the data to be inserted in the OCB-COMET instance.
* A [writer](https://umubox.um.es/index.php/s/gLLdMXcmiK4YajL) in python responsible for performing the proper REST API calls to insert the data of the csv files into the OCB-COMET instance.

In terms of usage, you can find [here](https://umubox.um.es/index.php/s/4ROlOUTpanzREl2) a user guide (v.4.1.1-22/06/2017) with examples in python of how to access the FIWARE deployment in UMU. It could be also used as an introductory guide of how to use any OCB-COMET deployment.

Furthermore, the java code of the CEP-based data cleaning implemented by UMU is provided [here](https://umubox.um.es/index.php/s/50B8naTTZHQgWZw) (v.1.0 - 17/02/2017). The cleaning is based on quertiles definition. Please see Deliverable D2.2 (section 2.4.1) for more details. Note that the current version of the implementation is not actually generic and it fits most of the UMU pilot specificities. Future versions of the cleaner will be more generic (coming soon).  