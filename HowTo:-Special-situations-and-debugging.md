# Filling: Extra / third field

Sometimes login pages have a third field user would like to fill. Use the following instructions to add one:
1. Choose Username, Password and String Field from Custom Login Fields icon using the extension popup. Confirm the selections.
2. Add a new attribute to your entry using KeePassXC. It must start with `KPH: `, but the name and value does not matter. If multiple String Fields are selected, the KPH attributes are used in the alphabetical order.
3. Refresh the web page. The new KPH attribute should be filled to the third extra field.

See the video: 
https://user-images.githubusercontent.com/24570482/221822221-0f8569e2-dd2a-4ac8-8e52-62d98fabbbb6.mp4

# Firefox: Debug background scripts

1. Go to `about:debugging`, select "This Firefox" page.
2. Click "Inspect" at the top right of the extension card.
3. Go to Debugger tab.

See the video:
https://user-images.githubusercontent.com/24570482/221823311-8d5aad20-9f13-4a15-9afb-1d5deb44926e.mp4

# Firefox: Debug content scripts

1. Right-click on web page and select "Inspect".
2. Go to Debugger tab.

See the video:
https://user-images.githubusercontent.com/24570482/221823573-0cb4f96d-5d60-4115-a288-f0268e2aa8aa.mp4

# Chromium based browsers: Debug background scripts

1. Go to `chrome://extensions`, `edge://extensions` etc. depending on your browser.
2. Enable Developer Mode.
3. Click the "Background page" after "Inspect views" text in the extension card.
4. Go to Sources tab and look for the temporary extension ID from the tree.

See the video:
https://user-images.githubusercontent.com/24570482/221824056-217fd66c-fdc4-4379-850c-e86dd81483e1.mp4

# Chromium based browsers: Debug content scripts

1. Right-click on web page and select "Inspect".
2. Go to Sources tab.
3. Select Content Scripts from the tree view.
4. Look for KeePassXC-Browser from the list.

See the video:
https://user-images.githubusercontent.com/24570482/221824433-128c2e79-d634-44a9-8b1d-064f0229e617.mp4

