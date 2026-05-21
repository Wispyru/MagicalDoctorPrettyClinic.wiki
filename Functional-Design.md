# What was the idea?

The idea was to make a match 3 game where you play as a nurse who cures the patients from evil yokai that are terrorizing your patients. You will have to cure the with your trusty giant syringe and along the hospitals best boy Stoffel! 

All the yokai have unique strengths and weaknesses depending on their typing, where red pills will be effective against one yokai they might not be so effective against the next. To beat a yokai you will have to think ahead and plan your moves carefully and keep that combo counter going to deal more damage and be fast enough to beat the evil yokai! Because you do in fact have limited turns and a timer to give you a sense of urgency to show how long the patient has left to be cured before something bad happens to them.

When you manage to beat the yokai you will be able to continue to the next level and if you manage to get 3 stars you will be able to catch the yokai and make use of them against other evil yokai where you can activate your yokai to get a temporay buff against them. The buff will vary to a longer combo counter or to a increase rate of a certain element.


# What we made

We were able to make a nifty 3 match game where you need to plan ahead and keep that combo score high to get the max amount of starts. With a set amount of turns you will be reccomended to think fast and carefully at the same time to get the best out of the game.

Due to how long it took for us to make the match 3 system work, we decided to cut  some features like using the yokai in battle and the type chart system. However we now made a game for moible where you can go through multiple levels and build up your score with the combo counter and keep improving it with how fast you beat the yokai and with the amount of terms left to give it some replayability.

You cannot use the yokai in battle however we you can still get some type of reward for getting 3 stars on a level and see the yokai's you have beaten with a description of what they represent and their name.

# Core Gameplay



# Game Loop

```mermaid
flowchart TD
    A([Player turn starts]) --> B[Player moves icon]
    B --> C{Icons match?}
    C -- No --> D[Icon returns to start]
    D --> E[Move/next turn]
    C -- Yes --> F[Player matches icons]
    F --> G{Combo modifier?}
    G -- Yes --> H[Combo modifier applies]
    G -- No --> I[Calculate points]
    H --> I
    I --> J[POINTS!]
    J --> K[Player animation]
    K --> L([Player turn over])
    L --> M[Calculate illness damage]
    M --> N[Win condition]
    M --> O[Lose condition]
    N --> P{Points req. met?}
    O --> Q{Points req. met?}
    P -- Yes --> R[You win!]
    Q -- No --> S[Illness HP runs out]
    R --> T[Next level unlocked]
    S --> U[Losing animation]
    T --> V[Victory scene]
```

