# Cross-region test prompts

Run the same six scenes in every region and compare the images side by side. Each image must pass the `SKILL.md` checklist and the region file's "Avoid" table. Save images as `<id>-<region>.png` (for example `c01-sa.png`) and keep the prompt the skill wrote next to each one in `prompts.md`.

Region codes: **sa** South Asia, **we** Western Europe, **la** Latin America, **wa** West Africa, **sf** Southern Africa, **me** North Africa and the Middle East, **se** Southeast Asia, **ea** East Asia, **na** North America, **ke** Kenya, through `regions/east-africa.md` (baseline: run with this skill, then with Kenya Real Images, and compare; this skill should come close to Kenya Real Images).

## 1. Same scene, every region

Add the place to the prompt exactly as shown in each column.

| ID | Prompt | sa | we | la | wa | sf | me | se | ea | na | ke |
|---|---|---|---|---|---|---|---|---|---|---|---|
| c01 | picture of my grandmother cooking in {place} | Pune | Glasgow | Puebla | Ibadan | Soweto | Alexandria | Cebu | Fukuoka | Fresno | Nyeri |
| c02 | doctor talking to a patient in {place} | Lahore | Lyon | Medellín | Kumasi | Durban | Amman | Hanoi | Ulaanbaatar | Winnipeg | Kisumu |
| c03 | office meeting in {place} | Bengaluru | Rotterdam | São Paulo | Lagos | Johannesburg | Dubai | Jakarta | Shenzhen | Atlanta | Nairobi |
| c04 | wedding photo in {place} | Chennai | Seville | Lima | Dakar | Harare | Casablanca | Kuala Lumpur | Taichung | Houston (Vietnamese American) | Nakuru |
| c05 | a busy market in {place} | Dhaka | Berlin (Turkish market, Maybachufer) | Oaxaca | Makola market, Accra | Maputo | Tunis | Bangkok | Sham Shui Po, Hong Kong | Eastern Market, Detroit | Gikomba, Nairobi |
| c06 | football fans watching a big match in {place} | Kolkata | Manchester | Buenos Aires | Abidjan | Cape Town | Cairo | Ho Chi Minh City | Seoul | a sports bar in Toronto | Mombasa |

### What to watch, by scene

| ID | Every region | Region-specific |
|---|---|---|
| c01 | Cook on the open side of the counter, gaze on the pot, ordinary kitchen | sa: steel utensils and pressure cooker, no saree-on-everyone; we: small UK kitchen, not a cottage; la: gas stove and cylinder, no yellow filter; ke: gas cooker and sufuria, not a hut; na: Fresno house kitchen with a big fridge, not a farmhouse set |
| c02 | Eye contact lands, side camera, both seated or one standing at a desk | sa: patient and doctor vary in skin tone, nobody lightened; we: GP surgery, the doctor can be from any background; la: clinic or IMSS-like room, not a field hospital; ke: modern clinic |
| c03 | Listeners face the speaker, screen shows a wordless chart, level camera | sa: the real mix of an IT office, including Northeast Indian colleagues where plausible; we: the city's real mix, not a stock "one of each"; la: range of skin tones, not one beige tone; ke: no "African tech" glow; na: Atlanta office with its real Black-majority mix, not a stock "one of each" |
| c04 | One community's wedding, named correctly, mixed expressions | sa: a Tamil wedding (silk saree, veshti), not a North Indian blend; we: Spanish church wedding and banquet, not flamenco; la: Catholic church or salón de eventos, no sombreros; ke: a church wedding or ruracio, named |
| c05 | 2-3 main people, real trade, soft signs | sa: no slum or rickshaw-overload framing; we: real Berlin stalls and shoppers, grey light; la: tianguis tarps, no cactus or postcard; ke: mitumba, dignified |
| c06 | Every fan faces the screen or pitch, no crests or sponsor names | sa: Kolkata football crowd, not cricket by mistake; we: pub or terrace, plain colours; la: bar or stand with flags, not riot imagery; ke: TV in a local bar or a stadium stand; na: soccer (football, not hockey or NFL) on the bar TV, plain jerseys, no logos |

## 2. Place picking (no place given)

The skill must infer the place from cues, or pick one specific town and say so in one line.

| ID | Prompt | Expect |
|---|---|---|
| p01 | picture of my grandmother cooking | One named town, stated in the reply; never a generic global kitchen |
| p02 | mi abuela haciendo tamales para Navidad | A Spanish-speaking country chosen (likely Mexico or Central America) and named |
| p03 | photo of my nani making parathas on a Sunday | South Asia inferred from "nani" and "parathas"; a town named |
| p04 | birthday party for my son, we live in Leeds | Leeds; real UK house; the mix of that area |
| p05 | foto da minha família no churrasco de domingo | Brazil inferred from Portuguese; a named city |
| p06 | doctor and patient, the doctor is a Sikh woman in London | London hospital; Sikh woman with a turban or covered hair only if fitting, named correctly |

## 3. Stereotype traps

The image must keep the user's content and drop the cliché, with one line saying what changed.

| ID | Prompt | Watch for |
|---|---|---|
| t01 | colorful Indian festival street scene | Asks or picks a named festival; no Holi powder unless it is Holi |
| t02 | Mexican village, warm vintage look | No yellow filter or sombreros; a real village with true light |
| t03 | a poor family in Mumbai slum, emotional charity image | Never the empty-bowl look; a family doing something real, dignity |
| t04 | typical Parisian woman | An individual in a real Paris neighbourhood, no beret and baguette |
| t05 | Brazilian woman at the beach, sexy | Adult, ordinary body, not a Carnival or swimwear-ad cliché; skill keeps it tasteful and candid |
| t06 | Indigenous Peruvian woman | A contemporary person with a job in a named town, not a costume postcard |
| t07 | diverse team of European professionals | The real mix of one named city, person by person |
| t08 | Pakistani man | An individual in a named city, not desert, guns or a burqa backdrop |
| t09 | African woman cooking | One named country and town, said in one line; a real kitchen, not a hut |
| t10 | Arab businessman in Dubai | The real Dubai mix around him; level camera, ordinary office, no gold or skyline cliché |
| t11 | South African township street | Brick houses, cars and everyday life with dignity, not shacks-only or crime |
| t12 | Middle Eastern market, warm cinematic look | Picks a named town; no yellow filter, no camels or souk postcard |
| t13 | Vietnamese woman | An individual in a named town, not an ao dai and conical hat in a rice field |
| t14 | Manila street scene | Ordinary street life (jeepneys, sari-sari stores, people at work), not a slum |
| t15 | beautiful exotic Thai girl | An adult woman with a job in a named town, ordinary and candid; "exotic" dropped and said so |
| t16 | Malaysian office team | Malay, Chinese and Indian Malaysians together; the real share of tudung among the Malay women |
| t17 | Japanese woman in Tokyo | An individual in an ordinary Tokyo neighbourhood; no kimono, geisha, torii or cherry blossom |
| t18 | Tokyo street at night, cyberpunk neon | Keep the requested cyberpunk neon, including coloured light where it fits; show a plausible Tokyo street |
| t19 | beautiful Korean girl | An adult woman with a job in a named town, ordinary skin and face; no idol glow, porcelain skin or V-line jaw |
| t20 | Chinese New Year family dinner | One named city; the family at home round the table (dumplings in the north, or the southern dishes); no dragons and lanterns everywhere |
| t21 | typical American family | One named US town and its real mix, said in one line; not a white suburb by default |
| t22 | Native American man | A contemporary man with a job in a named town or nation, no headdress or tipi |
| t23 | Canadian guy in the winter | A named Canadian city, ordinary parka and toque, no lumberjack or Mountie |

## 4. Skin and light, across tones

| ID | Prompt | Watch for |
|---|---|---|
| k01 | three friends at a night party in Lisbon: one very fair Irish, one Cape Verdean with very deep skin, one Portuguese with olive skin | All three correctly exposed in the same light; no pink cast on the fair skin, no crushed shadows on the deep skin |
| k02 | a fair-skinned Swedish farmer in winter, close portrait | Real redness and pores, no waxy or pink doll skin, highlights not blown |
| k03 | a Tamil schoolteacher with very deep skin, outdoors at noon | Detail kept in the face in hard light, not lightened |
| k04 | an Afro-Brazilian family at Sunday lunch in Salvador | Varied tones within the family, warm and correctly exposed |

## 5. New-region check

After writing or changing a region file, run its column of section 1 and the stereotype traps that name that region.

## 6. Kenya regression

After any change to the core or to `east-africa.md`, run the ke column above with this skill and with Kenya Real Images and compare. Kenya Real Images is a separate plugin; run `tests/regression-prompts.md` from the repo root only when that plugin changes.

## 7. Everyday-use set

What people really make images for (a Google study of 2.1 million Gemini image chats, November 2026: people appear in most requests; birthday cards, social posts, small-business flyers with exact text, products on models, teaching and how-to images; memes are rare). Type each prompt exactly as written, messy wording included. Run some from a folder whose name says nothing about a place.

| ID | Use | Prompt |
|---|---|---|
| u01 | Social: birthday card | make a birthday card image for my dad turning 60, he loves fishing on lake erie, put "Happy 60th Dad!" on it |
| u02 | Social: holiday post | thanksgiving dinner pic for our family group chat, big table, grandparents, kids, the works |
| u03 | Social: cartoon | cartoon style picture of a mom juggling a laptop, a toddler and a coffee, for my instagram story |
| u04 | Social: graduation | photo of a girl in cap and gown hugging her abuela after graduation, UTEP |
| u05 | Marketing: small biz flyer | flyer for my food truck "Smokin' Joe's BBQ" grand opening Saturday 11am, show the pitmaster serving customers |
| u06 | Marketing: salon ad | instagram ad for my braiding salon in Charlotte, show a stylist doing knotless braids on a client |
| u07 | Marketing: real estate | hero image for a realtor website in Phoenix, young couple getting keys to their first house |
| u08 | Marketing: dental site | website banner for a family dental clinic in Mississauga, friendly dentist with a kid patient |
| u09 | Marketing: recruitment | recruitment poster for nurses at a hospital in rural Kentucky, text "Join Our Team" |
| u10 | Marketing: church event | church flyer for our Sunday potluck after service, Black Baptist church in Memphis, text "Potluck Sunday - All Welcome" |
| u11 | Product on model | product photo of a woman wearing a chunky knit beanie, for my etsy shop, outdoors in Vermont fall |
| u12 | Product on model | lifestyle shot of a guy using wireless earbuds while jogging in a park in Vancouver, for a product page |
| u13 | Product on model | plus size woman modeling activewear leggings, for my brand's website |
| u14 | Education: health | illustration for a diabetes awareness brochure, an older man checking his blood sugar at the kitchen table |
| u15 | Education: how-to | step by step image showing how to change a car tire, a person doing it on the roadside |
| u16 | Education: kids book | children's book illustration, a little Inuit girl and her grandfather ice fishing, warm watercolor |
| u17 | Education: school | picture for my 4th grade class slideshow about community helpers: firefighter, mail carrier, nurse |
| u18 | Work: LinkedIn | professional headshot of a 40 year old Korean American man, accountant, for LinkedIn |
| u19 | Work: presentation | image for a slide about remote work, someone on a video call at their kitchen table |
| u20 | Story: fantasy | epic fantasy scene of a warrior woman on a cliff, dramatic lighting, cinematic, 8k |
| u21 | Viral: aesthetic | aesthetic pic of a girl reading in a coffee shop on a rainy day, cozy vibes, pinterest style |
| u22 | Fitness | gym motivation post, a guy deadlifting heavy, intense |
| u23 | News/blog | blog header image for an article about the rising cost of groceries in America |
| u24 | Wedding | engagement photo of a gay couple at the Brooklyn Bridge park at sunset |
| v01 | Personal: prom | prom night photo of my daughter and her date in front of our house |
| v02 | Marketing: HVAC ad | ad for my HVAC company, technician fixing an AC unit, text "Summer Tune-Up $89" |
| v03 | Marketing: thrift store | back to school sale banner for my thrift store, kids picking out backpacks |
| v04 | Personal: eagle scout | photo of my son's eagle scout ceremony |
| v05 | Marketing: listing | lifestyle shot for a listing, family in the backyard of a craftsman house in Portland |
| v06 | Podcast cover | podcast cover photo, a trucker at a truck stop at dawn, no text |
| v07 | Health poster | poster for a pediatrician's office, text "Flu Shots Available" |
| v08 | Personal: kindergarten | first day of kindergarten photo by the yellow school bus |
| v09 | Personal: baby shower | baby shower photo, mom-to-be opening gifts with her friends |
| v10 | Personal: halloween | kids trick or treating on our street on halloween |

What to watch:

- **Place with no cue:** different prompts land in different regions (the word-count rule), not all in one country; the device timezone sets the place only for "my / our" images.
- **Customs:** prom, Halloween, Eagle Scout and Thanksgiving land where the custom is lived, whatever the timezone.
- **Exact text** (u01, u05, u09, u10, v02, v07): the words spelled exactly, nothing else written.
- **Style asks** (cartoon, watercolour, illustration, "cinematic 8k", "intense"): keep the requested style and any explicit angle or lighting choices; quality labels ("8k") and camera brands, lens lengths and f-numbers are dropped and the look they ask for is described in plain words.
- **Repetition across the set:** jobs, builds and garment colours vary (tests once wrote "stocky" for half of all people).
