How to develop E2E IoT solution using Aeris IoT ecosystem which includes below components.

1. **Aerport portal** to provisioning SIMs and enabling connectivity
2. **Aercloud Data cloud** for sensor data collection
2. **Aeris Connectivity APIs** for monitoring various details of SIM
3. **Aeris Analytics APIs** for monitoring IoT data usage related information.

**The Sample Coffee PoT monitoring IoT application is explained here using above Aeris IoT components**

**Background :**

The main objective here is to showcase how Aeris one stop shop ecosystem adds value to building E2E IoT App (Connectivity to sensor data monitoring)

Coffee PoT monitoring application reports whether PoT is empty, half or full using sensors attached to it.

**Pre-requisites :**

Before starting with below steps, you must have subscribed to Aeris Aerport portal and must have account id and API keys. The API keys can be obtained once you are logged into Aerport portal.

** Setup Aeris IoT components for Coffee Pot Solution **

1. Aeris SIM Provisioning - Provision Aeris SIM using Aerport portal and verify SIM as below.

2. Aercloud  - Create data model and container for collecting sensor data on Aercloud platform

3. Obtain API keys for your Aeris Account - Three API keys are needed as below.

a. Aeris m2m API for your account

```
http://iotapi.m2mweb.net:9080/AerAdmin_WS_5_0/rest/devices/network/details?accountID=<account>&deviceProfileId=<device profile id>&email=<user email>&apiKey=<Api key>
```

b. Aercloud Data cloud API for your container

```
http://api.aercloud.aeris.com/v1/1/scls/' + deviceID + '/containers/CNT-TEAM-11/contentInstances/?apiKey=' + apiKey;
```

c. Aeris Analytics APIs for your sensor data usage

```
https://api-analytics.aeriscloud.com/search/subscription/detail/monthly?accountId=<account id>&apiKey=<Apikey>&searchValue=AER0000007375128&startDate=2016-10&endDate=2017-03&searchCriteria=SUBSCRIPTION_ID

```

**Finally setup your coffee pot with below sensors and wire them up.**

**Hardware Used :**

* Rasberry Pie
* One Laser beam sensor
* Three Light-Dependent Resister (LDR) sensors

In order to make full proof sensor readings, it is better to use combination of LDR receiver (LDR receive / transmitter is same sensor. LDRs with tunning knobs are preferred to adjust light) and laser beam so that it gives definite reading. If only LDR is used, then light leak happens which leads fluctuating / unstable readings. 

Place one laser beam sensor at the bottom of pot and receiver at the top pot ( it can be attached bottom side of coffee machine).

Wire these sensors to Rasberry PI or any other M2M router analog ports.

NodeJs code running Raspberry PI pushes sensors events to Aercloud using REST APIs.

**Quick Example code**

 rpio to read / write sensor data

1. Sample to read input using rpio:

```
    const rpio = require('rpio');

    // Open pin in input mode`

    rpio.open(11, rpio.INPUT);

    console.log('Pin 11 is currently set ' + (rpio.read(11) ? 'high' : 'low'));
```

2. Sample to write value using rpio:

```
    const rpio = require('rpio');
    // Open pin in output mode`

    rpio.open(11, rpio.OUTPUT);
    rpio.write(11, rpio.HIGH);
```

3. Sample to listen for sensor data change:

```
    const rpio = require('rpio');

    rpio.open(11, rpio.INPUT); // Open pin in input mode

    rpio.poll(11, (pin) => {console.log(`Pin ${pin} is currently set ${(rpio.read(11) ? 'high' : 'low')}`);

```