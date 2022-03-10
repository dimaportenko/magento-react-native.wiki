### 1. Create new integration token in Magento Admin to receive store data in API

1. *goto* System > integrations

   ![Step 1](./images/integrations/1.png)

2. Click on `Add New integration` button to display the New Integration page.

   ![Step 2](./images/integrations/2.png)

3. Enter a unique name for the integration in the Name field. Then enter your admin password in the Your Password field.

   ![Step 3](./images/integrations/3.png)

4. Select Resource Access to 'All' under 'API' tab (NOTE: it is only for a quick start, for production you have to allow only resources required by the app)

   ![Step 4](./images/integrations/4.png)

5. Click Save to save your changes and return to the integrations page.

   ![Step 5](./images/integrations/5.png)

6. Click the Activate link in the grid that corresponds to the newly-created integration.

   ![Step 6](./images/integrations/6.png)

7. Click Allow

   ![Step 7](./images/integrations/7.png)

8. A dialog similar to the following displays: 

   ![Step 8](./images/integrations/8.png)

9. Copy the `Access Token` value and click on the `Done` button.

<hr/>

### 2. Setup new CMS block in Magento Admin which will be used in HomePage

1. *goto* Content > Blocks

   ![Step 1](./images/cms_block/1.png)

2. Click on `Add New Block` button

   ![Step 2](./images/cms_block/2.png)

3. Put your config inside `Content` section ([config sample](https://github.com/troublediehard/magento-react-native/blob/master/src/config/cms_block_config.json))

   ![Step 3](./images/cms_block/3.png)

> Note: The images `wysiwyg/home/home-main.jpg`, `wysiwyg/home/home-t-shirts.png`, `wysiwyg/home/home-eco.jpg` were upload in magento manually before this step and category id `30` and `31` are actual category id

> If you are having trouble with image slider, follow this guide to [Configure Home Page Image Slider](Configure-Home-Page-Image-Slider)

4. Save your block 

   ![Step 4](./images/cms_block/4.png)

5. Remember the id of this newly created CMS block

   ![Step 5](./images/cms_block/5.png)

<hr/>

### 3. Installing

1. Get the code

    ```bash
    git clone https://github.com/troublediehard/magento-react-native.git && cd magento-react-native
    ```

2. Install dependencies

    ```bash
    yarn install
    # only for iOS
    cd ios
    pod install
    ```

3. Rename `src/config/magento-sample.js` file  to `src/config/magento.js`

4. Change Magento base url to your magento website url in `src/config/magento.js`

   ![Step 4](./images/installation/4.png)

5. Replace `access_token` parameter in `magento.js` to Access Token from Integration you created.

   ![Step 5](./images/installation/5.png)

6. Replace `home_cms_block_id` parameter in `magento.js` with the cms block id you created.

   ![Step 6](./images/installation/6.png)

7. Run the project.

    ```bash
    # for iOS
    react-native run-ios
    ```

    ```bash
    # for android
    react-native run-android
    ```

8. Persist application data. 
   ```
   go to 'src/store/index.js'
   remove 'persistor.purge();'
   ````