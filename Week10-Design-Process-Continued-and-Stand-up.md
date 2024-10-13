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
   1. Each player is assigned a role (explorer Leon, archaeologist Lia, treasure hunter Ivan, mysterious priest Sophia). The game host informs the players of the role settings and personal clues before the game starts.
   1. Each character holds different clues. The player's goal is to obtain enough information through interaction during the game, unlock the secret passage where the artifact is located, and determine its fate.
1. Round interaction:
   1. Each player can choose to interact with any other player once at the beginning of each round. The action can be to tell the truth, lie, or remain silent.
   1. The silent player cannot take any actions in the next round and cannot affect other characters.
1. Predictive interaction methods:
   1. Due to technical limitations, players can only interact according to the interaction methods set by the system in each round. Each round will have a preset interaction option, telling players in advance about the interactive objects and methods of each round. If conditions permit, future versions will provide more choices in each round of interaction.
1. Information confidentiality:
   1. During each round, players will not know what actions others have chosen. Each player's choice will be kept secret, and only until the last moment of the game will all players' decisions affect the final outcome.

## Ending Trigger
In the **current version**, the game's outcome leads to a fixed single ending because the interactions for each round are pre-determined. Although the actions of all players will affect the progress of the plot, the final outcome is preset and cannot be changed through free interaction. _The fixed ending is consistent with the story background, and players can still experience the climax of the plot and the final choice of fate._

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

# Script
## Background:
Four adventurers enter a mysterious ruin in search of the legendary artifact. The ruin is collapsing, and each person holds part of the clues necessary to uncover the artifact's location. They must either collaborate or betray each other to unlock the artifact’s power and decide its fate. The artifact holds great power, but also great risk. After three rounds of interaction, the story will lead to a fixed ending.
 
## Character Setup and Clues:
### Character A: Leon (Explorer)
* Motivation: Leon wants to use the artifact to change the past and save his teammates who died on a previous adventure.
* Clue: A fragment of the map showing the hidden passage entrance, but he needs help decoding the runes to find it.
### Character B: Lia (Archeologist)
* Motivation: Lia seeks to unlock the secrets of the artifact and use it for scientific research and personal advancement.
* Clue: Partial decoding of the runes, with knowledge on how to open the passage.
### Character C: Ivan (Treasure Hunter)
* Motivation: Ivan plans to find the artifact and sell it on the black market for a huge fortune.
* Clue: He holds the lock code that controls the mechanisms within the ruins and can open the passage early.
### Character D: Sophia (Mystical Priestess)
* Motivation: Sophia believes the artifact is too dangerous and must be destroyed before it falls into anyone’s hands.
* Clue: An ancient spell to destroy the artifact, which she knows how to use.

***
 
### Round 1: Initial Exploration and Information Sharing
**Scenario:**
The four adventurers meet in the ruins’ hall, where the walls are covered with ancient runes. Each person holds part of the clue to finding the artifact’s location, but none of them fully trust each other. They must share some information to uncover the secret passage entrance.

> **Character A (Leon) interacts with Character D (Sophia):**
> * Leon decides to tell Sophia the truth about his map and asks for her help decoding the runes.
> 
> **Dialogue:**
> * "Sophia, I have the map showing the passage location. I need you to interpret the runes to find the entrance."
 
> **Character B (Lia) interacts with Character C (Ivan):**
> * Lia chooses to lie to Ivan, claiming she has fully decoded the runes to get his help unlocking the passage.
> 
> **Dialogue:**
> * "Ivan, I’ve decoded all the runes and know the passage location. Will you help me with your lock code?"
 
> **Character C (Ivan) interacts with Character D (Sophia):**
> * Ivan decides to tell Sophia the truth about his lock code but hides his plan to take the artifact for himself
> 
> **Dialogue:**
> * "Sophia, I have the lock code to open the passage. If we work together, we can reach the artifact faster."
 
> **Character D (Sophia) interacts with Character B (Lia):**
> * Sophia distrusts Lia and decides to silence her to stop her from misleading the others.
> 
> **Action:**
> * "Silence Lia."

***

### Round 2: The Breakdown of Trust
**Scenario:**
The ruins begin to tremble as the adventurers get closer to the passage entrance. Trust between them is quickly falling apart as they prepare to betray one another for control over the artifact. Lia has been silenced and cannot participate in this round.
 
> **Character A (Leon) interacts with Character B (Lia):**
> * Leon lies to Lia, pretending to have already found the entrance to the passage in an effort to get more information from her, but Lia cannot respond because she is silenced.
> 
> **Dialogue:**
> * "Lia, I’ve found the passage entrance. We can enter together, but I still need you to decode the runes."
 
> **Character B (Lia):**
> * Lia is silenced and cannot interact in this round. She must observe the actions of others without being able to act.
 
> **Character C (Ivan) interacts with Character A (Leon):**
> * Ivan silences Leon, suspecting that Leon’s goals might conflict with his own.
> 
> **Action:**
> * "Silence Leon."
 
> **Character D (Sophia) interacts with Character C (Ivan):**
> * Sophia lies to Ivan, claiming the artifact is cursed to deter him from pursuing it.
> 
> **Dialogue:**
> * "If you touch the artifact, it will curse you with endless suffering."

***
### Round 3: Betrayal and Fate’s Decision
**Scenario:**
The adventurers reach the entrance to the temple where the artifact lies. Each must decide whether to cooperate or betray the others, and these choices will shape their fate. Leon is silenced this round, and Lia has regained her voice after being silenced in the previous round.
 
> **Character A (Leon):**
> * Leon is silenced by Ivan and cannot interact or act during this round. He can only observe the actions of others.
 
> **Character B (Lia) interacts with Character A (Leon):**
> * Lia tells Leon a lie, claiming she can safely activate the artifact to convince him to help her. Leon cannot respond as he is silenced.
> 
> **Dialogue:**
> * "Don’t worry, Leon. I’ve fully decoded the runes. We can activate the artifact safely."
 
> **Character C (Ivan) interacts with Character B (Lia):**
> * Ivan silences Lia once again, preventing her from interfering with his plan to take the artifact.
> 
> **Action:**
> * "Silence Lia."
 
> **Character D (Sophia) interacts with Character C (Ivan):**
> * Sophia tells Ivan the truth about the artifact’s destructive power and urges him to destroy it.
> 
> **Dialogue:**
> * "Ivan, if you keep chasing the artifact, we’ll all face disaster. We must destroy it."

***
### _Fixed Ending: Artifact’s Destruction and Ruins Collapse_

**Leon’s Perspective:**
Leon watches as Ivan activates the mechanism and finds the artifact. But, as Sophia predicted, touching the artifact causes the ruins to collapse. Leon abandons his desire to use the artifact and escapes with Sophia.
 
**Lia’s Perspective:**
Lia is silenced once again in the final moments and is unable to issue any commands. Trapped in the collapsing ruins, she perishes under the rubble.
 
**Ivan’s Perspective:**
Ivan touches the artifact, but its power spirals out of control. The ruins collapse, and he is crushed by the collapsing temple, his greed leading to his death.
 
**Sophia’s Perspective:**
Sophia successfully destroys the artifact, preventing a greater catastrophe. She and Leon escape the ruins, but the victory comes at a great cost as the artifact’s power and secrets are lost forever.

# Scence
![Round 1_merged-1](https://github.com/user-attachments/assets/feff824e-c35c-4ea8-b1f7-20a1a056466d)
![Round 1_merged-2](https://github.com/user-attachments/assets/0ac8ad48-ed9c-44fb-9a85-0c3999145223)
![Round 1_merged-3](https://github.com/user-attachments/assets/b96af242-1e32-40c4-b642-97f679cde8ad)
