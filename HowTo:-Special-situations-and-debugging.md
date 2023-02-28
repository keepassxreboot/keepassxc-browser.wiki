# Filling: Extra / third field

Sometimes login pages have a third field user would like to fill. Use the following instructions to add one:
1. Choose Username, Password and String Field from Custom Login Fields icon using the extension popup. Confirm the selections.
2. Add a new attribute to your entry using KeePassXC. It must start with `KPH: `, but the name and value does not matter. If multiple String Fields are selected, the KPH attributes are used in the alphabetical order.
3. Refresh the web page. The new KPH attribute should be filled to the third extra field.

![Extra Field](https://user-images.githubusercontent.com/24570482/221929971-19972643-649c-48af-9e15-049d798263eb.gif)

![Extra Field](https://user-images.githubusercontent.com/24570482/221941285-37e92a33-37f1-4930-a9b6-678f8f23b2fc.gif)

# Firefox: Debug background scripts

1. Go to `about:debugging`, select "This Firefox" page.
2. Click "Inspect" at the top right of the extension card.
3. Go to Debugger tab.

![Firefox - Debug background scripts](https://user-images.githubusercontent.com/24570482/221930100-f2e9eb54-b9de-473d-8193-64c8f5d9df44.gif)

# Firefox: Debug content scripts

1. Right-click on web page and select "Inspect".
2. Go to Debugger tab.

![Firefox - Debug content scripts](https://user-images.githubusercontent.com/24570482/221930245-b8f6f032-4253-4427-8d6e-a2e2e5a73ca5.gif)

# Chromium based browsers: Debug background scripts

1. Go to `chrome://extensions`, `edge://extensions` etc. depending on your browser.
2. Enable Developer Mode.
3. Click the "Background page" after "Inspect views" text in the extension card.
4. Go to Sources tab and look for the temporary extension ID from the tree.

![Edge - Debug background scripts](https://user-images.githubusercontent.com/24570482/221930321-dfca2ab3-9df3-433e-b215-6bc8bd81912c.gif)

# Chromium based browsers: Debug content scripts

1. Right-click on web page and select "Inspect".
2. Go to Sources tab.
3. Select Content Scripts from the tree view.
4. Look for KeePassXC-Browser from the list.

![Edge - Debug content scripts](https://user-images.githubusercontent.com/24570482/221930137-15a21172-cb4f-48a9-b0f8-d27720208431.gif)

