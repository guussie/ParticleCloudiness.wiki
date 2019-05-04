Welcome to the ParticleCloudiness wiki!

This document gives details about Particle code that will get the cloudiness level for a given location.

Background:

I needed the level of cloudiness for a given location and for the current time. This will then drive a decision in a home automation scenario.

We use a Particle device in combination with a Webhook to determine the cloudiness level.

We use [www.openweathermaps.org](www.openweathermaps.org) to get the current weather information, including the cloudiness level.

We create a Webhook with the following details:

![https://imgur.com/9l1sIWZ](https://imgur.com/9l1sIWZ)
