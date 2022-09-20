## UI fundamental
UI Features in game are implemented according to the MVP pattern. Consists of 3 main components: 
<details>
<summary>Model</summary>
The traditional Model:

* Holds no view data nor view state data. 
* Is accessed by the Presenter and other Models only
* Will trigger events to notify external system of changes.
* Reference: [IModel](https://github.com/mechmasterstudio/mech-game/blob/develop/MechMaster/Assets/Scripts/Core/ScreenFlow/BaseScreen/Model/IUIModel.cs)
</details> 

<details>
<summary>Presenter</summary>
The Presenter is the link between the Model and the View. It holds the state of the View and updates it depending on that state and on external events:

* Holds the application state needed for that view
* Controls view flow
* Shows/hides/activates/deactivates/updates the view or parts of the view depending on the state.
* Handles events either triggered by the player in the View (e.g. the player touched a button) or triggered by the Model (e.g. the player has gained XP and that triggered a Level Up event so the controller updates the level Number in the view)
* Reference: [IPresenter](https://github.com/mechmasterstudio/mech-game/blob/develop/MechMaster/Assets/Scripts/Core/ScreenFlow/BaseScreen/Presenter/IUIPresenter.cs), [BaseScreenPresenter](https://github.com/mechmasterstudio/mech-game/blob/develop/MechMaster/Assets/Scripts/Core/ScreenFlow/BaseScreen/Presenter/BaseScreenPresenter.cs)
</details> 

<details>
<summary>View</summary>
 The responsibilities of a view are:

* Handle references to elements needed for drawing (Textures, FXs, etc)
* Perform Animations
* Receive User Input
* ..
* Reference: [IView](https://github.com/mechmasterstudio/mech-game/blob/develop/MechMaster/Assets/Scripts/Core/ScreenFlow/BaseScreen/View/IUIView.cs), [BaseView](https://github.com/mechmasterstudio/mech-game/blob/develop/MechMaster/Assets/Scripts/Core/ScreenFlow/BaseScreen/View/BaseView.cs)
</details> 

## Screen Manager
Control open and close flow of all screens. When a new screen opened, the behind screen will be hidden. Otherwise, when a screen on top of display is closed, the behind screen will be shown. It has the following main functions:

        /// <summary>
        /// Get instance of a screen
        /// </summary>
        /// <typeparam name="T">Type of screen presenter</typeparam>
        public UniTask<T> GetScreen<T>() where T : IUIPresenter;

        /// <summary>
        /// Open a screen by type
        /// </summary>
        /// <typeparam name="T">Type of screen presenter</typeparam>
        public UniTask<T> OpenScreen<T>() where T : IUIPresenter;

        /// <summary>
        /// Close a screen on top
        /// </summary>
        public void CloseCurrentScreen();

Reference : [ScreenManager.cs](https://github.com/mechmasterstudio/mech-game/blob/eab07b0c2b685e85abd9ee8392ff326f158e53e5/MechMaster/Assets/Scripts/Core/ScreenFlow/Managers/ScreenManager.cs)
## Implement UI Flow
We have two basic types of UI screens :  Screen and Popup. Refer to the following links to know how to create a basic screen or popup in the game:
* https://github.com/mechmasterstudio/mech-game/wiki/Screen
* https://github.com/mechmasterstudio/mech-game/wiki/Popup

After creating a basic screen, we have two common use cases:
#### 1. Manual initialization
- Drag the screen prefab to RootUICanvas on Scene that you want
- Binding the screen presenter to the Installer of that Scene by the extension method [ InitScreenManually](https://github.com/mechmasterstudio/mech-game/blob/eab07b0c2b685e85abd9ee8392ff326f158e53e5/MechMaster/Assets/Scripts/Utils/ZenjectUtils.cs#L33)

Example : 
```cs
    public class LoadingSceneInstaller : BaseSceneInstaller
    {
        public override void InstallBindings()
        {
            base.InstallBindings();
            //Create Loading screen
            this.Container.InitScreenManually<LoadingScreenPresenter>();
        }
    }
```
- if you want the screen to show up as soon as the scene is loaded, you should call `OpenView` function in event `OnViewReady` method like this
```cs
    protected override void OnViewReady()
    {
        base.OnViewReady();
        this.OpenView();
    }
```

#### 2. Dynamic initialization
- Drag the screen prefab to Addressables Groups and Simplify Addressable Name
- If you want to open that screen somewhere then Inject IScreenManager and invoke method OpenView
Example: 
```cs
   await screenManager.OpenView<TestScreenPresenter>();
```

