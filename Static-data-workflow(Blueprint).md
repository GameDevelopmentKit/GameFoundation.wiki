# Introduction

- Every games need data that are configurable or shared static data between client & server. We called it "Blueprint"
- Blueprints can be changed at any time without rebuilding the whole game/system
- Supports many data types, highly extendable
- We have a continuous working process that works for blueprint editors, and programmers.

# Workflow

![image](https://user-images.githubusercontent.com/16059810/191197148-a1447c55-011f-444f-996a-8f292f8ba730.png)

1. Game designer, or blueprint editor will edit the blueprint files which is in CSV format. For example: Google Sheets

![image](https://user-images.githubusercontent.com/16059810/191197329-11242e35-ea19-468b-8438-4d28e463ec62.png)

Blueprints have to be registered in build configuration file as well ![image](https://user-images.githubusercontent.com/16059810/191198413-29707bd7-916c-4515-9d78-7f0edb8d5027.png)

2. Editor will notify developers about these changes, dev (or editors themself) will trigger the **Sync** job to export the blueprint files into separated CSV and push it to GitHub

![image](https://user-images.githubusercontent.com/16059810/191198755-d2a88d7d-da8c-4cc2-9509-1e3085e8d54b.png)

3. A PR will be created automatically with new changes. Tests are required to be passed as well

![image](https://user-images.githubusercontent.com/16059810/191198931-dd7b69d5-187b-47eb-9b3b-790d2d2252bf.png)

4. Review and merge the changes

![image](https://user-images.githubusercontent.com/16059810/191199129-11cc6025-8b25-456a-84a8-2c18d573933f.png)

5. A job will be triggered to build the blueprints and notify the game server

6. New blueprints are now ready to use

# Usage
## Naming
- Class that represents for whole blueprint sheet: [Blueprint_Name]Blueprint
- Class that represents each record in that sheet: [Blueprint_Name]BlueprintRecord
## Create blueprint
1. With row-based header fields
 * Create a class inherited from `GenericBlueprintReaderByRow<TKey, TValue>`
    * TKey is type of header key
    * TValue is type of value
 * Add attribute `[CsvHeaderKey("key")]` to mark the Header Key 
 * Add attribute `[BlueprintReader("dataPath", isLoadFromResource, blueprintScope)]` to store basic information of a blueprint

2. With column-based header fields
 * Create a class inherited from `GenericBlueprintReaderByCol`
 * Add attribute `[BlueprintReader("dataPath", isLoadFromResource, blueprintScope)]` to store basic information of a blueprint
## Examples:

* Create an ability blueprint with row-based header fields

```cs
    [CsvHeaderKey("Id")]
    [BlueprintReader("Ability")]
    public class AbilityBlueprint : GenericBlueprintReaderByRow<string, AbilityRecord>{}
```

* Ability Record model
```cs
    public class AbilityRecord
    {
        public string                                Id                { get; set; }
        public string                                Name              { get; set; }
        public string                                Description       { get; set; }
        public EntityType                            OwnerType         { get; set; }
        public AbilityType                           Type              { get; set; }
        public Element                               Element           { get; set; }
        public string                                Icon              { get; set; }
        public int                                   Cooldown          { get; set; }
        public int                                   PenaltyTime       { get; set; }
        public int                                   CastRange         { get; set; }
        public Tuple<AoEType, int, int>              AoE               { get; set; }
        public List<TargetType>                      Target            { get; set; }
        public AbilityEffectType                     EffectCategory    { get; set; }
        public string                                AbilityTimeline   { get; set; }
        public BlueprintByRow<string, AbilityEffect> AbilityEffectPool { get; set; }
    }
```

* Create a MiscParam blueprint with column-based header fields
```cs
    [BlueprintReader("MiscParam")]
    public class MiscParamBlueprint : GenericBlueprintReaderByCol
    {
        /// <summary>
        /// Time in seconds
        /// </summary>
        public int ApprovalTimeout { get; set; }

        public int MatchingTimeout      { get; set; }
        public int MatchMakingLimitTime { get; set; }

        /// <summary>
        /// battle time config
        /// </summary>
        public int BattleInitStateTimeoutInSeconds { get; set; }

        public int BattleEcsMessageRetryTimeInMilliseconds         { get; set; }
        public int BattleLoopDelayInMilliseconds                   { get; set; }
        public int BattlePenaltyDurationInSeconds                  { get; set; }
        
        public string  ElementUri         { get; set; }
        public string  RaceUri            { get; set; }

        public Vector3 DamageTextOffset   { get; set; }
        public float   DamageTextLifetime { get; set; }

        public int             AmountOfDeckSlot              { get; set; }
        public string          GettingStartedLink            { get; set; }
        public string          MediumLink                    { get; set; }
        public string          TelegramLink                  { get; set; }
        public string          DiscordLink                   { get; set; }
        public string          YoutubeLink                   { get; set; }
        public string          TwitterLink                   { get; set; }
        public string          MechaNoName                   { get; set; }
        public List<MechaStat> BattleConfirmStat             { get; set; }
        public string          BattleConfirmNoTargetMessage  { get; set; }
        public string          BattleConfirmNoAbilityMessage { get; set; }

        public Dictionary<PilotRarity, int>                     PilotRarityToSpecialQuestPoint   { get; set; }
        public int                                              MinPointToUnlockSpecial          { get; set; }
        public int                                              SpecialQuestSlotAmount           { get; set; }
        public long                                             SpecialQuestSlotStartInterval    { get; set; }
        public long                                             SpecialQuestSlotIntervalDuration { get; set; }
        public Vector2                                          WindowScreenResolution           { get; set; }
        public string                                           WikiLink                         { get; set; }
        public int                                              DefaultPilotId                   { get; set; }
        public int                                              MaxBattleDeckSlot                { get; set; }
        public int                                              MaxBattleDeck                    { get; set; }
        public int                                              MechaPlaceholderId               { get; set; }
        public Dictionary<WebService.Inventory.Element, string> ElementToColor                   { get; set; }
        public Dictionary<PilotRarity, string>                  PilotRarityToColor               { get; set; }
    }
```



