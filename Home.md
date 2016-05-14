# AnalytMTC Python Bindings

Here you can find quick & dirty Python (3.7.x) bindings for flow meter and flow controler from Analyt-MTC. It is important that the look like the controler from Alicat (https://github.com/numat/alicat) but the bindings will not work for AnalytMTC!

I just started using my own bindings and this repository will be updated soon. 

## How to use

Import my module "AnalytMTC" to your project.

`import AnalytMTC as mtc`

Create a minimal instance with

`fc = mtc.AnalytMTC()`

In this case "/dev/ttyUSB0" is used for serial communication. You can use a USB->Serial converter but keep in mind that you might change the serial port ("/dev/ttyUSB1", "/dev/ttyUSB2", ...). 

It is better to use more paramters. For example I use this for a 500 ml/min flow controller with the ID "A":

`fc500 = mtc.AnalytMTC(unitid=A, maxflow=500)`

You need to start the comunication now:
`fc500.startCommunication()`

To stop the communication e.g. in case of exceptions use this:
`fc500.startCommunication()`

Set a flow of 325 ml/min
`fc500.setFlow(flow=250)`

### Example

    fc500 = mtc.AnalytMTC(unitid=A, maxflow=500)
    fc500.startCommunication()
    setFlow(flow=250)
    fc500.startCommunication()


