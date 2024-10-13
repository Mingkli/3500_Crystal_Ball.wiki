# Game Rules Explanation
## Story background
Four adventurers enter a mysterious ruin in search of a legendary artifact. Each holds a part of the clue and must work together or betray to find the artifact and decide its fate. Artifacts possess great power but also come with great risks. Time is running out, and after three rounds of interactions, the plot will directly lead to a fixed ending.
## Operations
1. Number of players: **4**
1. Round: **3 rounds**
1. Interactions:
   1. **Tell the Truth:** Share true information with another player
   1. **Tell the Lie:** Share fake information with another player
   1. **Being Silent:** Restrict a player's action in the next round, and prevent them from having any interaction.

## Interacting progress
1. Initial Preparation:
   1. Each player is assigned a role (explorer Leon, archaeologist Leah, treasure hunter Ivan, mysterious priest Sofia). The game host informs the players of the role settings and personal clues before the game starts.
   1. Each character holds different clues. The player's goal is to obtain enough information through interaction during the game, unlock the secret passage where the artifact is located, and determine its fate.
1. Round interaction:
   1. Each player can choose to interact with any other player once at the beginning of each round. The action can be to tell the truth, lie, or remain silent.
   1. The silent player cannot take any actions in the next round and cannot affect other characters.
1. Predictive interaction methods:
   1. Due to technical limitations, players can only interact according to the interaction methods set by the system in each round. Each round will have a preset interaction option, telling players in advance about the interactive objects and methods of each round. If conditions permit, future versions will provide more choices in each round of interaction.
1. Information confidentiality:
   1. During each round, players will not know what actions others have chosen. Each player's choice will be kept secret, and only until the last moment of the game will all players' decisions affect the final outcome.

## Ending Trigger
In the **current version**, the game's outcome leads to a **fixed single ending** because the interactions for each round are pre-determined. Although the actions of all players will affect the progress of the plot, the final outcome is preset and cannot be changed through free interaction. _The fixed ending is consistent with the story background, and players can still experience the climax of the plot and the final choice of fate._

However, in future versions, players will be free to choose different modes of operation (tell the truth, lie, or remain silent) in each round of interaction and influence the direction of the story through their choices. At that time, the game will trigger **four possible endings** based on different player behaviours:
1. **Real-world ending**: All players tell enough truth, cooperate to solve all the puzzles and finally seal the artifact.
1. **Happy Ending**: Most of the players told the truth, and no one was silent and decided to jointly manage the artifact.
1. **Bad Ending**: Repeated lies, lack of trust between players, secret passage collapsed, artifact out of control.
1. **Normal Ending**: Some players are silenced or distrusted, and truths and lies are mixed, causing everyone to leave independently.

The current version limits free choice, but future versions will give more freedom, and players will have the opportunity to influence the final direction of the story based on their strategies and choices.


# Prototype Evaluation Report (from user testing)
To continuously iterate the prototype, our team conducts user testing based on the previous prototype, prototype 1. Based on the feedback, our prototype 2 has iterations in four different aspects. The gathering data and outcomes are shown in the following:
### Method: Think Aloud
### Number of Participants: 5

## Objective:
The main objectives of this user testing were to:
* Identify pain points or areas of confusion during user interaction.
* Gather real-time user feedback on their thought process while interacting with the prototype.
* Suggest areas for improvement based on user observations and feedback.


## Key Findings:
### Display mode: 
* The hologram is ineffective for the user's instruction, they suggested using the screen to easily and effectively show more instructions to users 
  * The word is too small to see in the hologram area.
  * The space is too small to contain a lot of information.
  * Need to be displayed in a dark environment otherwise, they cannot see anything

### Interaction:
* Distance sensors cause interactive distribution, they suggested offering a simple and direct motion, such as using the button.
  * It is hard to recognise which user they will interact with if users are too close.
  * Using Wi-Fi and Bluetooth to get accurate instructions and location for specific users.

### Narrative Progression: 
* Text-only narration made the storyline feel static, making it difficult for them to immerse themselves in the plot. They suggested adding sound effects or visual scenes to enhance the sense of progression and improve the immersive experience.

### Delayed Feedback for Silent Interactions:
* Participants mentioned that when they used silence as a form of interaction, they didn't want the other player to immediately know that the interaction had occurred. They suggested delaying the effect of this interaction to the next round to prevent the other player from instantly realising the feedback caused by their silence.

### Positive Reaction to Glowing Visual Feedback:
* The participants specifically mentioned that they liked the visual feedback provided by the glowing crystal ball after an interaction. This element enhanced their experience and added a sense of satisfaction to the interaction process.

## Actionable Insights and Next Steps:
* **Display mode:** For the second iteration, we remove the hologram and display the text instructions on a screen placed inside a crystal ball to make the information visible.
* **Interaction and Device:** We will use Wi-Fi and Bluetooth sensors to provide specific instructions to users when they are interacting, effectively reducing misleading information and increasing better interaction experience. In addition, a button operation should be added before an interaction to divide the three actions they want to apply.
* **Enhancing Immersion with Visual Elements:** We will design appropriate scenes for the narrative and display them via a computer or projector to create a more immersive experience for users, addressing the feedback regarding the lack of dynamism in text-only storytelling.
* **Delaying the Effect of Silent Interactions:** We will modify the game logic so that interactions involving silence will take effect in the next round, preventing immediate feedback and improving interaction flow, as suggested.

# Prototype 2
### Material Preparation
![material iteration](https://github.com/user-attachments/assets/22bde0a4-d1cc-492f-9c34-2c6c9281cbed)


