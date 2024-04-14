1. Insert your SD Card into your PC.
2. Download [Simple Badge Injector](https://github.com/AntiMach/simple-badge-injector/releases/latest).
3. Insert your SD Card into your console.
4. Use Nimbus to switch to Pretendo if you are Nintendo Network.
5. Open Simple Badge Injector and make a note of the "Nintendo Network ID" value.
6. Still inside SBI, choose the option to dump your badge data files.
7. Turn off your 3DS and remove the SD card. Insert your SD card into your PC.
8. Download and open [Advanced Badge Editor](https://github.com/AntiMach/advanced-badge-editor/releases/latest).
9. Go to File > Open Data, then choose the folder where BadgeData.dat and BadgeMngFile.dat are. (They are located at `sd:/3ds/SimpleBadgeInjector/Dumped`)
10. Check the right side of the window, and check if there is any badge data, if there is not any, your badge data may corrupted, restore a backup or do the [AllBadge guide](https://gbatemp.net/threads/get-any-official-badges-without-other-users-data.476300)
11. Replace the NNID value with the one you made a note of in SBI earlier.
12. Select File > Save Data to save the modified file separately from the backup.
13. Put your modified badge data filed into `sd:/3ds/SimpleBadgeInjector`
14. Put your SD card back into your 3DS and go back into SBI
15. Inject your modified badge data files.

### If you encounter any errors, restore your backed up badge data through SBI. Injecting badges while using Pretendo Network will make them disappear when swapping back to Nintendo Network, and vice versa.

## If you have 2 ID0's please follow this guide.
1. Rename Nintendo 3DS to `BACKUP_Nintendo 3DS`
2. Insert your SD card into your console and power it on
3. Wait your the console to generate SD card data
4. Your applications will have disappeared. This is normal and will be resolved shortly
5. Power off the console and insert your SD card into your computer
6. You should now have a newly created Nintendo 3DS folder in addition to your existing renamed `BACKUP_Nintendo 3DS` folder
7. Determine the correct ID0 (32-character folder) in the newly created `Nintendo 3DS` folder.
8. Write down the first few characters of the folder you see
9. This is your true ID0, which we will keep in the real Nintendo 3DS folder
10. Delete the ID0 from the current `Nintendo 3DS` folder
11. Move the true ID0 folder from the `BACKUP_Nintendo 3DS` folder to the Nintendo 3DS folder
12. If it exists, move the Private folder from the `BACKUP_Nintendo 3DS folder` to the `Nintendo 3DS` folder