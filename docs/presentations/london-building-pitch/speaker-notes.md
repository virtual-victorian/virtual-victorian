# Virtual Victorian: speaker notes

Tuesday, Nov 3, 1:30 PM, MECC 260. Ten minutes. Ken signals at 8:00 and stops the talk at 10:00.

Biruktayit: slides 1 to 3 and 12. Gabriel: slides 4, 10 and 11. Ralston: slides 5 to 9.

Wherever you see CLICK, click once (or press the right arrow) to bring in the next part of the slide. Left arrow goes back. F is full screen and H hides the control bar.

## Words used here

- **ArcGIS**: Online mapping software. Trinity hosts the historian's map there.
- **StoryMap**: A web page built from that map.
- **Blender**: A free program for making 3D models.
- **Unity**: The game engine that puts a 3D model into the headset.
- **Quest 3**: The Meta virtual reality headset in Professor Kousen's office.
- **MCP**: A connector that lets Claude control another program, here Blender.
- **OpenRouter**: A service for using different AI models through one account.
- **Texture**: The surface image on a 3D model, like brick or stone.
- **Triangle count**: How many small triangles make up a model. Fewer triangles run more smoothly in a headset.
- **QGIS**: Free mapping software for placing old maps on real locations.

---

## 1. Title
**Biruktayit** | 0:00 to 0:35 | No clicks. The compass turns into place on its own.

Virtual Victorian puts a Victorian London suburb in a virtual reality headset, so you can walk through it. It is built from a historian's map.

The three of us are on it with Professor Kousen. Danny Briere from the Elting Center co-sponsors, and the history comes from Professor Sarah Bilston in English Literature.

At the end we will ask you one question, so listen for it.

---

## 2. What is
**Biruktayit** | 0:35 to 1:30 | 4 clicks

Professor Bilston studied a suburb of London.

**[CLICK]** She and her students took the street directories from 1887 to 1895, the Victorian yellow pages.

**[CLICK]** They matched each home and shop to the 1893 to 1896 Ordnance Survey map, a detailed government map, in ArcGIS, the online mapping software. One building at a time.

**[CLICK]** Students added premises and owners in 2022 and 2023, and some of that never reached the public StoryMap, the web page built from her map.

**[CLICK]** All of it sits behind a Trinity login, so you need access to see it.

> Note: Biruktayit: add one sentence about what you have looked at in the map or the directories so far. Say only what is true.

---

## 3. What could be
**Biruktayit** | 1:30 to 2:15 | 3 clicks

Put on a headset and stand on a street from the 1890s. Each door has **[CLICK]** a name, **[CLICK]** a trade, and **[CLICK]** a source page you can check.

> Note: Pause here and look at the room, not the slide.

*Hand off to Gabriel: "Gabriel will take you through the plan."*

---

## 4. The plan
**Gabriel** | 2:15 to 3:15 | 5 clicks

**[CLICK]** We scan the directories.

**[CLICK]** An AI proposes records with a name, an address, a trade, and the page each came from.

**[CLICK]** Biruktayit and I check each record, and a person decides anything uncertain.

**[CLICK]** The records join the locations already in ArcGIS, the mapping software.

**[CLICK]** The last step is Ralston's. He builds the 3D model in Blender, a 3D modeling program, puts it in Unity, a game engine, and views it in a Quest 3, which is a virtual reality headset. He will take it from here.

> Note: Gabriel: say where steps 1 to 3 stand today. Use a real number if you have one.

*Hand off to Ralston after the fifth press.*

---

## 5. My piece: one London building, from map to headset
**Ralston** | 3:15 to 4:15 | 4 clicks

My job is the headset loop. I take a building from the map into the Quest 3 and stand in front of it.

**[CLICK]** We start with one London building from Professor Bilston's map. We will choose one with strong source material, including its map outline, historical records, and any available photos.

**[CLICK]** I use that London building's map footprint for a plain gray-box first pass in Blender, then test it in Unity. This checks the process using the actual project data.

**[CLICK]** I refine the same building with Victorian detail from the photos and records. Any details we cannot verify stay identified as estimates.

**[CLICK]** Then I check the model in Unity and the Quest 3 with Professor Kousen.

> Note: Open with one sentence from your Post-Mortem 1, under "what I will change". Ken said he will watch for it. Also, if you have not opened Unity or the Quest yet, say so: "I haven't started the loop test, and it's my first step this week."

---

## 6. The build loop
**Ralston** | 4:15 to 5:45 | 7 clicks

**[CLICK]** I give Claude Code the references and the real size: photos, the footprint from the map, and a measured height.

**[CLICK]** Claude builds the model in Blender through a connector called the Blender MCP, which lets Claude run commands in Blender and render images.

**[CLICK]** It renders four angles in the same light.

**[CLICK]** A second AI model, through a service called OpenRouter that lets me use different AI models, compares those renders with the reference photos. A script checks the real size and how many triangles the model uses, which tells us if it will run smoothly in the headset.

**[CLICK]** A low score sends a fix list back to Claude, which rebuilds. The loop stops when the score stops improving, after five rounds, or at a limit on how much money I let it spend.

**[CLICK]** A passing building gets my own check.

**[CLICK]** Then it exports to Unity and the Quest 3.

> Note: This loop is a plan. The judge step has not been run yet, so say "I plan to" and "will".

---

## 7. The gate, before and after
**Ralston** | 5:45 to 6:30 | 2 clicks

I have run a loop like this before, on the spawn gate in my Roblox game.

**[CLICK]** The old gate was a 3D shape generated by AI. It was one slab with one blurry surface texture.

**[CLICK]** I rebuilt it in Blender and rendered it, looked at the render, and fixed what was wrong. The first surface texture came out too dark, for example. This is the same spot in the game afterward, with stone courses, a real arch, and glowing inlays.

> Note: Do not say an AI judge was used on the gate. You looked at the renders and fixed them.

---

## 8. Clay first, then baked detail
**Ralston** | 6:30 to 7:00 | 3 clicks

These are two of the passes.

**[CLICK]** The clay pass is plain gray shapes with no surface detail. It had the right shapes and a flat surface.

**[CLICK]** The baked pass kept the shapes and added stone texture and wear.

**[CLICK]** Up close you can see the stone texture and the wear.

---

## 9. The tools I will use
**Ralston** | 7:00 to 7:50 | 6 clicks

**[CLICK]** Claude Code, the AI coding assistant, builds in Blender, the 3D modeling program, through the connector.

**[CLICK]** My own Blender scripts from the Roblox work export the model, add surface detail, and check size and triangle count.

**[CLICK]** A second AI model judges the renders and makes textures I cannot find.

**[CLICK]** For surface images I use ambientCG and Poly Haven, free texture libraries with no usage restrictions, and I check each license. The gate used Poly Haven textures.

**[CLICK]** Unity, the game engine, version 6 with Meta's developer kit, gets the model into the Quest 3 headset.

**[CLICK]** Biruktayit and Gabriel own QGIS and ArcGIS, the mapping software we use to place buildings on the old maps.

*Hand off to Gabriel: "Gabriel will cover how we check the data."*

---

## 10. The data side
**Gabriel** | 7:50 to 8:30 | 4 clicks

**[CLICK]** Biruktayit and I check what the AI proposes. Every record keeps its source page.

**[CLICK]** Every record also carries a confidence note.

**[CLICK]** Anything uncertain goes to a person.

**[CLICK]** Professor Kousen ran a first test on a sample 1839 directory. The scan was noisy and still readable enough to work with.

> Note: Gabriel: add how you check a record, and one real example of a record you flagged. Skip it if you have none.

---

## 11. Where we are
**Gabriel** | 8:30 to 9:10 | 4 clicks

**[CLICK]** Biruktayit already had access to the ArcGIS map group. Ralston has his Trinity account, and I am making mine. Then we get added to the group.

**[CLICK]** Next, Ralston builds a gray-box first pass from one London footprint and tests it in Unity.

**[CLICK]** Then we refine that same London building using photos and historical records.

**[CLICK]** On December 16 we want one building from the map data rendered in the headset.

> Note: Gabriel: make your ArcGIS account before 1:30 so this slide is fully true.

*Hand off to Biruktayit for the ask.*

---

## 12. Our goal
**Biruktayit** | 9:10 to 9:40 | 1 click

Our goal is one building from our map data, standing in a headset **[CLICK]** by December 16. That is smaller than the whole suburb, on purpose.

Here is our question for you. Which London building has the best sources? We want to begin with one that has a clear map footprint and useful photos or historical descriptions.

> Note: Pause and take suggestions. Thank them and move into questions.

---

## If someone asks

**Why start with London?** (Ralston) It lets us test the process directly on the project data. We will choose a building with strong references and ask Professor Bilston for photos or historical descriptions.

**Why one building?** (Ralston) It is the smallest thing that tests every step: the map, the 3D model, the game engine, and the headset.

**How do you know the AI is right?** (Gabriel) We don't, so each record keeps its source page and a confidence note, and a person checks anything uncertain.

**How do you know the AI judge is right?** (Ralston) I don't, so I check each building myself before it exports. The judge only decides whether to run another round.

**What if you lose access to the data?** (Biruktayit) Access came back the same morning. The plan is to export the map layers and student data so they live outside ArcGIS too.

**Why Unity?** (Ralston) Unity is the standard way to build apps for the Quest 3 headset.
