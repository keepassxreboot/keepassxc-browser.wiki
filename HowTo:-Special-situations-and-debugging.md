# Filling: Extra / third field

Sometimes login pages have a third field user would like to fill. Use the following instructions to add one:
1. Choose Username, Password and String Field from Custom Login Fields icon using the extension popup. Confirm the selections.
2. Add a new attribute to your entry using KeePassXC. It must start with `KPH: `, but the name and value does not matter. If multiple String Fields are selected, the KPH attributes are used in the alphabetical order.
3. Refresh the web page. The new KPH attribute should be filled to the third extra field.

![Extra Field](https://user-images.githubusercontent.com/24570482/221941285-37e92a33-37f1-4930-a9b6-678f8f23b2fc.gif)

# Firefox: Debug background scripts

1. Go to `about:debugging`, select "This Firefox" page.
2. Click "Inspect" at the top right of the extension card.
3. Go to Debugger tab.

![Firefox - Debug background scripts](https://user-images.githubusercontent.com/24570482/221942349-744daa7f-50b7-40d4-bbcb-6f0bae11406b.gif)

# Firefox: Debug content scripts

1. Right-click on web page and select "Inspect".
2. Go to Debugger tab.

![Firefox - Debug content scripts](https://user-images.githubusercontent.com/24570482/221942385-b30c1227-220f-4eac-b9df-48213dc02636.gif)

# Chromium based browsers: Debug background scripts

1. Go to `chrome://extensions`, `edge://extensions` etc. depending on your browser.
2. Enable Developer Mode.
3. Click the "Background page" after "Inspect views" text in the extension card.
4. Go to Sources tab and look for the temporary extension ID from the tree.

![Edge - Debug background scripts](https://user-images.githubusercontent.com/24570482/221942426-72e26d29-ba02-4286-9cb8-5680de250f3e.gif)

# Chromium based browsers: Debug content scripts

1. Right-click on web page and select "Inspect".
2. Go to Sources tab.
3. Select Content Scripts from the tree view.
4. Look for KeePassXC-Browser from the list.

![Edge - Debug content scripts](https://user-images.githubusercontent.com/24570482/221942473-c1f310b9-17f3-48ef-8f23-97178289a9f2.gif)

