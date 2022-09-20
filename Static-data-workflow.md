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
 * Create a class inherited from GenericBlueprintReaderByRow<TKey, TValue>

for example:

![BlueprintNaming](https://user-images.githubusercontent.com/88423816/133567015-caffb73e-a6e9-4d54-9410-b542c2cae668.png)
