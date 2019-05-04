Welcome to the ParticleCloudiness wiki!

This document gives details about Particle code that will get the cloudiness level for a given location.

Background:

I needed the level of cloudiness for a given location and for the current time. This will then drive a decision in a home automation scenario.

We use a Particle device in combination with a Webhook to determine the cloudiness level.

We use [www.openweathermaps.org](www.openweathermaps.org) to get the current weather information, including the cloudiness level. On this web site, register and get an API key. You will need it in the next step when setting up a web hook.

We create a Webhook with the following details:

![Webhook](https://i.imgur.com/9l1sIWZ.png)

The number after id= is the code for the city. In this case Brussels. The code after appid= is the API key you received from [www.openweathermaps.org](www.openweathermaps.org). The city code can also be found through this web site.

For more detailed instructions and ideas relating to Webhooks, you can visit the following resources:

[https://community.particle.io/t/webhook-intermediate-tutorial/23892](https://community.particle.io/t/webhook-intermediate-tutorial/23892)
[https://github.com/rickkas7/particle-webhooks](https://github.com/rickkas7/particle-webhooks)

Below is the code for a Particle device that will get the weather information through the Webhooks and extract the cloudiness percentage.

Use the following code:

Create cloudiness.ino

`// This application will get the current cloudiness in the location specified in the WebHook in percentage
// the percentage cliudiness can be called with a function

String Weather;                                                             // this variable will contain all the weather date coming from the webhook

String Clouds;                                                              // string value of the cloudiness percentage
int clouds;                                                                 // integer value of the cloudiness percentage

void setup() {
    Particle.subscribe("hook-response/sunny", myHandler1, MY_DEVICES);      // the link to the webhook
    Particle.function("GetCloudiness", getCloudiness);                      // function to retrieve the cloudiness information                            
}

void loop() {
}

void myHandler1(const char *event, const char *data) {                      // the webhook handler
  // Handle the webhook response
//  Particle.publish("Handler called", "");
  
    Weather = data;                                                         // the weather data in json format
    int index1 = Weather.indexOf("all");
    Clouds = Weather.substring(index1+5, index1+8);                         // extract the cloudiness percentage

    String subclouds;
    subclouds = Clouds.substring(2, 3);                                     // check the last character in the string. if it is } then remove that character 
//    Particle.publish("Last character", subclouds);
    if (Clouds.substring(2, 3) == "}") {
        Clouds = Weather.substring(index1+5, index1+7);
    }
    Particle.publish("Clouds", Clouds, PRIVATE);                            // publish the cloudiness percentage
    clouds = Clouds.toInt();                                                // convert the string to integer
}

int getWeather(String command) {
    Particle.publish("sunny");
    delay(1000);                                                            // delay to make sureb there are not too many publishes
    return 1;
}`

