Welcome to the fow-competitive-plugin wiki!

## How to install the plugin
1. Install Chrome Browser ([Download page](https://www.google.com/chrome/))
2. Enable Developer mode ([How to enable dev mode](https://developer.chrome.com/docs/extensions/mv3/faq/#faq-dev-01)) 
    > You will need the Developer mode enabled to install the plugin, since it is not officially published in Extension Store
3. Download the latest version of the plugin's code ([Release page](https://github.com/simpleAndrew/fow-competitive-plugin/releases))
    > Pick the latest release, click Assets and download the plugin's code.
4. Unarchive the plugin on your local disk
5. Go to Chrome Extension page, click "Load Unpacked" button and select the folder with downloaded plugin.

That's it. The plugin is installed

## How to use the plugin

Start building your force in the forces.flamesofwar.com. As soon as you open a unit that has unmodified points plugin will automatically adjust them on the page and mark adjusted points with "*" symbol. If you hover the cursor over the adjusted cost, pop-up will show the original point cost.

  > <img width="397" alt="Screenshot 2022-08-18 at 20 24 43" src="https://user-images.githubusercontent.com/1022228/185467286-ed41ca62-cc60-450d-8cac-2fd466e215c6.png">
  > <img width="388" alt="Screenshot 2022-08-18 at 20 24 53" src="https://user-images.githubusercontent.com/1022228/185467359-0d36fa44-2ef1-43e4-9cd1-6fca35f1e1e4.png">


The adjustments of point costs will accumulate and change the formation and army cost (with a pop-up showing the original cost there as well)

  > <img width="404" alt="Screenshot 2022-08-18 at 20 28 57" src="https://user-images.githubusercontent.com/1022228/185467958-b5626a54-d462-4375-ac64-f03aa3325be9.png">

On "View Force" page adjustment is also done:

  > <img width="968" alt="Screenshot 2022-08-18 at 20 30 28" src="https://user-images.githubusercontent.com/1022228/185468260-dcd1d687-7a85-42bb-b19e-3d1b5b74a31f.png">

## Exceptions
* Old lists are not adjusted automatically. Some changes might be shown on "View Force" but to get the plugin to work one must go and build save each unit again with plugin active.
* The list has to build the force using the same chrome tab all the time, otherwise the adjustments might be corrupted.
* Print as PDF won't have the points adjusted. If you want to print the list with new points, use "Print Page" function of the browser (Chrome menu -> File -> Print)
* Copying a list won't carry over the adjusted points.
* Saved Forces doesn't indicate which lists have adjustments for them ([But I'm working on it](https://github.com/simpleAndrew/fow-competitive-plugin/issues/4))





