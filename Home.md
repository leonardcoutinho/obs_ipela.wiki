I created this repository to detail use case for old Sony Ipela PCS XG80s on Obs Studio.

First:

Put an remote control panel on OBS using custom panel url, I put in url: http://sonypcs@mycamip/cgi-bin/qcs_webcgi.cgi?cgipage=cgi_monitor (sonypcs is user, I don't put password in my cam because is only for video stream).

Second, if you want to use presets you can assing it to scenes. I did this, put an browser source in scene, mark it to refresh every time scene is not active, in resolution you can put anything. In url is where magic happens, you have to declare which preset you need on last parameter. The url is like this: http://sonypcs@mycamip/cgi-bin/qcs_webcgi.cgi?cgipage=cgi_ctrl2&kind=1&button=1 (sonypcs is my user, is default, and last button parameter is the preset number, you can save up to 99 presets in web control panel and load using this method). I hope I can make an easier way later, but this old thing working was very good.

On camera you have to enable advanced settings(in settings press f4 button) then disable show clock, only ip address. Then when you press layout button you have an clean hdmi output. Is nice too to enable 1080 option. 

If anyone want to help we can build an more clean interface for obs studio.
