# Setup VS Code to Attach to Electron for Debugging

1) Launch VS Code

2) Click on Extensions Button

![extensions button](https://cloud.githubusercontent.com/assets/10502797/23568866/7868f660-0011-11e7-867e-c5ed4951e253.png)

3) When extension list appears in the search box search for ‘chrome’

![screen shot 2017-03-03 at 1 06 03 pm](https://cloud.githubusercontent.com/assets/10502797/23569024/304ab778-0012-11e7-987d-05515609149a.png)

4) Install the ‘Debugger for Chrome’ extension

![screen shot 2017-03-03 at 1 06 48 pm](https://cloud.githubusercontent.com/assets/10502797/23569064/517e64da-0012-11e7-99df-e643ba1aacc7.png)

5) After installing click to Relaunch VS Code

6) Once VS Code is up Go to View->Debug

![screen shot 2017-03-03 at 1 09 30 pm](https://cloud.githubusercontent.com/assets/10502797/23569137/b00df196-0012-11e7-8ae2-e59de45aa154.png)

7) Under the ‘No Configurations’ drop down 

![screen shot 2017-03-03 at 1 10 21 pm](https://cloud.githubusercontent.com/assets/10502797/23569159/c8b6c2e0-0012-11e7-9a3e-3a2e6db84a67.png)

8) Pick ‘Add Configuration’

![screen shot 2017-03-03 at 1 11 02 pm](https://cloud.githubusercontent.com/assets/10502797/23569174/e3fa5102-0012-11e7-8efa-c7653ac403a1.png)

9) When launch.json comes up in editor pane, pick Chrome: Launch

![screen shot 2017-03-03 at 1 11 45 pm](https://cloud.githubusercontent.com/assets/10502797/23569205/ffd9cf42-0012-11e7-8d4b-dca698790c3d.png)

10) Change the configuration to be:

![screen shot 2017-03-03 at 1 27 47 pm](https://cloud.githubusercontent.com/assets/10502797/23569666/3edc6982-0015-11e7-8176-e8fcf6a5b892.png)

11) Save file

12) Under Configuration Drop down pick Launch Electron Main

![screen shot 2017-03-03 at 1 28 50 pm](https://cloud.githubusercontent.com/assets/10502797/23569678/5ff203a2-0015-11e7-80f8-8f0a4bb2d72c.png)

13) Make sure all Electron windows are closed

14) Run `npm run live-reload`

14) Once Electron is fully up, Click Play button

![screen shot 2017-03-03 at 1 28 36 pm](https://cloud.githubusercontent.com/assets/10502797/23569699/8b95de52-0015-11e7-930a-41a1d6c3e7af.png)

15) Set a breakpoint in a ts file by clicking on left of line number

![screen shot 2017-03-03 at 1 30 56 pm](https://cloud.githubusercontent.com/assets/10502797/23569733/bb475cf2-0015-11e7-9206-e0f8ad6e31e3.png)

16) Go to place where that line is executed in Electron App

17) See it hit the breakpoint and use controls to step through file

![screen shot 2017-03-03 at 1 33 27 pm](https://cloud.githubusercontent.com/assets/10502797/23569792/099d68c4-0016-11e7-8e03-cb9d2450a3b2.png)