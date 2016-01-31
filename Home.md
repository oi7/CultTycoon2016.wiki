http://ludumdare.com/compo/2015/04/17/how-to-set-up-unity3d-for-a-pixel-art-game/

Steven Xia - AUDIO-
Email: ssrrxia@gmail.com

Jordan Pailthorpe - Game Designer/Writer-
Email: jordanpailthorpe@gmail.com

Poseidon Ho -coder
Email: oi7@mit.edu

Michael Suen -art-
Email: msuen89@gmail.com

Stephen Suen -coder-
Email: s2tephen@gmail.com

# Game Design Information
**Cult Tycoon 2016 **
Cult Tycoon 2016 is a cross country cult building game. Name your cult, pick your callsign, and attract 25,000 followers in 10 weeks. Travel to the most exciting cities in the USA (and CANADA!) to convert the masses to your cause by holding rallies and fundraising. Like any good manipulative leader, tell your followers what they want to hear by selecting the correct talking points in your speech. It’s time to make this country great again. 

Table of Contents

Cult Tycoon 2016
Game Goal
Game Start/Cult Creator:
Cities:
Fundraising:
Fundraise 1
Fundraise 2
Fundraise 3
Fundraise 4
Fundraise 5
Fundraise 6
Fundraise 7
Fundraise 8
Fundraise 9
Fundraise 10
Rally:
Speech Outline
City Description and Speeches:
City Description and Speeches:
Bangor (Maine)
Stowe (Vermont)
Scranton (PA)
Cambridge (MA)
Pawtucket (RI)
Atlantic City (NJ)
Washington, DC
Huntington (WV)
Bowling Green (KY)
Nashville (TN)
Denver (CO)
Tuscaloosa (AL)
Miami (FL)
Mobile (AL)
Austin (TX)
Roswell (NM)
Canada (Canada)
Las Vegas (NV)
Salt Lake City (UT)
San Francisco (CA)
Portland (OR)
MUSIC/SOUND (Lo-fi 8bit) LIST
ART/ANIMATION LIST
CUSTOMIZATIONS (unlock at follower milestones)

Game Goal
Get 20,000 followers in 10 weeks [1 week per location]
Travel city to city trying to increase followership
At end of game you get end results

Game Start/Cult Creator:
At the start of the game, the player will be tasked with creating a cult name, a follower nickname, and a cult slogan. These user generated items will be fed into the rest of the game, and help shape the player’s experience of the game. These are as follows: 

Cult name: this is a user generated variable standing for the name for your cult (The cult of blank).  This name is always proceeded with “the cult of” so the user should finish this sentence when they create their name. Throughout the doc, [Cname] will load the players custom cult name. For example, “the cult of [donald trump]”. “the cult of [tiny dancers]”, etc.

Follower nick-name: This is a user generated variable that refers to what your cultists refer to themselves as. It is a one word plural pronoun. Through the doc, [nickname] will load the player’s custom nickname for cultists. For example,  [scientologists] , [nudists], [hufflepuffs]. etc. 

Cult Slogan: This is a user generated variable that refers to your cult’s slogan. This is one word- one sentence exclamation. Through the doc, [slogan] will load the player’s custom slogan. For example, “[Justice!]” , “[Ziek Zion!]” , [may the force be with you!]. 

Cities:
The player’s goal is to travel to as many cities as they can and gain 25,000 followers before time runs out. To travel between cities the player uses time and money, depending on the distance traveled. 

When the player clicks on the city, a GUI box will popup. In that box the city name will appear alongside a one sentence city description that also attempts to be funny (attempts is the key word here!) as well as the amount of money the player will spend to travel there and how many weeks it will take before they arrive. The player will then choose to either travel to the city, or close out this box and choose another city. 

Once the player is in a city, they will have to choose one of two options before moving on: Rally (which allows players to play a small speech construction minigame that will award them followers) or Fundraise (which allows a player the chance to gain a certain amount of money + a narrative snippet fleshing out the world). 

Fundraising:
when a player decides to fundraise, they will randomly roll a dice on the backend which will determine how much money they raised. This number will be accompanied by a randomly selected text snippet that gives random background on what happened. 

Fundraise 1 
Fundraise 2
Fundraise 3 
Fundraise 4
Fundraise 5
Fundraise 6
Fundraise 7 
Fundraise 8
Fundraise 9
Fundraise 10

Rally:
The main game loop for the player is to travel to cities and rally there in order to gain more followers. After clicking Rally, the player is taken to a planning option where they can choose to amplify their rally by spending money. There are two choices: Big Rally or Super Rally. Each option will be a modifier for the number of followers you attract if you succeed. These are optional and are not required to Rally. 

The player then proceeds through a speech minigame which consists of selecting 1 of two choices to fill in the blank (mad libs style) during the speech. There will always be 4 “rounds” of choice selecting in each speech. The prompts for each section will be the same in each city, but the choices will be different and contextual on the city itself. 

 Each option in a round will be assigned a designed point score from 0-2.  The goal of the player is to figure out which option is the higher scoring option depending upon the city they are in. They do this by reading the description of the city and matching what they think the people want to hear to the specific option the relates. Many of these will be deceiving, and therefore the player should pay attention to the audio feedback (whether their choice was liked or disliked) to determine their next choice. 

At the end of the speech, the game will calculate their score and tell the player how many new followers they received along with a small sentence explaining what happened. These are also distinct to the cities themselves. 

 A player can receive a score of 0 - 6 depending on their choices. The score breakdown is as follows: 

0 - 2: Rally fail. No new followers.
3 - 5: Rally success. A decent amount of new followers.
6+: Rally great success. A large amount of new followers. 

Speech Outline
Each speech follows the same order of operations with slight differences in the flavor text/options depending on the city. This speech outline follows the “Monroe Motivated Sequence,”  a typical speech outline rooted in psychology and named after Alan Monroe who first used and identified this approach.

I have modified this a bit to work within our structure, amending the Attention element to contain only the reference to the player’s cultist’s nickname and adding a closing line that simply contains the player’s cult slogan. The Attention and Closing line will be the exact same line in every city, loading in the nick-name and slogan variable for each play through, while the prompts for each “round” will also be the same for each city. The outline is as follows: 

(Attention) Welcome [nickname], my children! 
(Need)  I know your spiritual happiness depends upon
[Choice 1] 
[Choice 2]
(Satisfaction) I have had a vision. The true way to salvation is
[Choice 1] 
[Choice 2]
(Visualization) Join the [cultname], and together we will 
[Choice 1]
[Choice 2]
(Action) Will you keep living in ignorance, or join my flock in
[Choice 1]
[Choice 2]
(Closing) [slogan]



City Description and Speeches: 
The following section details every city’s:
Name
Description (25 word limit)
Speech
End speech blurbs

City Description and Speeches: 
The following section details every city’s:
Name
Description (25 word limit)
Speech
End speech blurbs
Bangor (Maine)
Description: 
A small New England town that could be a big bang for your new cult. It’s basically Canada
Speech
(Attention) Welcome [nickname] and soon to be [nickname]! 
(Need)  I know your spiritual happiness depends upon
(choice 1) making america great again
(choice 2) comfortable flannel shirts
(Satisfaction) I have had a vision. The true way to salvation is
(choice 1) BUY MORE FLANNEL!
(choice 2) to rename Maine to Canada 2
(Visualization) Join the [cultname], and together we will 
(choice 1) drink the sweet nectar of america
(choice 2) do so much winning!
(Action) Will you stay in your silly community? Or join my flock in
(choice 1)  spreading the gospel of patchworked button shirts
(choice 2)  praying to the based god 
(Closing) [slogan]

Rally Fail
Tough crowd! The people of Bangor love flannel, hate Canada, and love drinking. 
Rally Success 
What a success! You recruited many new members.. #FlannelNation, baby!
Rally Great success
GREAT SUCCESS! They even made you a flannel. It says “cult leader” on the pocket. 

Stowe (Vermont)
Description:
 A local vermont cult claims they “feel the bern.” Help them realize they keep spelling burn wrong. 

Speech
(Attention) Welcome [nickname] and soon to be [nickname]! 
(Need)  I know your spiritual happiness depends upon
(choice 1) 
(choice 2) 
(Satisfaction) I have had a vision. The true way to salvation is
(choice 1) 
(choice 2)
(Visualization) Join the [cultname], and together we will 
(choice 1) 
(choice 2)
(Action) Will you stay in your silly community? Or join my flock in
(choice 1)  
(choice 2)
(Closing) [slogan]

Rally Fail

Rally Success 

Rally Great success

Scranton (PA)
Description:
Scranton WHAT! the electric city! Scranton WHAT the electric city! word!
Speech
(Attention) Welcome [nickname] and soon to be [nickname]! 
(Need)  I know your spiritual happiness depends upon
(choice 1) 
(choice 2) 
(Satisfaction) I have had a vision. The true way to salvation is
(choice 1) 
(choice 2)
(Visualization) Join the [cultname], and together we will 
(choice 1) 
(choice 2)
(Action) Will you stay in your silly community? Or join my flock in
(choice 1)  
(choice 2)
(Closing) [slogan]

Rally Fail

Rally Success 

Rally Great success

Cambridge (MA)
Description:
A local follower tells you that your rally will be “wicked pissa” and then calls you “kid” 

Speech
(Attention) Welcome [nickname] and soon to be [nickname]! 
(Need)  I know your spiritual happiness depends upon
(choice 1) 
(choice 2) 
(Satisfaction) I have had a vision. The true way to salvation is
(choice 1) 
(choice 2)
(Visualization) Join the [cultname], and together we will 
(choice 1) 
(choice 2)
(Action) Will you stay in your silly community? Or join my flock in
(choice 1)  
(choice 2)
(Closing) [slogan]

Rally Fail

Rally Success 

Rally Great success

Pawtucket (RI)
Description:
Who would want to live in a place called “the bucket” in the smallest state of the union?
Speech
(Attention) Welcome [nickname] and soon to be [nickname]! 
(Need)  I know your spiritual happiness depends upon
(choice 1) 
(choice 2) 
(Satisfaction) I have had a vision. The true way to salvation is
(choice 1) 
(choice 2)
(Visualization) Join the [cultname], and together we will 
(choice 1) 
(choice 2)
(Action) Will you stay in your silly community? Or join my flock in
(choice 1)  
(choice 2)
(Closing) [slogan]

Rally Fail

Rally Success 

Rally Great success

Atlantic City (NJ)
Description:
Put your makeup on, fix your hair up pretty, and meet me tonight in Atlantic City.

Speech
(Attention) Welcome [nickname] and soon to be [nickname]! 
(Need)  I know your spiritual happiness depends upon
(choice 1) 
(choice 2) 
(Satisfaction) I have had a vision. The true way to salvation is
(choice 1) 
(choice 2)
(Visualization) Join the [cultname], and together we will 
(choice 1) 
(choice 2)
(Action) Will you stay in your silly community? Or join my flock in
(choice 1)  
(choice 2)
(Closing) [slogan]

Rally Fail

Rally Success 

Rally Great success

Washington, DC
Description:
You see a follower drop his sandwich and whisper under his breath “Thanks Obama”

Speech
(Attention) Welcome [nickname] and soon to be [nickname]! 
(Need)  I know your spiritual happiness depends upon
(choice 1) 
(choice 2) 
(Satisfaction) I have had a vision. The true way to salvation is
(choice 1) 
(choice 2)
(Visualization) Join the [cultname], and together we will 
(choice 1) 
(choice 2)
(Action) Will you stay in your silly community? Or join my flock in
(choice 1)  
(choice 2)
(Closing) [slogan]

Rally Fail

Rally Success 

Rally Great success

Huntington (WV)
Description:
The McElroy brothers, America’s favorite podcasters, are from here. 

Speech
(Attention) Welcome [nickname] and soon to be [nickname]! 
(Need)  I know your spiritual happiness depends upon
(choice 1) 
(choice 2) 
(Satisfaction) I have had a vision. The true way to salvation is
(choice 1) 
(choice 2)
(Visualization) Join the [cultname], and together we will 
(choice 1) 
(choice 2)
(Action) Will you stay in your silly community? Or join my flock in
(choice 1)  
(choice 2)
(Closing) [slogan]

Rally Fail

Rally Success 

Rally Great success

Bowling Green (KY)
Description:
Bowling for soup! Bowling for Columbine! Duckpin bowling! 
Speech
(Attention) Welcome [nickname] and soon to be [nickname]! 
(Need)  I know your spiritual happiness depends upon
(choice 1) 
(choice 2) 
(Satisfaction) I have had a vision. The true way to salvation is
(choice 1) 
(choice 2)
(Visualization) Join the [cultname], and together we will 
(choice 1) 
(choice 2)
(Action) Will you stay in your silly community? Or join my flock in
(choice 1)  
(choice 2)
(Closing) [slogan]

Rally Fail

Rally Success 

Rally Great success

Nashville (TN)
Description:
Be wary of your followers praying the false idol of Elvis's ghost 
Speech
(Attention) Welcome [nickname] and soon to be [nickname]! 
(Need)  I know your spiritual happiness depends upon
(choice 1) 
(choice 2) 
(Satisfaction) I have had a vision. The true way to salvation is
(choice 1) 
(choice 2)
(Visualization) Join the [cultname], and together we will 
(choice 1) 
(choice 2)
(Action) Will you stay in your silly community? Or join my flock in
(choice 1)  
(choice 2)
(Closing) [slogan]

Rally Fail

Rally Success 

Rally Great success
Denver (CO)
Description:
Your assistant suggests you make a pit stop at the dispensary...and then the 7-11.
Speech
(Attention) Welcome [nickname] and soon to be [nickname]! 
(Need)  I know your spiritual happiness depends upon
(choice 1) 
(choice 2) 
(Satisfaction) I have had a vision. The true way to salvation is
(choice 1) 
(choice 2)
(Visualization) Join the [cultname], and together we will 
(choice 1) 
(choice 2)
(Action) Will you stay in your silly community? Or join my flock in
(choice 1)  
(choice 2)
(Closing) [slogan]

Rally Fail

Rally Success 

Rally Great success
Tuscaloosa (AL)
Description:
College football and poetry are all the rage in this weird place. Roll tide!

Speech
(Attention) Welcome [nickname] and soon to be [nickname]! 
(Need)  I know your spiritual happiness depends upon
(choice 1) 
(choice 2) 
(Satisfaction) I have had a vision. The true way to salvation is
(choice 1) 
(choice 2)
(Visualization) Join the [cultname], and together we will 
(choice 1) 
(choice 2)
(Action) Will you stay in your silly community? Or join my flock in
(choice 1)  
(choice 2)
(Closing) [slogan]

Rally Fail

Rally Success 

Rally Great success
Miami (FL)
Description:
You catch wind that Will Smith (aka. Big Willie) might be in the crowd tonight. 

Speech
(Attention) Welcome [nickname] and soon to be [nickname]! 
(Need)  I know your spiritual happiness depends upon
(choice 1) 
(choice 2) 
(Satisfaction) I have had a vision. The true way to salvation is
(choice 1) 
(choice 2)
(Visualization) Join the [cultname], and together we will 
(choice 1) 
(choice 2)
(Action) Will you stay in your silly community? Or join my flock in
(choice 1)  
(choice 2)
(Closing) [slogan]

Rally Fail

Rally Success 

Rally Great success
Mobile (AL)
Description:
Apparently the people here are terrified of leprechauns who live in trees. 
 
Speech
(Attention) Welcome [nickname] and soon to be [nickname]! 
(Need)  I know your spiritual happiness depends upon
(choice 1) 
(choice 2) 
(Satisfaction) I have had a vision. The true way to salvation is
(choice 1) 
(choice 2)
(Visualization) Join the [cultname], and together we will 
(choice 1) 
(choice 2)
(Action) Will you stay in your silly community? Or join my flock in
(choice 1)  
(choice 2)
(Closing) [slogan]

Rally Fail

Rally Success 

Rally Great success
Austin (TX)
Description:
The people here really love guns, bibles, and hip taco shops. 

Speech
(Attention) Welcome [nickname] and soon to be [nickname]! 
(Need)  I know your spiritual happiness depends upon
(choice 1) 
(choice 2) 
(Satisfaction) I have had a vision. The true way to salvation is
(choice 1) 
(choice 2)
(Visualization) Join the [cultname], and together we will 
(choice 1) 
(choice 2)
(Action) Will you stay in your silly community? Or join my flock in
(choice 1)  
(choice 2)
(Closing) [slogan]

Rally Fail

Rally Success 

Rally Great success
Roswell (NM)
Description:
Aliens. I want to believe. 

Speech
(Attention) Welcome [nickname] and soon to be [nickname]! 
(Need)  I know your spiritual happiness depends upon
(choice 1) 
(choice 2) 
(Satisfaction) I have had a vision. The true way to salvation is
(choice 1) 
(choice 2)
(Visualization) Join the [cultname], and together we will 
(choice 1) 
(choice 2)
(Action) Will you stay in your silly community? Or join my flock in
(choice 1)  
(choice 2)
(Closing) [slogan]

Rally Fail

Rally Success 

Rally Great success
Canada (Canada)
Description:
Blame Canada, blame Canada, they're not even a real country anyway

Speech
(Attention) Welcome [nickname] and soon to be [nickname]! 
(Need)  I know your spiritual happiness depends upon
(choice 1) 
(choice 2) 
(Satisfaction) I have had a vision. The true way to salvation is
(choice 1) 
(choice 2)
(Visualization) Join the [cultname], and together we will 
(choice 1) 
(choice 2)
(Action) Will you stay in your silly community? Or join my flock in
(choice 1)  
(choice 2)
(Closing) [slogan]

Rally Fail

Rally Success 

Rally Great success
Las Vegas (NV)
Description:
No better place than the strip for prayin away the debt!

Speech
(Attention) Welcome [nickname] and soon to be [nickname]! 
(Need)  I know your spiritual happiness depends upon
(choice 1) 
(choice 2) 
(Satisfaction) I have had a vision. The true way to salvation is
(choice 1) 
(choice 2)
(Visualization) Join the [cultname], and together we will 
(choice 1) 
(choice 2)
(Action) Will you stay in your silly community? Or join my flock in
(choice 1)  
(choice 2)
(Closing) [slogan]

Rally Fail

Rally Success 

Rally Great success
Salt Lake City (UT)
Description:
Beware of a rival cult who tends to steal away followers from other cult rallies 

Speech
(Attention) Welcome [nickname] and soon to be [nickname]! 
(Need)  I know your spiritual happiness depends upon
(choice 1) 
(choice 2) 
(Satisfaction) I have had a vision. The true way to salvation is
(choice 1) 
(choice 2)
(Visualization) Join the [cultname], and together we will 
(choice 1) 
(choice 2)
(Action) Will you stay in your silly community? Or join my flock in
(choice 1)  
(choice 2)
(Closing) [slogan]

Rally Fail

Rally Success 

Rally Great success
San Francisco 2.0 (CA)
Description:
Everyone here thinks they are changing the world, so they should be easily convertable. 

Speech
(Attention) Welcome [nickname] and soon to be [nickname]! 
(Need)  I know your spiritual happiness depends upon
(choice 1) 
(choice 2) 
(Satisfaction) I have had a vision. The true way to salvation is
(choice 1) 
(choice 2)
(Visualization) Join the [cultname], and together we will 
(choice 1) 
(choice 2)
(Action) Will you stay in your silly community? Or join my flock in
(choice 1)  
(choice 2)
(Closing) [slogan]

Rally Fail

Rally Success 

Rally Great success
Portland (OR)
Description:
The dream of the 90’s is alive here. Nostalgia is your ultimate weapon. 

Speech
(Attention) Welcome [nickname] and soon to be [nickname]! 
(Need)  I know your spiritual happiness depends upon
(choice 1) 
(choice 2) 
(Satisfaction) I have had a vision. The true way to salvation is
(choice 1) 
(choice 2)
(Visualization) Join the [cultname], and together we will 
(choice 1) 
(choice 2)
(Action) Will you stay in your silly community? Or join my flock in
(choice 1)  
(choice 2)
(Closing) [slogan]

Rally Fail

Rally Success 

Rally Great success



MUSIC/SOUND (Lo-fi 8bit) LIST
Big City
Nature/Wilderness
Suburban Town
Special City Sounds: NYC, New Orleans, Houston, Las Vegas, LA
Traveling Loop
Map Music
Giving a Speech
Crowd: Quiet, Angry, Cheering
Cult Leader Talking
Stinger (Good/Bad)
Fundraise (Send Followers out to Get Money)
Rally (Recruit Followers)
Ambience
Stinger (Gain Followers Confirm)
Marketplace (Shopping for Customizations)
Cash Register Sound Effect
Random Event
Stinger (Good/Bad)
Cult Songs
Choir
Gospel
Death Metal
UI Sounds
Button Click

ART/ANIMATION LIST
Title Screen
Map UI
Nodes/Cities
Routes
Traveling Animation
Leader
Follower 1 & 2
City UI
Big City
Suburban Town
Countryside/Wilderness
Activities UI
Fundraising UI
Fundraising Animation
Success or Failure State
Rally UI
Leader
Podium
Speech Bubbles
Crowd Animated
Buy UI
Marketplace
Hand Symbol
Five fingers
Uniform
Default Set
Robe Set
Mime Set
Suit Set
Furry Suit Set
Nudist Set
Logo
Wolf
Pitchfork
Pi
Lantern
Skull
Alien Face
Song Icon
Random Event UI

CUSTOMIZATIONS (unlock at follower milestones)
beginning: name of cult, name of followers, slogan
logo
hand symbol
music

