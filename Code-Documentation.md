# Event Liste

- `DialogStartedEvent<bool>` → `DialogManager.cs`
    - `GameManager.cs`:
        - Freeze + Unfreeze Movement

- `InteractingEvent<bool>` → `InspectorCanvas.cs`
    - `GameManager.cs`:
        - Freeze + Unfreeze Movement
        - Set Interacting (bool)
- `InteractedEvent<Interactable>` → `Interactable.cs`
    - `Inventory.cs`
        - AddItem
    - `Quest.cs`
        - CompleteQuest
    - `StickerManager.cs`
        - AddSticker
- `InteractionPressedEvent` → `GameManager.cs`
    - `Collect.cs`
        - unsubscribe when collected
    - `Interaction.cs`
        - TryInteracting

- `PausePressedEvent` → `GameManager.cs`
    - `PauseMenu.cs`
        - PauseInteraction
- `ResumeGameEvent` → `MenuObject.cs`
    - `PauseMenu.cs`
        - ResumeGame
- `PlayGameEvent` → `MenuObject.cs`
    - `MainMenu.cs`
        - PlayGame
- `QuitGameEvent` → `MenuObject.cs`
    - `MainMenu.cs`
        - QuitGame
- `QuitGameEvent` → `PopUpWindow.cs`
    - `GameManager.cs`
        - QuitGame
- `LoadMainMenuEvent` → `PopUpWindow.cs`
    - `GameManager.cs`
        - LoadMainMenu
- `ClosePopUpEvent` → `PopUpWindow.cs`
    - `MenuObject.cs`
        - Buttons aktivieren
- `CompletedQuestEvent` → `Quest.cs`
    - `WalkiTalki.cs`
        - Call Player

- `QuestWasGiven<Quest>` → `QuestGiver.cs`

- `AddedStickerToLexiconEvent<StickerItem>` → `StickerManager.cs`
    - StickerItem.cd
        - Add Sticker to Lexicon

# Yarn Commands
[Yarn Commands](https://yarnspinner.dev/docs/unity/working-with-commands/)
- `GiveQuest` → Funktion `SetQuest()` defined in `QuestGiver`