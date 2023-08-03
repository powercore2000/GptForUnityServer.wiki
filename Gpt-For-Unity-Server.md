# Installation
Download the `GptForUnityServer.zip` and extract the file from the releases page inside of your Unity project's directory. (It should sit next to the Assets and Libary folder). The GptUnityClient can then start the server at runtime and populate it with information dynamically.

Alternatively, you can download the source code zip file and run the `DevServer.csproj` from Visual Studio and connect to it from the Unity Client with the Debug Buttons

# How to use the Gpt For Unity Client
Open up the example GptPlayground scene. The menu has a login page and a playground interface similar to the Chat Gpt Playground. On the login screen, there are two sources of information that must be selected before running an instance.

### Protocol
You must select the protocol the client uses to talk to the server. The options are:
- TCP
- UDP
- HTTP

Note: The Playground UI does not work with the HTTP protocol type. To use HTTP, you need to create UnityWebRequest that talks to the server and develop a custom solution. An example can be found in the `[GptToUnity]HttpUnityClient.assetpackage`.

### Services
| Service Type     | Description |
| ----------- | ----------- |
| AiApi      | Directly call an AI API service's endpoints. WARNING: Only use in production if you know what you're doing! |
| UnityCloud   | Makes calls to custom Unity Cloud Service endpoints you have created.      |
| OobaUi      | Interacts with Oobabooga's Text Generation Web UI on the user's local machine. (Default API Only)       |
| KoboldAi   | Interacts with Kobold AI's API on the user's local machine.        |

Note: To launch the local Ai services automatically, locate their Start.bat files using the search browser bar on the Login screen

### Cloud Service Credentials
If you plan on using a Cloud AI Service, you must supply the proper credentials inside the Scripts/DataManagers folder. If you are using the AiApi service, please fill in the AiApiDataManager script. It is filled with the URL for OpenAI's API by default to give an example. WARNING: Your API key is not securely stored this way. I recommend only using AiApi for testing unless you're using a custom cloud API and using a JWT as an authorization key.

The UnityCloudDataManager.cs is for using Unity Cloud Services, which is a safer method of accessing cloud AIs through custom endpoints you can create using Unity's Gaming Services Dashboard. Please make sure you have completed the following steps before use:
- Have the Unity Cloud Code package installed.
- Have installed the `[GptToUnity]UnityCloudClient.assetpackage`.
- Have added the `UnityCloudManager.cs` placed inside the GptPlayground Scene.

### Logging In
Once you have selected your protocol and service type, and the GptForUnityServer is extracted and in the game's directory, you can begin using the GptForUnity client! Hit the login button, and it should automatically open the GptToUnityServer console and begin activation. Once your input data has been verified (Only For Cloud AI Services), you will be connected and brought to the Playground screen. From here, you can send prompts similarly to the Chat Gpt Playground screen to any AI service of your choice!

### Prompt Construction
The GptForUnityClient has two ways of building its prompts for characters and generic responses. 
| Prompt Construction Type    | Description |
| ----------- | ----------- |
| File      | Load both parameter settings and character info from json files under the settings button       |
| Ui   | Build the characters information and parameter settings from the UI options       |

You can locate the necessary fields to either find the target .json files or fill in the Ui information inside of the settings button on the GptPlayground screen. To load the files found, hit the load buttons next to them. To build a character via the UI options, fill in the prompt segments.

### Find Web
The GptForUnityClient has two ways of building its prompts for characters and generic responses. 
| Prompt Construction Type    | Description |
| ----------- | ----------- |
| File      | Load both parameter settings and character info from json files under the settings button       |
| Ui   | Build the characters information and parameter settings from the UI options       |

