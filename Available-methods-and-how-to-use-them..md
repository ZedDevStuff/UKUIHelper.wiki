# How to use it?
To start using UIHelper, add `using UKUIhelper;` to your script. All available methods are accessed with `UIHelper`.
# "Create" Methods

The "Create" methods, as their name suggests, creates an object and returns it.
Here is a list of currently implemented ones
```cs
UIHelper.CreateButton();

UIHelper.CreateText();

UIHelper.CreateToggle();

UIHelper.CreateImage();

UIHelper.CreatePanel();

UIHelper.CreateInputField();

UIHelper.CreateSlider();

UIHelper.CreateScrollbar();
```
# The "LoadSprite()" method
LoadSprite loads an image from a path and transforms it into a ready-to-use sprite.
```cs
UIHelper.LoadSprite(string path,Vector4 border,float pixelsPerunit)
```
# RectTranform extension
UKUIHelper extends the RectTransform component to make things easier. The currently present features are
```cs
// Allows you to use anchor presets with code without touching anchorMin and anchorMax
RectTransform.SetAnchor(AnchorPresets)
// Allows you to control the pivot 
RectTransform.SetPivot(PivotPresets)
// Allows you to control the rect more precisely
RectTransform.SetRect(Rect4)
```
Rect4 is a struct comprised of 4 floats: top, bottom, left and right.
They face inward, so take that into account when using it.
If you use `RectTransform.SetRect()`, please refrain from using `RectTransform.sizeDelta` as they overwrite each other.
# Exemples
```cs
using BepInEx;
using System.IO;
using UKUIHelper;
using UnityEngine;
using UnityEngine.UI;

namespace Exemple
{
    [BepInPlugin("Exemple", "Exemple", "1.0.0")]
    public class Plugin : BaseUnityPlugin
    {
        bool isImageActive = true;
        GameObject image,button;
        Sprite sprite;
        private void Awake()
        {
            // Loads an image from the executable folder
            sprite = UIHelper.LoadSprite(Directory.GetCurrentDirectory() + "image.png");
            // Assign it to a new image
            // Don't forget that you need to parent any UI element to a canvas for hem to show up, i won't do that here because you might add them at different places 
            image = UIHelper.CreateImage();
            // Anchor it to the top
            image.GetComponent<RectTransform>().SetAnchor(AnchorPresets.TopCenter);
            image.GetComponent<RectTransform>().anchoredPosition = new Vector2(0,-100);
            image.GetComponent<RectTransform>().sizeDelta = new Vector2(200,200);
            image.GetComponent<Image>().sprite = sprite;

            // Create a new button
            button = UIHelper.CreateButton();
            button.GetComponent<RectTransform>().SetAnchor(AnchorPresets.TopCenter);
            button.GetComponent<RectTransform>().anchoredPosition = new Vector2(0,-100);
            // Make it do stuff
            button.GetComponent<Button>().onClick.AddListener(() => ToggleImage());
        }
        void ToggleImage()
        {
            isImageActive = !isImageActive;
            image.SetActive(isImageActive);
        }
    }
}
 

```