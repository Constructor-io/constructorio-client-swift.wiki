# Debugging Constructor's SDK with Charles Proxy
​
Constructor's SDK communicates with Constructor's servers using HTTPS requests.  This tutorial will allow you to spy on requests and responses to validate that tracking events and requests for results work as expected.  
​
Your computer and your test device will need to be on the same WiFi network for this to work.  We will be proxying traffic from your device to Constructor's servers through your computer so that we can view the requests and responses in plain text.

Make sure that you are connected to whatever VPN you need to be connected to in order to access other domains outside of Constructor i.e (http://staging.yourdomain.com)
​
# Install and start Charles Proxy
* Install Charles proxy from https://www.charlesproxy.com/
* Start Charles proxy
* Enable SSL proxying for *.cnstrc.com 
<kbd>
<img width="600" alt="Screen Shot 2021-03-16 at 2 11 55 PM" src="https://user-images.githubusercontent.com/45833304/111708219-abe29f00-8802-11eb-9caf-f9fafb46c02e.png">
</kbd>
<br/><br/>
<kbd>
<img width="600" alt="Screen Shot 2021-03-16 at 2 12 44 PM" src="https://user-images.githubusercontent.com/45833304/111381426-f0cfcf80-8662-11eb-9e4b-018dd4e40bbc.png">
</kbd>
​

# Get the IP Address and port to send traffic from your device through your computer
* Option + click on the WiFi symbol on macOS to get your local IP Address (192.168.x.x)
* Go to Proxy / Proxy Settings > to discover the port to connect your device to (8888)
<kbd>
<img width="600" alt="Screen Shot 2021-03-16 at 2 08 26 PM" src="https://user-images.githubusercontent.com/45833304/111381642-355b6b00-8663-11eb-926b-bd1d929063c7.png">
</kbd>
<br/><br/>
<kbd>
<img width="600" alt="Screen Shot 2021-03-16 at 1 34 41 PM" src="https://user-images.githubusercontent.com/45833304/111381684-42785a00-8663-11eb-9d33-bb521524791c.png">
</kbd>
​

# Connect your iPhone to your computer 
* Go to your WiFi settings and select your current WiFi network to configure your proxy settings
<kbd>
<img width="200" alt="Screen Shot Mobile 1" src="https://user-images.githubusercontent.com/45833304/111705675-54dacb00-87fe-11eb-877e-8b2169fedf83.jpeg">
</kbd>

<kbd>
<img width="200" alt="Screen Shot Mobile 2" src="https://user-images.githubusercontent.com/45833304/111707059-9ff5dd80-8800-11eb-998e-1d4085141874.jpeg">
</kbd>

<kbd>
<img width="200" alt="Screen Shot Mobile 3" src="https://user-images.githubusercontent.com/45833304/111705706-5a381580-87fe-11eb-89cc-78984da5e1bc.jpeg">
</kbd>
<br/><br/>

* Edit your proxy settings from None to Manual
* Set your proxy server to your local IP Address
* Set your proxy port to the port Running Charles
<kbd>
<img width="200" alt="Screen Shot Mobile 4" src="https://user-images.githubusercontent.com/45833304/111706728-03334000-8800-11eb-948d-f112c416d951.jpeg">
</kbd>
<br/><br/>

# Install SSL Certificate
* In Charles, allow the incoming connection from your iPhone Device
* From a browser on your device, visit  http://chls.pro/ssl and download the SSL certificate from Charles and install it
<kbd>
<img width="200" alt="Screen Shot Charles 5" src="https://user-images.githubusercontent.com/45833304/111708057-602ff580-8802-11eb-9def-4df873beb4d2.jpg">
</kbd>
<kbd>
<img width="200" alt="Screen Shot Charles 0" src="https://user-images.githubusercontent.com/45833304/111707643-ad5f9780-8801-11eb-9dee-b8645a8fdf28.jpg">
</kbd>
<kbd>
<img width="200" alt="Screen Shot Charles 8" src="https://user-images.githubusercontent.com/45833304/111705703-599f7f00-87fe-11eb-8fad-3ec57b61427b.jpeg">
</kbd>
<kbd>
<img width="200" alt="Screen Shot Charles 7" src="https://user-images.githubusercontent.com/45833304/111705702-599f7f00-87fe-11eb-811d-5ca573ef7aa4.jpeg">
</kbd>
<kbd>
<img width="200" alt="Screen Shot Charles 6" src="https://user-images.githubusercontent.com/45833304/111705701-5906e880-87fe-11eb-85b3-779e54cc1aa3.jpeg">
</kbd>
<kbd>
<img width="200" alt="Screen Shot Charles 5" src="https://user-images.githubusercontent.com/45833304/111705698-5906e880-87fe-11eb-91be-89c27eb473fc.jpeg">
</kbd>
<kbd>
<img width="200" alt="Screen Shot Charles 4" src="https://user-images.githubusercontent.com/45833304/111705695-586e5200-87fe-11eb-88ed-a6a35ec5be16.jpeg">
</kbd>
<br/><br/>

* If you are on iOS 10.3 or later, open the Settings.app and navigate to General > About > Certificate Trust Settings, and find the Charles Proxy certificate, and switch it on to enable full trust for it
<kbd>
<img width="200" alt="Screen Shot Charles 0" src="https://user-images.githubusercontent.com/45833304/111707643-ad5f9780-8801-11eb-9dee-b8645a8fdf28.jpg">
</kbd>
<kbd>
<img width="200" alt="Screen Shot Charles 3" src="https://user-images.githubusercontent.com/45833304/111705694-57d5bb80-87fe-11eb-899c-a3b27c6e6e6d.jpeg">
</kbd>
<kbd>
<img width="200" alt="Screen Shot Charles 2" src="https://user-images.githubusercontent.com/45833304/111705690-57d5bb80-87fe-11eb-92e9-f08f8549d371.jpeg">
</kbd>
<kbd>
<img width="200" alt="Screen Shot Charles 1" src="https://user-images.githubusercontent.com/45833304/111705686-573d2500-87fe-11eb-8b56-c947821d10aa.jpeg">
</kbd>
​

# From Charles Proxy
* Clear existing traffic
* Toggle to sequence instead of structure
<kbd>
<img width="600" alt="Screen Shot 2021-03-16 at 2 51 56 PM" src="https://user-images.githubusercontent.com/45833304/111703944-9fa71380-87fb-11eb-92de-c7d9dd4f868c.png">
</kbd>
<br/><br/>

* Filter traffic on cnstrc.com
* Snoop on HTTPS traffic
* Trigger events/requests within the app
* Make sure that you can see both requests and responses (responses will be in plain text if the SSL certificate installed correctly)
<kbd>
<img width="600" alt="Screen Shot 2021-03-18 at 2 51 50 PM" src="https://user-images.githubusercontent.com/45833304/111703770-58208780-87fb-11eb-8bcc-398723399b1d.png">
</kbd>
​

​
# When you are done
* Remove the proxy setting on your device