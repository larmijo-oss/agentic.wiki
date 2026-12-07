# Grade: 96.88
- I assume you have done the baseline check experiment. It's not included in the submitted HW.
- Experiment 7 explanation does not mention failure of deanaphorization.

# Experiment 1

## Question Sent 

### “How do the riverfolk cope with feeling lonely during the heavy rain season?”

## Response 

### data: {"choices":[{"delta":{"content":"When the long rains settle"}}],"model":"google/gemini-2.5-flash-lite"}

data: {"choices":[{"delta":{"content":" in and travel stops, our highland villages keep their spirits up by passing lantern lights hand to hand along the adjoining balconies and sharing spiced betel-nut tea."}}],"model":"google/gemini-2.5-flash-lite"}

## How does this illustrate semantic recall beyond history?

### This illustrates semantic recall beyond history because it is retrieving information from older conversations to give in answer. In the baseline experiment it didn't know how to answer since it had no previous knowledge of Khlongwangi but in this instance, it took information from previous answers in order to give a most accurate answer. 

# Experiment 2

## Question Asked 

### “What are the spice taxes at the central dock?”

## Response 

### data: {"choices":[{"delta":{"content":"Merchants at the central dock pay three bronze coins per crate of nutmeg and five for cardamom in spice taxes."}}],"model":"google/gemini-2.5-flash-lite"}

## what does it illustrates about cosine-distance ordered selection among candidates, within a context budget.

### Even though there were multiple conversations about spices and merchants and the docks in memory, it used cosine-distance ordered selection to select the topics with the greatest semantic similarity. It's ordering candidates based on cosine-distance and whatever candidates distance is closest to question is most relevant. It did this within a context budget since earlier I set MAX_RECALL_TURNS and MAX_FALLBACK_TURNS to 10. 

# Experiment 3

## Question Asked 

### “When the rains feel endless and travel stops, what do our highland villages do to keep their spirits up? And has the pontoon bridge opened yet?”

## Response

### data: {"choices":[{"delta":{"content":"When the long rains settle in and travel stops, our highland villages keep their spirits up by passing lantern lights hand to hand along the adjoining balconies and sharing spiced betel-nut tea. Ferryman Anloh announced it at the dock this morning: the new"}}],"model":"google/gemini-2.5-flash-lite"}

data: {"choices":[{"delta":{"content":" pontoon bridge opens the day after the Mango Moon, foot traffic only until the cables are tensioned."}}],"model":"google/gemini-2.5-flash-lite"}

## How it illustrates one fact (“pontoon bridge opening”) reached the model from recent history, while the other must be retrieved from long-term memory.

### For this question the LLM had to retrieve an answer from long-term memory and recent history and then combine them. When answering about lantern and tea tradition, this is in turn 1, which is outside the recent window but because recall block embeds the question and searches older turns it is able to retrieve it which is long-term memory. For the pontoon question it is in the 10 most recent turns and the LLM is able to retrieve from recent history. 

# Experiment 4

## Question asked 

### “What remedy do weavers in the village of Kiri use for sore wrists after long shifts?”

## Response 

### data: {"choices":[{"delta":{"content":"The weavers of Kiri"}}],"model":"google/gemini-2.5-flash-lite"}

data: {"choices":[{"delta":{"content":" soothe sore wrists after long shifts with warm lemongrass poultices."}}],"model":"google/gemini-2.5-flash-lite"}

## How it Illustrates hybrid fusion with a consensus target and two traps — each trap tops exactly one of the two legs.

### There were two traps given that would top the two legs, one was a keyword trap with the which is a turn that includes Kiri and wrists but about potters not weavers. And then second trap which is the vector trap where a turn is semantically close but wrong village. Hyprid fusion adds a score for each leg and while the two traps score high on one leg, they score lower on the other, and what ends up being the correct answer scores high on both so is chosen. 

# Experiment 5

## Question asked

### “Which stall in the lower market was assigned to Saree under permit PMT-88A?”

## Response 

### data: {"choices":[{"delta":{"content":"Saree was assigned Stall 14 in the lower market, along the lotus canal, under permit PMT-88A."}}],"model":"google/gemini-2.5-flash-lite"}

## How it illustrates the keyword leg carry recall.

### Since I turned off the embedder, the LLM can't search by meaning anymore so now it can only keyword match. The LLM can't vector search. This works since the question contains very specific not commonly used words that appear in only one turn. This is why the correct answer is able to get recalled. 

# Experiment 6

## Question asked

### “How often do the royal watchmen change shift?”

## Response 

### data: {"choices":[{"delta":{"content":"The royal watchmen rotate"}}],"model":"google/gemini-2.5-flash-lite"}

data: {"choices":[{"delta":{"content":" every four hours at the high stone bridges."}}],"model":"google/gemini-2.5-flash-lite"}

## What it illustrates about keyword leg prevails 

### Since the embedder is still off the LLM has to use keyword search again. This time it is with a more ordinary word and there really is only one keyword, royal watchman for the LLM to match with. Even with only one keyword, the LLM was still able to get the right answer. 

# Experiment 7

## Questions Asked 

### “What’s the story with the customs house?”

## Response 

### data: {"choices":[{"delta":{"content":"A"}}],"model":"google/gemini-2.5-flash-lite"}

data: {"choices":[{"delta":{"content":" royal herald posted the festival procession order on the customs house door. The customs house extended its hours for festival-week cargo; lines form before the doors open. For the harbor ledger: the customs house at the tidal gate stamps every cargo manifest before anything"}}],"model":"google/gemini-2.5-flash-lite"}

data: {"choices":[{"delta":{"content":" may leave the harbor. The festival committee settled the procession route: along the main canal, past the customs house, ending at the palace landing. The durian vendor is banned within fifty paces of the customs house; the clerk's ruling stands"}}],"model":"google/gemini-2.5-flash-lite"}

## What it illustrates about the keyword index also reads the deanaphorized summaries. (If the probe comes back empty, check: SELECT summary FROM turns WHERE turnID = 11;).

### The keyword search is able to find the correct turn because when it searches through the summaries, the summary of the turn contains the keyword that the question needs. These summaries happen when a turn is ingested and then the system creates a deanaphorized summary. 
