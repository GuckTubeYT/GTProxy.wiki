Now, on this page will tell you how to Connecting to GTProxy

# Windows
1. run Command Prompt as Administrator
2. type `notepad drivers/etc/hosts` on Command Prompt, and it will open Notepad
3. and then, type `127.0.0.1 www.growtopia1.com` and `127.0.0.1 www.growtopia2.com` on hosts, and it will like this
![image](https://user-images.githubusercontent.com/56192597/220094298-4ba51da3-d201-439a-96e1-6cda45d22515.png)
4. save it, and then you can run the proxy

# Linux
1. Install text editor app (i recommended using nano)
2. After install text editor app, type `sudo nano /etc/hosts` (if you are on root user, you no need to add `sudo` command)
3. and then, type `127.0.0.1 www.growtopia1.com` and `127.0.0.1 www.growtopia2.com` on hosts, and it will like this

![image](https://user-images.githubusercontent.com/56192597/220095198-bb90085d-bfde-42d4-b716-30b945cb7a04.png)

4. press CTRL + X to save the file, and then, you can run the proxy

# Android (Without root)

1. Download and Install PowerTunnel-Android [here](https://github.com/krlvm/PowerTunnel-Android/releases/)
2. After download and install PowerTunnel-Android, Download PowerTunnel-WebRedirect Plugin [here](https://github.com/GuckTubeYT/PowerTunnel-WebRedirect)
3. To add the plugin, open PowerTunnel app, and then press Plugins <img width="15" alt="Screenshot 2023-02-15 070749" src="https://user-images.githubusercontent.com/56192597/218891777-6fc0be5c-13ad-49dd-8bcd-a578085fdc49.png">
4. And then, press + to install the plugin, and then select PowerTunnel-WebRedirect.jar
5. After add the plugin, press options at WebRedirect
6. And then, make it like this<br>
![image](https://user-images.githubusercontent.com/56192597/218891227-2c8f7867-097a-4e56-8841-e9e32dd3ee08.png)<br>
7. After you set like that screenshot, goto back, and checklist the PowerTunnel-WebRedirect
8. now you can start the PowerTunnel
9. after start the PowerTunnel, goto httpService, and then change port to 8080 at [line 163](https://github.com/GuckTubeYT/GTProxy/blob/d79049d48f7ace68a967ebfb8145ffce8a25174f/httpService.c#L163)
10. after change the port, build (type `bash build.sh`) and then you can run the proxy `./proxy`

- If you still dont understand, you can watch this video https://youtu.be/GRho3wUTuKY