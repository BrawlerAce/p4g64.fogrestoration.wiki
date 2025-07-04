# Basic Questions

## What is this mod?
[P4 Fog Restoration](https://gamebanana.com/wips/86080) aims to restore the visuals of the original Persona 4 to Persona 4 Golden within the limits of P4G's engine.

## How does this mod work?
This mod primarily edits the environment files present in P4G. These files control several parameters, such as fog, lighting, visual filters, and more. Much of this mod is possible simply by adjusting several numbers and values, which cuts down on file size and generally makes this mod very stable. **To clear up a common misconception, this also means that this mod does not actually restore any extra visual effects from P4 that were missing in P4G, just the visual aesthetic.**

Recent updates of this mod include replacement textures, either pulled directly from Persona 4 (PS2) or using the source versions of the PS2 textures.

## What does this mod currently change?
My current focus has been on the TV World. To that end, all dungeons from the original P4 have had their visuals changed, as have several key areas in the TV World itself (like the entrance and the Velvet Room). Many fields in Inaba have been edited too.

## What still needs to be done?
The mod is perfectly usable right now, but for a full playthrough, the following needs to be done:
* Sunny/clear fields
* November/December foggy fields
* Amagi Inn and hot springs
* Tatsumi Port Island fields
* Police station
* Thunderstorm fields (P4G)
* Night time fields (P4G)
* Beach (P4G)
* Ski trip (P4G)
* etc.

If you care about visual consistency, I would recommend disabling all Inaba ENV edits at this time. While the TV World is effectively done, when it comes to Inaba the mod mainly covers rainy and cloudy fields. There are a substantial number of fields still missing, so the visual differences between P4 PS2 (and this mod by extension) and P4G will undoubtedly cause some artstyle clashes.

## What's planned in the future for this mod?
The ultimate goal of this mod is to fully restore the original P4 visuals for all fields, leaving not a single field present in the original P4 with its stock P4G look. This includes the Inaba overworld, which is in the process of being edited as of the current release.

P4G exclusive fields are a little harder. Obviously, they weren't in the original P4, so there's no reference to work with for those. There's also... actually a lot of those fields. With those, my plan is to try to adapt them as best as I can to fit in with the general look of the original P4. These are however lower priority fields.

## Is this mod compatible with other P4G mods?
Yes. Please reference [this section](https://gamebanana.com/wips/86080#H1_5) of the GameBanana mod page.

## How can I support you?
Honestly, the best way to support me is to spread the word regarding this mod. This is a passion project for me, and I've put so much time into it that I really just want it to be seen and used a lot.

If you'd like to go further and donate some money to me, you can donate to my Ko-Fi [here](https://ko-fi.com/acedefective) - just don't feel obligated to do so!

As for the other people who have helped out a lot, you can donate to them here too if you'd like:
* [AnimatedSwine](https://ko-fi.com/animatedswine)
* [LoafGatr](https://ko-fi.com/loafgatr)

# Additional Questions

## Wait... Persona 4 and Persona 4 Golden look different?
Yes! The original Persona 4 has an overall less saturated look to it, but also is more stylized in many areas, especially with the dungeons but also noticeably in the overworld. In contrast, Persona 4 Golden goes for a much more vibrant, clear look overall. This is even more prevalent in the 2020 and 2023 multiplatform releases, as they increase the default contrast setting even further.

![](https://raw.githubusercontent.com/BrawlerAce/p4g64.fogrestoration/master/assets/faq/p4_vs_p4g.png)

While I like the way Persona 4 Golden looks, ever since I first saw comparisons of the two, I've felt that P4's atmosphere looks nicer than P4G; it just looks more visually appealing and the vibes just feel like they match Persona 4's setting more.

## But why do Persona 4 and Persona 4 Golden look so different?
This is a question with no official answer from ATLUS themselves, but there has been quite a bit of speculation on it over the years. A lot of people will point out that the PS2 and the Renderware engine enabled transparency effects that weren't possible on Vita or P4G's proprietary engine, but I don't think that's the full story, seeing how far it's possible to get as is. Having worked on this mod and seeing what is and isn't possible with P4G, I can personally point to a few potential reasons why P4G didn't just try to emulate P4's visuals.

* Intentional changes to reflect P4G's brighter tone. Said tone is evident as early as the new opening movie, which is much more vibrant and happy than the original. The environments also look more crisp to look at, for lack of a better term, with the higher contrast and colors really popping out compared to P4's more dull look.
* P4G originally releasing on the Vita. Higher contrast was likely desirable for a portable platform with a small screen like the Vita, and its OLED screen was a highlight that I'm guessing ATLUS wanted to take advantage of for P4G.
* To a smaller extent, visual limitations due to the engine change. The lighting effects in particular do look a little worse with the proprietary P4G engine than with Renderware. Now I don't think this is the whole story, but it explains some smaller visual differences and downgrades.

Again, this is all speculation. None of this is an official answer, and it's likely we'll never truly know the answer(s) to this question unfortunately.

## Will this mod bring back other P4 assets like textures, visual effects, etc.?
No. In some cases like the textures, it's just too much work to get all of them converted over and working properly; just changing the ENVs alone is a lot of work as is with the sheer number of fields that P4 has. (however, recent versions of the mod do have some texture replacements!) Visual effects exclusive to P4 can't really be ported to P4G either due to the sheer technical difficulty of doing that, so this mod will, for the most part, still not look quite as good as P4 itself, although I strive to get it as close as possible.

The main exception is skyboxes; P4 has several unique skyboxes while P4G only has only a few. The modified fields in P4 Fog Restoration currently use custom skyboxes based on the original P4 PS2 textures.

## Is this mod compatible with other platforms like Vita, Switch, etc?
As far as I know, partially. The ENV and other file replacements are confirmed to work on both Vita and Switch (hardware), but some files that require code to load (ex: skyboxes) will not work as intended since that code needs to be completely rewritten for different systems.

## Will this mod be released on (insert platform here)?
Short answer: Not by me.
Long answer: My development is focused primarily on the Steam 64-bit release of Persona 4 Golden, as this is the most up to date release of the game with the most modding potential. I don't own P4G on any other platforms, so I am both unfamiliar with how modding works for those other platforms and frankly uninterested in learning said platforms.
However, there's no reason it can't be ported to other platforms, albeit with some technical limitations in the future that will slightly affect some of the visuals. If someone wants to port this mod over, they can as long as they follow the terms of the mod license ([CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/)).

## Are there any visual quirks worth noting? (spoiler warning)
The process of porting over fields and adjusting them for P4G isn't perfect, and there are technical limitations that can in some cases cause the visuals to deviate slightly from P4. All the notable examples I can think of are listed below. None of these are gamebreaking or terrible to look at to be clear, they're just different in slightly different ways than what would be ideal.
* Yukiko's Castle normal battle: the background mesh fades to black rather than to white, making the background fade cut off suddenly.
![](https://raw.githubusercontent.com/BrawlerAce/p4g64.fogrestoration/master/assets/faq/yukiko_castle.png)
* Marukyu Striptease all floors: the wall and door effects do not fade into the fog with distance, and thus are clearly visible if you have line of sight to them.
![](https://raw.githubusercontent.com/BrawlerAce/p4g64.fogrestoration/master/assets/faq/marukyu_striptease.png)
* Marukyu Striptease Shadow Rise battle: the lights on the floor are more dim in P4G, so a lighting compromise had to be made; even then, they still appear much more dim.
![](https://raw.githubusercontent.com/BrawlerAce/p4g64.fogrestoration/master/assets/faq/shadow_rise.png)
* Marukyu Striptease Shadow Teddie battle: the lights in the background are much more dim in P4G, and it wasn't possible to totally work around that.
![](https://raw.githubusercontent.com/BrawlerAce/p4g64.fogrestoration/master/assets/faq/shadow_teddie.png)
* Secret Laboratory all floors: certain lights do not fade into the fog with distance, and thus are clearly visible if you have line of sight to them.
![](https://raw.githubusercontent.com/BrawlerAce/p4g64.fogrestoration/master/assets/faq/secret_laboratory.png)

## Are there any other visual differences worth noting? (spoiler warning)
Yes. Again, and even moreso with these, none of the differences are gamebreaking or bad to look at, but compromises had to be made. The majority of fields have some tiny differences so I only listed the more notable ones.

* ??? (protagonist's dream): the fog looks slightly different, notably obscuring the protagonist much more. To be honest, I think it actually looks better in this mod than the original P4 haha, but it does deviate a bit either way.
![](https://raw.githubusercontent.com/BrawlerAce/p4g64.fogrestoration/master/assets/faq/foggy_dream.png)
* Secret Laboratory Shadow Naoto battle: the textures and lighting effects differ significantly from P4, and it wasn't possible to totally work around that.
![](https://raw.githubusercontent.com/BrawlerAce/p4g64.fogrestoration/master/assets/faq/shadow_naoto.png)
* Heaven all floors: the lighting effects deviate slightly from P4 due to P4G's differing lighting system.
![](https://raw.githubusercontent.com/BrawlerAce/p4g64.fogrestoration/master/assets/faq/heaven.png)
* Heaven 1-3F: it wasn't possible to replicate the gradient seen on these floors due to a lack of available filters. I tried to go for something as close as possible.
![](https://raw.githubusercontent.com/BrawlerAce/p4g64.fogrestoration/master/assets/faq/heaven_1f.png)
* Magatsu Inaba culprit battle: the sky is currently more reddish due to the different skybox used in P4G (this will hopefully be fixed in the future).
![](https://raw.githubusercontent.com/BrawlerAce/p4g64.fogrestoration/master/assets/faq/magatsu_inaba.png)
* Ashihara Nakatsu: the lighting is slightly different due to differing texture and lighting effects.
![](https://raw.githubusercontent.com/BrawlerAce/p4g64.fogrestoration/master/assets/faq/ashihara_nakatsu.png)
* Yomotsu Hirasaka 9F, final boss battle: the area has less contrast and slightly differing colors due to the significant lighting and background changes P4G made to this field.
![](https://raw.githubusercontent.com/BrawlerAce/p4g64.fogrestoration/master/assets/faq/yomotsu_hirasaka.png)

## What's with the weird artifacts in some dungeons like Yukiko's Castle?
That's actually an issue with the base game, it seems like the "blocks" of some dungeons don't line up perfectly. It's just more visible with some dungeons due to the fog changes. It is much less noticeable if you increase your rendering scale and resolution, though!

## What's the history behind this mod's development?
Actually, this isn't even the first attempt to restore P4's visuals to P4G. It's like the third, really.

The first attempt I'm aware of was an effort by AnimatedSwine and rudiger in early 2022 to restore the dungeon fog to P4G's dungeons. This was done simply by porting P4's ENVs over to P4G without any modifications. While the results looked quite good in many fields, without the ability to modify the ENVs there were several visual issues that made it unfit for a public release.

The second attempt came nearly two years later in December 2023. With the poor documentation of P3/4 ENV files, pizza_for_free attempted to manually hex edit the ENV files to learn how they worked. A few proof of concepts were made on this front, and this inspired AnimatedSwine to look into the P4G debug menu.

For those who are unaware, the debug menu is a menu with several features for debug and testing purposes. Although it was probably not intended to make it into the final release, some releases of Persona 3 and Persona 4 had significant debug menu assets left over that could be restored with patches. Persona 4 Golden PC, on the other hand, only seems to have partial debug menu functionality at this time. However, after some work, AnimatedSwine was able to restore part of it, which finally gave the ability to not only edit ENVs, but to see the changes in real time (for the most part).

The discovery of the debug menu led to what I consider the third (and current) attempt to restore P4's visuals to P4G. By using the P4 ENVs as a base and adjusting specific values with the debug menu as needed to properly emulate P4's fields in P4G's engine with its specific lighting and textures, it's now possible to create ENVs that look much closer to the original P4 than they ever have before. pizza and I spent a significant amount of time learning how the P4G debug menu worked, before pizza got busy with other commitments; ever since then, I've been working alone on developing this mod, although I've received a lot of valuable testing and feedback from several people. I'll take this opportunity to shout out the following people in no particular order.
* AnimatedSwine, for restoring the P4G debug menu functionality and making this mod even possible in the first place
* LoafGatr, for extensive testing, troubleshooting, and putting together some really nice videos and other visuals for this mod
* pizza_for_free, for sparking this current effort and the help in understanding the controls of the debug menu
* rudiger, for the efforts on the first attempt, testing, and helpful feedback

The current efforts of this mod have expanded beyond just basic usage of the debug menu to include texture changes and even a few field model changes, such as the return of power lines to the school zone area. This even pushes a lot of P4G's limits, and to this end, code has been written to either replicate P4 PS2 functionality or work around new additions in P4G. This mainly includes custom, per ENV skyboxes, but also includes custom ENV loading functions; these are developed by AnimatedSwine and will be released as separate mods for mod makers.