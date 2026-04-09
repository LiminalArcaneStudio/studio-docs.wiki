# Naming Conventions & File Structure

**Liminal Arcane — Technical Standards**

> This document defines the file structure and naming conventions for all Liminal Arcane Unity projects. It is the source of truth for project organization and applies to all team members working in the repository.

---

## File Structure

Two templates are defined: **2D** and **3D**. Use the one matching your project type.

### 3D Project Template

```
Assets/
    Art/
        3D/
            Models/
                Characters/
                Environment/
                Props/
            Animations/
                Characters/
                    Player/
                    Enemies/
                    NPC/
                Environment/
            Textures/
                Characters/
                Environment/
                Props/
        2D/
            Sprites/
            Tilemaps/
        UI/
            Icons/
            Backgrounds/
            Buttons/
            Animations/
        Fonts/
    Audio/
        Music/
        SFX/
    Data/
        ScriptableObjects/
            Characters/
            Items/
            Config/
    Materials/
        Characters/
        Environment/
        Props/
        VFX/
    Prefabs/
        Characters/
            Player/
            Enemies/
            NPC/
        Environment/
        Items/
        UI/
        VFX/
        Lighting/
    Resources/
        Config/
        Localization/
    Scenes/
        MainMenu/
        Levels/
        Testing/
    Scripts/
        Core/
        Player/
        Enemies/
        Managers/
        UI/
        Utilities/
        Data/
    Settings/
    Shaders/
    VFX/
        Particles/
    Plugins/
    Editor/
    Tests/
```

### 2D Project Template

```
Assets/
    Art/
        2D/
            Sprites/
                Characters/
                Environment/
                Items/
                Effects/
            Tilemaps/
            Animations/
                Characters/
                    Player/
                    Enemies/
                    NPC/
                Environment/
        UI/
            Icons/
            Backgrounds/
            Buttons/
            Animations/
        Fonts/
    Audio/
        Music/
        SFX/
    Data/
        ScriptableObjects/
            Characters/
            Items/
            Config/
    Materials/
        Characters/
        Environment/
        VFX/
    Prefabs/
        Characters/
            Player/
            Enemies/
            NPC/
        Environment/
        Items/
        UI/
        VFX/
    Resources/
        Config/
        Localization/
    Scenes/
        MainMenu/
        Levels/
        Testing/
    Scripts/
        Core/
        Player/
        Enemies/
        Managers/
        UI/
        Utilities/
        Data/
    Settings/
    Shaders/
    VFX/
        Particles/
    Plugins/
    Editor/
    Tests/
```

---

## Key Folder Notes

**`Art/2D/Animations/` and `Art/3D/Animations/`**
All animation clips, animator controllers, and override controllers live inside their respective `Art/` subtree. This keeps 2D and 3D animation assets cleanly separated and co-located with the art they belong to.

**`Data/ScriptableObjects/`**
Used for all ScriptableObject assets: item databases, enemy stats, audio configurations, game settings. Keep gameplay data out of `Resources/` unless it needs to be loaded by name at runtime.

**`Settings/`**
Render pipeline assets live here. For URP: `UniversalRenderPipelineAsset` and renderer data files. For HDRP: the HDRP Global Settings asset.

**`Resources/`**
Unity loads everything in this folder into the build regardless of whether it is referenced. Use sparingly. Config and Localization files are appropriate here. Do not put large art assets here.

**`Tests/`**
Matches Unity Test Runner's default folder name. Include Assembly Definition files for both EditMode and PlayMode test assemblies.

**`Editor/`**
Unity magic folder — scripts here are excluded from runtime builds automatically. All custom editor scripts, inspectors, and tools go here.

**`Plugins/`**
Third-party SDKs and native plugins. Do not modify files in this folder directly.

---

## Naming Conventions

### Scripts

| Type | Convention | Examples |
|---|---|---|
| Classes / Components | PascalCase, type suffix | `PlayerController.cs`, `EnemyAI.cs`, `MainMenuUI.cs` |
| Interfaces | Prefix with `I` | `IInteractable.cs`, `IDamageable.cs` |
| Abstract base classes | Prefix with `Base` | `BaseCharacter.cs`, `BaseWeapon.cs` |
| ScriptableObject definitions | Suffix with `SO` | `ItemDataSO.cs`, `EnemyStatsSO.cs` |
| Manager singletons | Suffix with `Manager` | `AudioManager.cs`, `GameManager.cs` |
| Editor scripts | Prefix with `Editor_` | `Editor_LevelBuilder.cs`, `Editor_CustomInspector.cs` |

---

### Art Assets — 2D

| Type | Convention | Examples |
|---|---|---|
| Character sprites | `CharacterName_Action` | `Player_Idle.png`, `Enemy_WalkCycle.png` |
| Environment sprites | `Context_Description` | `Background_Forest.png`, `Platform_Stone.png` |
| Textures | `Tex_Description` | `Tex_Wood.jpg`, `Tex_PlayerDiffuse.png` |
| UI elements | `UI_Description` | `UI_HealthBar.png`, `UI_ButtonPlay.png` |

---

### Art Assets — 3D

| Type | Convention | Examples |
|---|---|---|
| Models | `Model_Type_Variety_##` | `Model_Tree_Oak_01.fbx`, `Model_Rock_Granite_02.fbx` |
| Character models | `Model_CharacterName` | `Model_Player.fbx`, `Model_Enemy_Goblin.fbx` |
| Textures | `Tex_Type_Variety_Detail` | `Tex_Tree_Oak_Bark.png`, `Tex_Rock_Granite.png` |
| PBR maps | `Tex_Name_MapType` | `Tex_Player_Albedo.png`, `Tex_Player_Normal.png`, `Tex_Player_Metallic.png` |

---

### Animations

| Type | Convention | Examples |
|---|---|---|
| Animation clips | `CharacterName_Action` | `Player_Run.anim`, `Enemy_Attack.anim` |
| Animator controllers | `CharacterName_Controller` | `Player_Controller.controller` |
| Override controllers | `CharacterName_Override` | `Enemy_Goblin_Override.overrideController` |
| Variety animations | `Type_Variety_Action` | `Anim_Tree_Oak_Shake.anim`, `Anim_Tree_Palm_Sway.anim` |

---

### Audio

| Type | Convention | Examples |
|---|---|---|
| Sound effects | `SFX_Description` | `SFX_Footstep.wav`, `SFX_SwordSwing.mp3` |
| Music / BGM | `BGM_Description` | `BGM_MainTheme.mp3`, `BGM_BattleTheme.ogg` |
| Ambient loops | `AMB_Description` | `AMB_Forest.wav`, `AMB_CaveWind.mp3` |

---

### Other Asset Types

| Type | Convention | Examples |
|---|---|---|
| Prefabs | `Prefab_Description` | `Prefab_Player.prefab`, `Prefab_HealthPack.prefab` |
| Materials | `Mat_Description` | `Mat_Player.mat`, `Mat_Wood.mat` |
| Shaders | `Shader_Description` | `Shader_Water.shader`, `Shader_CelShading.shader` |
| ScriptableObject assets | `SO_Type_Name` | `SO_Item_HealthPotion.asset`, `SO_Enemy_Goblin.asset` |
| Config assets | `Config_Description` | `Config_GameSettings.asset`, `Config_AudioLevels.asset` |
| Scenes | PascalCase, descriptive | `MainMenu.unity`, `Level1.unity`, `BossFight.unity` |
| Localization files | `Localization_LanguageCode` | `Localization_en.json`, `Localization_fr.json` |
| Fonts | `FontName_Style` | `Roboto_Regular.ttf`, `Roboto_Bold.ttf` |
| VFX prefabs | `VFX_Description` | `VFX_Explosion.prefab`, `VFX_HealBurst.prefab` |

---

*Liminal Arcane — Internal Documentation — v1.0*
