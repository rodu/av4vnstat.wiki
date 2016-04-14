Welcome to the av4vnstat wiki!

The need to keep a closer look at the total of network data, transmitted and received, can be necessary when using a non-flat internet connection. A connectivity service, still common today, that is limited in the amount of traffic that can be done in a period of a month.
Usually the limits that most providers use are in the order of a few gigabytes. Depending on how you use the web and which contents you browse the most, this limit can be reached in a shorter period, or sometimes never reached in a month time. Specific software is provided together with the connectivity package to help in keeping track of the amount of data used, with the possibility to check the balance at any time. As long as that software works for you.
Recently I had to switch from a flat based internet connection (that was fantastic) to a different solution provided with a monthly limit. In my case the software provided with the other connectivity tools was not very useful. It was not available for Linux, the operating system I use. Somehow I had to keep track of my network data consumption, to be able to use it in a month time. Then I took the chance to play a bit, to collect the network traffic amount and visualize those data with some tools.
Collecting the amount of network traffic
On Linux systems there is a tool that is very easy to install and put at work, to keep track of the amount of network traffic done on any network interface, present on our computer or server.
Note that I am not talking about network traffic sniffing or any other hack.
The tool is vnstat, installable with a simple apt-get if you are using a Debian based Linux distribution:
$ sudo apt-get install vnstat
Once installed the program, we need to initialize the data file, indicating the network interface we want the program to store data for. This is easily done from the console:
$ vnstat -u -i eth0
Just change the eth0 with whatever network interface you intend to monitor and vnstat will collect data for that interface, updating its data file at regular intervals. More details are available in the tool man page.
It is good to have vnstat in place in case you are using an internet connection charged on data consumption, or for any other similar purposes. The program, used from the command line, displays a formatted table with the network traffic performed in download and upload, per hour, per day and per month.
I wanted to use this data and visualize them in a web page with some charting library, even though the activity was not very inspiring to me at once. I knew there are many more interesting data to visualize out there on the web, accessible via public APIs. Moreover I knew that there are some other open source projects (then freely available) that do just that. Using vnstat to collect network traffic, some other projects also visualize those data using chart libraries. A well know one is VnStat PHP FrontEnd, more mature project, that uses PHP and GD (a graphics library) to generate charts and visualize the vnstat data.
As I was willing to experiment a bit, I needed something that would rise my interest in the job. I thought to give a try to the d3.js library doing something simple to visualize the vnstat data.
Visualizing the data using the d3.js library
The d3.js data visualization library is based on JavaScript and SVG. I came across this quite complex library through the JavaScript Weekly archive, that posted an interesting references in the issue #40.
The JavaScript Weekly archive is a great, incredible source of information, for people interested in cool JavaScript projects and a lot of updated news and articles on the JavaScript programming language.
As I could not master the d3 library in a short time, I started from looking at the examples to find something that would be appropriate and interesting to use to visualize my data. I chose the Stacked Bars visualization. You can see it here in the picture, as it appears when running the code example.

The Stacked Bars seemed appropriate to me as it is not exactly a bare bar chart, but something a bit more interesting. Furthermore the visualization used a data set that could be easily enhanced to use the Streamgraph to represent the same data. The Streamgraph is a more complex visualization suited for larger datasets. If you are interested in knowing more about the Streamgraph, you can have a good time reading the Stacked Graphs – Geometry & Aesthetics, Paper by Lee Byron & Martin Wattenberg.
Going back to the Stacked Bars, starting from the example code, my job was pretty easy. All what I had to do was to understand the data structure the visualization expected to consume and make some little adaptations to add the labels to be shown on the X and Y axis.
Then, easy task, I had to transform the data collected by vnstat to the data set format I implemented for the visualization to consume.
For the purposes of potentially using the solution on a remote server machine the vnstat data could be transformed on the fly using a PHP script running on Apache. Many other solutions could suit the case.
As I didn't have any server to monitor but my laptop ppp0 interface, I decided to write a Python script called by a scheduled cron job that just recreates the data set every time, so that I could open the static HTML visualization in the web browser.
Here we go with some results.

The visualization shown above displays the vnstat data with bars whose size is based on the total amount of traffic (in and out) made on the network card.
In each bar it is visible with different colours the amount of data received and the amount of data sent, while the total is given on the top and the day/month at the base. All measures here are expressed in MiB, Mebibytes.
Getting the code on GitHub
Running the complete code, the additional data will also be shown. I released the code on GitHub and I called the project av4vnstat, Another Viewer for vnstat. You can download it from there. A few more instructions will be given in the SETUP file, with the correct (and small) configuration procedure needed to put the code at work on your machine.
This is a simple project done mainly to play with the d3 library and have an open source project that could grow a bit with time. The intention is to experiment with some other visualizations present in the d3.js library and get more familiar in programming with SVG.
 
References
Man page of vnstat
Vnstat project home page
 
