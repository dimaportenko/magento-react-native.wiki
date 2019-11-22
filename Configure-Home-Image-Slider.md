**You can add multiple slider at Home Page, follow this guide to upload image and use in Slider**

1. goto `content > Block` in magento admin
2. Open the block you created for mobile home page in edit mode
3. Click on `Show/Hide Editor` button
4. Click on `Insert Image` button
![insert_image(1)](https://user-images.githubusercontent.com/13250741/69407703-2db7da80-0d2b-11ea-86d4-e71652e39388.png)
5. Upload an image by clicking on `browse` button
![browse_image(1)](https://user-images.githubusercontent.com/13250741/69407851-85564600-0d2b-11ea-8db5-aa02841b5aab.png)
6. Click on the image and click on `insert file` button
![insert_img(1)](https://user-images.githubusercontent.com/13250741/69407941-be8eb600-0d2b-11ea-9d8d-ca3762644ee8.png)
7. Copy the image link  and paste it into slider array and remove the img tag
   ```
   <img src="{{media url="wysiwyg/new_home_page.png"}}" alt="" />
   ```