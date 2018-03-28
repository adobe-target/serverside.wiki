We are going to create a A/B test where we will show 3 different banners on the homepage.

![serverside-a3-story](https://raw.githubusercontent.com/adobe-target/serverside-testing/master/wiki-images/serverside-a3-story-v2.png)

### Step 1 : Your unique user number

Make sure you know your unique user number. Your unique user number is on the paper on your work station. If you don't have one, please inform the instructor or one of the teaching assistants. 

### Step 2 : Create the Target Location (mbox) in the react app

2a. Open Brackets and navigate to src > routes > ab.js

![serverside-a3-file-nav](https://raw.githubusercontent.com/adobe-target/serverside-testing/master/wiki-images/serverside-a3-file-nav-v2.png)

2b. In the ab.js file, `z1-serverside-ab` is the name of the target location. Replace z1 with your unique user number.

![serverside-a3-rename-user](https://raw.githubusercontent.com/adobe-target/serverside-testing/master/wiki-images/serverside-a3-rename-user-v2.png)

2c. Hit Cmd + S to save the file.

### Step 3 : Create your A/B test in the Target UI

3a. Go to the Target UI. 

3b. Click the blue 'Create Activity' button and then select A/B Test

![serverside-l3-create-ab](https://raw.githubusercontent.com/adobe-target/mobile-lab/master/wiki-images/mobile-l3-create-ab.png)

3c. Select the 'Other/API' option and then select 'No property restrictions'. Click Next

![serverside-l3-select-form](https://raw.githubusercontent.com/adobe-target/serverside-testing/master/wiki-images/mobile-l3-select-form-v2.png)

3d. Rename your activity. Prefix your activity with your user number followed by L4242. (Eg: K7-L479 AB Test).

****
![](https://raw.githubusercontent.com/adobe-target/mobile-lab/master/wiki-images/icon-warning.png) Since all the participants are sharing the same account, it is very important to add the prefix (Eg: K7-L479) to all your activities.
****

![serverside-a3-rename-activity](https://raw.githubusercontent.com/adobe-target/serverside-testing/master/wiki-images/serverside-a3-rename-activity-v2.png)

3e. Select or type your location in the box. If your location isn't showing up in the dropdown, that is alright. 

![serverside-a3-type-location](https://raw.githubusercontent.com/adobe-target/serverside-testing/master/wiki-images/serverside-a3-type-location-v2.png)

3f. Click on the small arrow after 'Default Content' and select 'Change HTML Offer'. This will open a dialog.

![serverside-a3-change-offer](https://raw.githubusercontent.com/adobe-target/serverside-testing/master/wiki-images/serverside-a3-change-offer-v2.png)

3g. Select the offer titled 'L479-AB Test -ExpA' and click Save

![serverside-a3-select-offer](https://raw.githubusercontent.com/adobe-target/serverside-testing/master/wiki-images/serverside-a3-select-offer-v2.png)

3h. Click on 'Add Experience' and repeat steps 3f and 3g to add your 'L479-AB Test- Exp B' and 'L479-AB Test- Exp C' experiences. After you complete this step, your screen should look like this

![serverside-a3-create-review](https://raw.githubusercontent.com/adobe-target/serverside-testing/master/wiki-images/serverside-a3-create-review.png) 

3i. Click 'Next' and review your test setup. 

![serverside-a3-target-review](https://raw.githubusercontent.com/adobe-target/serverside-testing/master/wiki-images/serverside-a3-target-review.png) 

3j. Click 'Next' to go to the Goal & Settings screen. On this screen, select 'Adobe Target' as your reporting source. 
