1. The first step will be making sure you are logged into your own github.  After you log in, click on the fork button.  Once you have done those two, move on to the next step
![](https://user-images.githubusercontent.com/20713301/148287286-b57fc10d-968f-4d38-947c-e3e71a904052.png)

2. Next step you will have to open your discordapp, and click on the plus sign to create a new server.  Or use another server that you have primary control over.
![](https://user-images.githubusercontent.com/20713301/148288965-3ea90987-bcbb-477a-b9b0-91ed149fa8da.png)

3. Now you will click on the little gear by your general chat. 
4. Select "Integrations"

![](https://user-images.githubusercontent.com/20713301/148287291-d8260d86-a9a5-4f44-9daa-326b6b89df5c.png)           ![](https://user-images.githubusercontent.com/20713301/148287292-9199ecc6-6816-4b07-84f6-25f151a18f1b.png)

5. Select webhooks.

![](https://user-images.githubusercontent.com/20713301/148287293-c17d0b8e-91db-42c8-8f39-5f9f4c9649f9.png)

6. Select "New Webhook"

![](https://user-images.githubusercontent.com/20713301/148287294-0f2b3e0f-8806-416d-94e6-3c4141f6e8f0.png)

7. Name your webhook whatever you want. Or leave it.    Then hit "Copy Webhook URL"

![](https://user-images.githubusercontent.com/20713301/148290587-1f4a2168-1a7f-431e-b4ab-b24d691a1a1b.png)

8. Now head back to your github fork, and click the gear icon for settings.

![](https://user-images.githubusercontent.com/20713301/148287297-b0875928-3537-42ad-b657-efe2e212c4f3.png)

9. Click on "Webhooks"

![](https://user-images.githubusercontent.com/20713301/148287298-49d39d0a-25f9-4d8a-bd67-063e5f6b2b59.png)

10. Select "Add webhook"

![](https://user-images.githubusercontent.com/20713301/148287299-aecabe0d-980d-4497-8b50-e01c7a381c4d.png)

11. Now the URL you copied earlier from discord?, Instruction #7.   Paste it here and hit "Add webhook" at the bottom.

![](https://user-images.githubusercontent.com/20713301/148287300-4c2397e2-f26f-4f6d-ba0a-e4e0035aa794.png)


Final step is to open params.ini and paste that URL where it says custom_message_hook. You can also change discord_status_count to a lower number if you want more frequent status updates.    The default will be every 20 runs it'll post a status update.  

![](https://user-images.githubusercontent.com/20713301/148287301-ab093f43-3da8-4c9d-8545-127a699ab9d9.png)

