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
# RectTranform extension
UKUIHelper extends the RectTransform component to make some things easier. Currently, the only currently present feature is
```cs
RectTransform.SetAnchor(AnchorPresets)
```
It allows you to use Anchor presets with code