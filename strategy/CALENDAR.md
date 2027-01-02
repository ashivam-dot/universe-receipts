# Content calendar

The studio takes topics from here: timely topics added in the last 3 days first (made even when the
inventory is full, and posted in the next free slot with one extra slot a day), then anniversaries dated
within the next 7 days, then the backlog,
rotating through the series and taking each one's most-read topic (by English Wikipedia pageviews) first.
It marks a topic `— making (epNNN)` when its Short starts and `— done (epNNN)` when the Short is
scheduled. A Short that fails the quality gate is `— parked` (it comes back once after 14 days), and one
that fails again, or whose research is too thin, is `— dropped`. The daily routine adds new topics on its
own (`auto.add_topics`), plus up to 2 timely topics a day from NASA's news and the space articles trending
on English Wikipedia (`auto.add_timely`), and 2 follow-ups to any Short that breaks out
(`auto.breakout_topics`). A timely topic older than 3 days waits in line with the backlog.

Each topic is one line naming the story, its year if it has one, and its twist, with an English Wikipedia
article behind it. Every topic still has to pass the two-source rule.

The seed topics (2026-09-29) each start with the exact title of their English Wikipedia article, checked
against Wikipedia's API. Stories are told as science, never as conspiracy: an unexplained signal is
unexplained, not alien.

## Timely (news, trending, and breakout follow-ups: made and posted first)

| Added | Story | Series | Why |
|---|---|---|---|
| 2026-10-01 | Space Shuttle Challenger disaster (1986): it didn't actually explode, it was torn apart by aerodynamic forces — dropped (ep158) | Space Myths, Busted | Trending on Wikipedia with over 32,000 views in the last day. |
| 2026-10-01 | NGC 772 (1785): a spiral galaxy with a single, lopsided arm twice as long as the others — dropped (ep160) | Space Got Weird | Featured as NASA's Astronomy Picture of the Day on September 30. |
| 2026-10-02 | Theia (planet) (1975): a Mars-sized world that vaporized the infant Earth to form the Moon — done (ep167) | The Universe Is Terrifying | NASA's Webb telescope recently released new findings on planet-shattering collisions, mirroring the historic clash of Earth and Theia. |
| 2026-10-03 | DAVINCI (2021): a titanium sphere built to survive a 900-degree plunge through the toxic atmosphere of Venus — done (ep036) | Mission Files | NASA recently highlighted extreme thermal testing on the probe's engineering model for its mission to Venus. |
| 2026-10-05 | Andromeda Galaxy (1923): a single star proved the Milky Way wasn't the entire universe — done (ep060) | Scale Breaker | October 5th is the anniversary of Edwin Hubble identifying the star that proved galaxies exist beyond our own. |
| 2026-10-05 | Sombrero Galaxy (1781): a massive ring of stars that hides a violent history of galactic cannibalism — done (ep061) | The Universe Is Terrifying | Featured on NASA's APOD today with new evidence of tidal streams from its past mergers. |
| 2026-10-06 | White dwarf (2024): archival Hubble data suggests these dead stellar remnants can spawn a second generation of planets from the ruins of their destroyed solar systems — dropped (ep209) | Space Got Weird | A new analysis of archival Hubble data points to the possibility of dead white dwarfs hosting second-generation planetary systems. |
| 2026-10-06 | Anorthosite (1969): the rare, bright rock that covers the lunar highlands and baffled scientists is found in massive, moon-like deposits in Madagascar — done (ep219) | Space Got Weird | NASA recently highlighted Madagascar's anorthosite deposits, which perfectly mimic the geological composition of the Moon's surface. |
| 2026-10-07 | SN 1181 (1181): a zombie star that survived its own supernova and now screams through space at 16,000 kilometers per second — done (ep086) | Space Got Weird | A spectacular new image of its remnant, Pa 30, was featured as NASA's Astronomy Picture of the Day on October 7, 2026. |
| 2026-10-08 | Aeolis Mons (2012): a Martian mountain taller than Mount Rainier that a robotic rover has been slowly climbing for over a decade — done (ep099) | Scale Breaker | NASA's Curiosity rover recently reached a major elevation milestone on the mountain, capturing new panoramas of its wind-carved cliffs. |
| 2026-10-08 | Artemis II (2026): the first crewed lunar mission in over half a century, which will send humans farther into deep space than any flight since Apollo — dropped (ep228) | Mission Files | NASA recently released newly annotated lunar navigation training photos prepared by the Artemis II crew. |
| 2026-10-09 | Stickney (crater) (1973): an impact scar so colossal it nearly blasted the Martian moon Phobos into rubble — dropped (ep246) | The Universe Is Terrifying | Featured as NASA's Astronomy Picture of the Day this week and in the spotlight ahead of NASA's briefing on the Martian Moons eXploration mission. |
| 2026-10-09 | Fast radio burst (2007): millisecond flashes of deep-space energy that release as much power as the Sun radiates across entire days — done (ep114) | Scale Breaker | NASA announced that the James Webb Space Telescope just measured the distance to the farthest fast radio burst ever detected. |
| 2026-10-10 | Gravitational lens: MACS J0454.1-0300 (2026): a galaxy cluster warping light like a cosmic house of mirrors — dropped (ep124) | The Universe Is Terrifying | NASA just released a stunning new James Webb Space Telescope image of this cluster. |
| 2026-10-11 | IceCube Neutrino Observatory (2010): a telescope made of a cubic kilometer of Antarctic ice that looks straight down through Earth — done (ep129) | Space Got Weird | Featured on NASA's Astronomy Picture of the Day on October 11. |
| 2026-10-12 | Ganymede (moon) (1996): bigger than Mercury and the only moon in the solar system that generates its own magnetic field — dropped (ep135) | Scale Breaker | Highlighted in NASA's Astronomy Picture of the Day featuring Jupiter and its Galilean moons. |
| 2026-10-12 | Io (moon) (1979): tidal forces squeeze this world so violently that hundreds of volcanoes shoot sulfur plumes hundreds of miles into space — dropped (ep261) | The Universe Is Terrifying | Featured in NASA's Astronomy Picture of the Day showcasing Jupiter and its moons. |
| 2026-10-13 | Spider crater (1977): a bizarre impact scar in the Australian outback whose spider-like legs were carved by shockwaves from a cosmic collision — dropped (ep341) | Space Got Weird | Featured in NASA Earth Observatory reporting highlighting Earth's eerily spider-shaped impact structure |
| 2026-10-16 | Deimos (moon) (1877): its surface gravity is so weak that a human sprinting could launch straight off into interplanetary space — dropped (ep287) | Space Got Weird | NASA highlighted its collaboration on JAXA's upcoming MMX mission targeting Mars' moons. |
| 2026-10-17 | Phobos (moon) (1877): Mars is slowly dragging its largest moon to its doom, where tidal forces will eventually tear it into a planetary ring — dropped (ep264) | The Universe Is Terrifying | NASA announced its partnership and science instruments for JAXA's upcoming MMX mission to explore Mars' moons. |
| 2026-10-18 | Pillars of Creation (1995): towering columns of cosmic gas so colossal that the tiny finger-like protrusions at their tips are larger than our entire solar system — done (ep188) | Scale Breaker | Featured as NASA's Astronomy Picture of the Day with a new cosmic sonification. |
| 2026-10-22 | Jet Propulsion Laboratory (1936): founded by self-taught experimenters dubbed the 'Suicide Squad' after dangerous rocket explosions got them banned from campus — done (ep221) | Mission Files | NASA JPL is marking 90 years since its founders conducted their first rocket propulsion experiments in October 1936. |
| 2026-10-22 | Gamma Cassiopeiae (1866): a volatile star spinning so fast it flung out a gas disk and is now slowly vaporizing nearby interstellar 'ghosts' — done (ep390) | The Universe Is Terrifying | Featured in a recent NASA APOD highlighting the surrounding Ghost of Cassiopeia nebulae. |
| 2026-10-23 | Green star (astronomy) (1837): why true green stars are physically impossible for human eyes to see — dropped (ep235) | Space Got Weird | NASA featured the first apparent green white dwarf on Astronomy Picture of the Day. |
| 2026-10-23 | Nancy Grace Roman Space Telescope (2020): a space observatory with a field of view 100 times wider than Hubble — done (ep236) | Scale Breaker | NASA highlighted new Hubble gravitational lens observations paving the way for the mission. |
| 2026-10-24 | Neil Gehrels Swift Observatory (2004): an autonomous space telescope that dropped everything to spin its entire multi-ton body within seconds to catch cosmic explosions — done (ep247) | Mission Files | NASA announced the conclusion of Swift's landmark 20-year science mission due to atmospheric drag. |
| 2026-10-24 | Rosetta (spacecraft) (2004): a probe that drifted through deep space in frozen radio silence for 31 months before an internal alarm clock woke it up — done (ep387) | Mission Files | Featured on NASA's Astronomy Picture of the Day with its historic selfie alongside comet 67P. |
| 2026-10-25 | 2024 PT5 (2024): an asteroid that was captured by Earth's gravity to serve as a temporary second moon for 57 days — done (ep249) | Space Got Weird | The Moon is currently trending with over 27,000 views following recent news about Earth's temporary 'mini-moon' events. |
| 2026-10-25 | Lunar lava tube (2009): gargantuan underground tunnels on the Moon that are large enough to fit the entire city of Philadelphia inside — done (ep250) | Scale Breaker | Interest in the Moon is high on Wikipedia following NASA's recent updates on accelerating lander development for 2028. |
| 2026-10-29 | CWISE J1249+3621 (2024): a hypervelocity object discovered by everyday citizens that is screaming through space at over one million miles per hour — done (ep254) | Scale Breaker | NASA's citizen science highlights this week brought renewed attention to the project that discovered this galaxy-escaping object. |
| 2026-10-29 | Phases of Venus (1761): when passing between Earth and the Sun, the planet's thick atmosphere can bend light into a glowing ring that makes it look like a celestial halo — done (ep428) | Space Got Weird | This specific visual phenomenon was featured as the NASA Astronomy Picture of the Day on October 29. |
| 2026-10-30 | Dragonfly (spacecraft) (2021): this nuclear-powered rotorcraft will leapfrog across Titan, covering more ground in a single flight than the Curiosity rover has in twelve years — done (ep262) | Mission Files | NASA just opened a public campaign to send names to Titan aboard the craft. |
| 2026-10-30 | Martian meteorite (2022): the Teghaza 001 specimen contains 4.5-billion-year-old crystals from the very first crust that ever formed on the Red Planet — dropped (ep470) | Scale Breaker | NASA scientists just identified 13 specific craters on Mars where this ancient rock may have originated. |
| 2026-11-01 | Pioneer 11 (1973): NASA's forgotten interstellar probe is coasting in dead silence toward a star in Aquila that it will not reach for four million years — dropped (ep309) | Scale Breaker | Follow-up to ep260, which broke out (1,268 views in 13 h, 25.4x the median) |
| 2026-11-01 | Local Bubble (1974): our entire solar system is currently drifting through a 1,000-light-year-wide cavity of million-degree gas blasted out by ancient supernovas — done (ep480) | Scale Breaker | Follow-up to ep260, which broke out (1,268 views in 13 h, 25.4x the median) |
| 2026-11-02 | Cosmic ray visual phenomena (1969): Apollo astronauts trying to sleep in deep space saw bizarre flashes of light slicing through their closed eyelids, caused by high-energy particles piercing their retinas — dropped (ep497) | Space Got Weird | Follow-up to ep265, which broke out (1,155 views in 9 h, 25.1x the median) |
| 2026-11-02 | Moonquake (1969): when Apollo astronauts intentionally crashed a spent lunar module into the surface, seismic detectors revealed the dry, rigid Moon rang like a bell for over an hour — dropped (ep326) | Space Got Weird | Follow-up to ep265, which broke out (1,155 views in 9 h, 25.1x the median) |
| 2026-11-02 | Moon illusion (1962): the Moon on the horizon isn't magnified by Earth's atmosphere, but is an optical illusion created by the human brain that stays the exact same size in photos — dropped (ep546) | Space Myths, Busted | Follow-up to ep266, which broke out (1,064 views in 12 h, 23.1x the median) |
| 2026-11-02 | Scintillation (astronomy) (1953): stars don't actually flicker or pulsate in space, as their steady light is distorted entirely by turbulent pockets of air in Earth's atmosphere — done (ep551) | Space Myths, Busted | Follow-up to ep266, which broke out (1,064 views in 12 h, 23.1x the median) |
| 2026-11-02 | Arsia Mons (1971): a giant Martian volcano that creates a mysterious water-ice cloud over 1,000 miles long every spring — dropped (ep481) | Space Got Weird | Featured on NASA APOD highlighting the volcano's recurring 1,100-mile-long cloud. |
| 2026-11-03 | Event horizon (1916): you would not instantly notice crossing the edge of a giant black hole, feeling no crushing forces until deep inside — done (ep463) | Space Myths, Busted | Follow-up to ep263, which broke out (1,048 views in 12 h, 25.3x the median) |
| 2026-11-03 | Supermassive black hole (1963): they do not sit exclusively at the hearts of galaxies, as some roam through intergalactic space entirely alone — dropped (ep328) | Space Myths, Busted | Follow-up to ep263, which broke out (1,048 views in 12 h, 25.3x the median) |
| 2026-11-03 | Ariel (moon): Uranus (1852): William Lassell discovered Uranus's first two moons, Ariel and Umbriel, just weeks after spotting them using a homemade telescope he built inside his Liverpool brewery factory — dropped (ep501) | Space Got Weird | Follow-up to ep268, which broke out (1,031 views in 9 h, 24.8x the median) |
| 2026-11-03 | Uranus: George III of the United Kingdom (1789): William Herschel attempted to honor his royal patron by naming his newly discovered planet 'Georgium Sidus', a choice rejected by international astronomers who preferred mythological names — done (ep452) | Space Got Weird | Follow-up to ep268, which broke out (1,031 views in 9 h, 24.8x the median) |
| 2026-11-03 | Hubble Space Telescope: NASA’s Hubble Uncovers Case of Missing Oxygen in Nearby Dwarf Galaxies (2026): Hubble data revealed that dwarf galaxies are missing massive amounts of expected oxygen, defying galactic models — dropped (ep447) | Scale Breaker | Trending on NASA news this week with new Hubble findings on dwarf galaxies. |
| 2026-11-05 | SN 1987A (1987): the closest supernova observed in 400 years blasted Earth with invisible subatomic neutrinos hours before its blinding light reached telescopes — dropped (ep358) | The Universe Is Terrifying | Follow-up to ep346, which broke out (1,600 views in 12 h, 41.6x the median) |
| 2026-11-05 | SGR 1900+14 (1998): a massive starquake on a magnetar 20,000 light-years away released a gamma-ray pulse so powerful it physically ionized Earth's upper atmosphere in the dead of night — done (ep362) | The Universe Is Terrifying | Follow-up to ep346, which broke out (1,600 views in 12 h, 41.6x the median) |
| 2026-11-05 | IC 342 (1895): a massive spiral galaxy hidden right behind the Milky Way's dusty equator that would be visible to the naked eye if space were clear — dropped (ep364) | Space Got Weird | Featured in NASA's Astronomy Picture of the Day on November 4. |
| 2026-11-05 | NGC 4449 (1788): a dwarf galaxy undergoing such an intense starburst that it mimics the chaotic galaxy formation of the early universe — dropped (ep486) | Scale Breaker | Highlighted in a new NASA Hubble Space Telescope release on November 4. |
| 2026-11-06 | Hyperion (moon) (1848): a sponge-like Saturnian moon that tumbles chaotically through space and builds up a massive static charge — dropped (ep485) | Space Got Weird | Follow-up to ep359, which broke out (1,455 views in 9 h, 20.2x the median) |
| 2026-11-06 | Janus (moon) (1966): shares virtually the exact same orbit with Epimetheus, performing a cosmic dance where they swap places every four years — done (ep367) | Space Got Weird | Follow-up to ep359, which broke out (1,455 views in 9 h, 20.2x the median) |
| 2026-11-06 | Messier 30 (1764): a dense star cluster whose collapsed core squeezed stars together, creating 'vampire' stars that siphon mass from their neighbors to reverse aging — done (ep505) | Space Got Weird | Featured in recent Hubble Space Telescope observations examining stellar history. |
| 2026-11-09 | Family Portrait (Voyager) (1990): Voyager 1 snapped the first-ever solar system 'family portrait', capturing six planets as tiny specks of light across four billion miles of space — done (ep411) | Scale Breaker | Follow-up to ep356, which is rising (2,214 views in 33 h, 2.0x the median) |
| 2026-11-10 | Perseverance (rover) (2026): discovered potential rubies on the Martian surface, crystals that usually only form in the extreme heat and pressure of deep volcanic plumbing — dropped (ep402) | Space Got Weird | NASA recently announced the discovery of corundum crystals (rubies) in the latest Martian rock samples. |
| 2026-11-10 | Eta Carinae (2026): new X-ray data revealed that a hidden companion star is repeatedly crashing through the giant's atmosphere, causing its violent and mysterious outbursts — dropped (ep543) | The Universe Is Terrifying | New findings from the Chandra X-ray Observatory explain the star's mysterious and violent periodic eruptions. |
| 2026-11-11 | Voyager 1 (1977): the probe has reached one light-day from Earth, meaning a radio signal traveling at the speed of light takes 24 hours to reach it — done (ep405) | Scale Breaker | NASA announced Voyager 1 is crossing the milestone of being one full light-day away from Earth. |
| 2026-11-11 | Laser Interferometer Space Antenna (2024): a planned space detector spanning 1.6 million miles—wider than the Sun—built to measure spacetime tremors smaller than an atom — done (ep409) | Scale Breaker | NASA astrophysicists published new research showing how the LISA mission can detect hidden exoplanets via gravitational waves. |
| 2026-11-13 | NGC 206 (1786): a star cloud in Andromeda so colossal it contains hundreds of supergiant stars visible across two million light-years — dropped (ep555) | Scale Breaker | Featured in NASA's Astronomy Picture of the Day on November 13, 2026. |
| 2026-11-13 | Space Shuttle Endeavour (1992): built from spare structural parts after the Challenger disaster, it navigated 12 miles of urban Los Angeles streets to reach its final museum display — dropped (ep545) | Mission Files | Highlighted in a new NASA news feature detailing the historic photography of its urban transport. |
| 2026-11-14 | Gemini 12 (1966): Buzz Aldrin conquered the deadly exhaustion of early spacewalks by inventing underwater zero-gravity training — done (ep429) | Mission Files | NASA highlighted Gemini XII and astronaut Buzz Aldrin's historic orbital flight for its November anniversary. |
| 2026-11-16 | NGC 7129 (1794): newborn stars blasting supersonic gas jets that carve glowing cosmic bubbles out of interstellar dust — dropped (ep540) | Space Got Weird | Featured in NASA's Astronomy Picture of the Day highlighting James Webb Space Telescope observations of its protostellar jets. |
| 2026-11-17 | Voyager 2 (1986): for forty years we believed Uranus had a bizarre, lopsided magnetic field, only to realize the probe caught the planet during a rare solar wind fluke — dropped (ep435) | Space Got Weird | A new study in Nature Astronomy this week re-evaluating the 1986 flyby data is trending. |
| 2026-11-17 | Venera 3 (1965): the first human-made object to strike the surface of another planet, it likely crash-landed and was destroyed without sending a single bit of data — dropped (ep677) | Mission Files | November 16 was the 59th anniversary of the launch of this pioneer mission. |
| 2026-11-19 | Stellar merger (2026): a sun-like star spiraled into and was consumed by a supergiant star in Andromeda to form a single giant body — done (ep488) | Space Got Weird | NASA announced data confirming a first-of-its-kind stellar merger in the Andromeda galaxy. |
| 2026-11-19 | Horsehead Nebula (1888): an iconic 3-light-year-tall cosmic dust cloud that is slowly being eroded and will be erased within 5 million years — dropped (ep596) | Scale Breaker | Featured on NASA's Astronomy Picture of the Day. |
| 2026-11-20 | Fermi Gamma-ray Space Telescope (2008): open data from this space observatory enabled a computational technique to discover hidden pulsars a million times faster than standard methods — done (ep494) | Mission Files | Featured in recent NASA news after researchers used its open data to accelerate pulsar discovery by a factor of one million. |
| 2026-11-21 | Voyager 2 (1977): the mission almost ended minutes after lift-off when the probe's computer mistook rocket vibrations for a catastrophic system failure — dropped (ep476) | Near Misses | Voyager 1 is currently trending on Wikipedia and today's NASA APOD features Voyager 2's Neptune images. |
| 2026-11-21 | Curiosity (rover) (2012): when a critical motor failed, NASA saved the mission by teaching the rover to use its seven-foot robotic arm like a human drill press — done (ep487) | Mission Files | NASA just released a new milestone collage featuring all 49 drill holes from the rover's 5,061-sol mission. |
| 2026-11-22 | Juno (spacecraft) (2016): a solar-powered probe braving Jupiter's lethal radiation belts to discover Earth-sized polar cyclones locked in a stable geometric dance — done (ep557) | Mission Files | Featured on NASA APOD with newly processed images of Jupiter's vibrant, swirling atmospheric clouds. |
| 2026-11-22 | Noctilucent cloud (2006): high-altitude clouds on Mars formed of frozen carbon dioxide that glow brightly in the twilight long after sunset — dropped (ep492) | Space Got Weird | NASA's Curiosity rover recently captured new footage of drifting twilight clouds in the Martian atmosphere. |
| 2026-11-24 | Europa Clipper (2024): NASA's largest planetary spacecraft ever built carries a vault plate engraved with a poem and the word water spoken in 103 languages to Jupiter's ocean moon — done (ep594) | Mission Files | NASA just released a dedicated documentary capturing Europa Clipper's journey into deep space. |
| 2026-11-25 | BepiColombo (2018): a dual-probe mission executing nine planetary flybys over seven years just to brake against the Sun's immense gravity — done (ep604) | Mission Files | Trending on Wikipedia following recent flyby milestones and orbital insertion preparations. |
| 2026-11-27 | Tiangong space station (2021): a fully modular space station built in orbit after US law barred Chinese astronauts from the International Space Station — done (ep512) | Mission Files | Trending on English Wikipedia today with over 18,000 page views. |
| 2026-11-27 | Richat Structure (1965): a 25-mile-wide geological dome in the Sahara so distinct from orbit that early astronauts used it as a visual landmark — done (ep513) | Space Got Weird | Featured in recent NASA Earth observation imagery taken from the International Space Station. |
| 2026-11-28 | Gemini 9A (1966): Gene Cernan suffered a spacewalk so exhausting his heart rate hit 180 beats per minute and sweat fogged his visor completely blind — done (ep653) | Mission Files | Follow-up to ep429, which broke out (1,020 views in 36 h, 5.9x the median) |
| 2026-11-28 | Gemini 4 (1965): after the first American spacewalk, the capsule hatch mechanism jammed open, nearly preventing the astronauts from sealing the cabin before re-entry — dropped (ep550) | Mission Files | Follow-up to ep429, which broke out (1,020 views in 36 h, 5.9x the median) |
| 2026-11-29 | Vehicle Assembly Building (1966): a structure so massive that humid air inside can create its own rain clouds near the ceiling — done (ep544) | Scale Breaker | Featured in recent NASA news as Artemis III astronauts visit the historic facility to inspect flight hardware. |
| 2026-12-01 | Apollo 15 postal covers incident (1971): the entire crew was permanently banned from space after smuggling hundreds of unauthorized postage stamps to the Moon to sell for profit — dropped (ep556) | Space Got Weird | Follow-up to ep457, which broke out (1,272 views in 9 h, 6.0x the median) |
| 2026-12-01 | Fallen Astronaut (1971): a secret aluminum sculpture is the only confirmed art piece left on the Moon, placed there without NASA's permission as a memorial that sparked a massive legal controversy — done (ep553) | Space Got Weird | Follow-up to ep457, which broke out (1,272 views in 9 h, 6.0x the median) |
| 2026-12-01 | STS-51-A (1984): NASA astronauts executed a first-of-its-kind salvage mission to physically capture two lost satellites and bring them back to Earth for an insurance payout — done (ep562) | Space Got Weird | Follow-up to ep495, which broke out (1,094 views in 12 h, 5.1x the median) |
| 2026-12-01 | Project West Ford (1963): the U.S. military launched nearly 500 million copper needles into orbit to create a man-made ring around the planet for radio communications — dropped (ep645) | Space Got Weird | Follow-up to ep495, which broke out (1,094 views in 12 h, 5.1x the median) |
| 2026-12-01 | Dimorphos (2022): the DART impact didn't just leave a crater—it likely reshaped the entire moonlet like a bag of loose marbles — done (ep612) | Space Got Weird | NASA's APOD featured high-resolution images of the impact's global reshaping effect today. |
| 2026-12-01 | Pleiades (1610): telescope views proved the 'Seven Sisters' are actually over 1,000 stars whose iconic blue glow is just a dust cloud they are merely passing through — dropped (ep615) | Space Myths, Busted | The cluster is trending following yesterday's APOD of a rare Supermoon-Pleiades conjunction. |
| 2026-12-02 | Pole star (12000 BC): Polaris has not always been the North Star and will eventually be replaced by stars like Vega as Earth's axis wobbles across a 26,000-year cycle — done (ep619) | Space Myths, Busted | Follow-up to ep468, which broke out (1,104 views in 9 h, 3.9x the median) |
| 2026-12-02 | Thuban (2700 BC): the ancient Egyptian pyramids were aligned not to Polaris, but to a faint star in Draco that served as the true North Star when they were built — dropped (ep644) | Space Myths, Busted | Follow-up to ep468, which broke out (1,104 views in 9 h, 3.9x the median) |
| 2026-12-03 | STS-49 (1992): three astronauts performed the first and only three-person spacewalk in history to literally catch a four-ton satellite with their bare hands after a robotic arm failed — done (ep675) | Mission Files | Follow-up to ep510, which broke out (1,241 views in 12 h, 5.2x the median) |
| 2026-12-03 | COSTAR (1993): to fix the blurry vision of the Hubble Space Telescope, NASA installed a device containing ten tiny, high-precision mirrors that acted like a pair of prescription glasses — dropped (ep656) | Mission Files | Follow-up to ep510, which broke out (1,241 views in 12 h, 5.2x the median) |
| 2026-12-03 | Abell 35 (1966): a ghostly planetary nebula that is being physically abandoned by its own star — dropped (ep569) | Space Got Weird | Featured in NASA's APOD for December 2, 2026, highlighting its bizarre star-nebula separation. |
| 2026-12-03 | T Coronae Borealis (1946): a 'Blaze Star' that is currently priming for a massive, naked-eye explosion — done (ep568) | The Universe Is Terrifying | Highly trending as astronomers track a pre-eruption dip signaling an imminent nova event. |
| 2026-12-04 | NGC 6164 (2024): a glowing nebula dubbed the 'Dragon's Egg' that was blasted into space when a massive star swallowed its sibling — dropped (ep576) | Space Got Weird | Featured on NASA's Astronomy Picture of the Day as 'The Dragon's Egg' |
| 2026-12-05 | MESSENGER (2004): survived 800-degree solar heat behind a ceramic cloth shield to discover billions of tons of water ice on scorching Mercury — done (ep578) | Mission Files | Featured on NASA's Astronomy Picture of the Day highlighting the spacecraft's historic orbital mission at Mercury. |
| 2026-12-08 | Carina Nebula (1751): a massive stellar nursery four times larger than Orion where supergiant stars carve out light-years-tall dust pillars — done (ep599) | Scale Breaker | NASA's Roman Space Telescope just released its first images, including a massive billion-pixel mosaic of the Carina Nebula Complex. |
| 2026-12-08 | Large Magellanic Cloud (964): a satellite galaxy orbiting the Milky Way that is doomed to be completely cannibalized by our own galaxy — dropped (ep648) | The Universe Is Terrifying | NASA's Roman Space Telescope released new calibration images capturing blinking variable stars across the Large Magellanic Cloud. |
| 2026-12-09 | Gaia (spacecraft) (2013): a billion-star surveyor with optics so absurdly sharp it can measure the width of a human hair from 600 miles away — dropped (ep587) | Scale Breaker | Featured on NASA's Astronomy Picture of the Day after detecting thousands of candidate exoplanets. |
| 2026-12-09 | Nancy Grace Roman (1959): NASA's first female executive was told women had no future in astronomy before she pioneered the Hubble Space Telescope — done (ep588) | Mission Files | Trending on Wikipedia with nearly 30,000 pageviews in a single day. |
| 2026-12-10 | Chandra X-ray Observatory (1999): its mirrors are polished so extraordinarily smooth that if scaled to the size of Earth, the tallest bump would be under six feet high — done (ep600) | Scale Breaker | NASA's Chandra observatory is in the news after confirming the tightest-orbiting supermassive black hole pair ever discovered in the early universe. |
| 2026-12-11 | Fornax Cluster (1999): astronomers discovered a bizarre class of ultra-compact dwarf galaxies stripped down to their naked cores by cluster gravity — parked (ep605) | Space Got Weird | Featured as NASA's Astronomy Picture of the Day on December 11, 2026. |
| 2026-12-15 | IC 2177 (1785): a 100-light-year bird of cosmic dust carved by a single massive star — dropped (ep621) | Scale Breaker | Featured on NASA's Astronomy Picture of the Day showcasing the detailed wings of the Seagull Nebula. |
| 2026-12-16 | Coalsack Nebula (1499): an ink-black cosmic void so dense that ancient cultures mapped constellations out of its darkness — done (ep620) | Space Got Weird | Hubble released new imagery revealing active star formation hidden inside the Coalsack Nebula. |
| 2026-12-17 | Tire Assault Vehicle (1995): NASA modified a toy RC monster truck with a cordless drill to defuse ticking Space Shuttle tires — dropped (ep618) | Space Got Weird | Trending on English Wikipedia with over 21,000 views in a single day. |
| 2026-12-17 | Terra (satellite) (1999): designed to survive only six years, NASA's flagship Earth monitor operated for nearly twenty-seven before sending its final photo — done (ep622) | Mission Files | In NASA news after transmitting its official parting shot to conclude a historic 27-year mission. |
| 2026-12-21 | Canopus (1964): used by NASA as a cosmic lighthouse to navigate deep space, though early missions were nearly derailed by mistaking floating paint flakes for the star — dropped (ep646) | Mission Files | The star is trending due to interest in the Dune franchise, where it serves as the host star for the planet Arrakis. |
| 2026-12-21 | NGC 1365 (2013): a galaxy whose central supermassive black hole spins at nearly the speed of light, physically dragging the fabric of space-time along with it — done (ep623) | Space Got Weird | Featured as the NASA Astronomy Picture of the Day for December 21, 2026. |
| 2026-12-22 | Lunar Reconnaissance Orbiter (2009): a mission that hacked the Moon's gravity to fly for decades on a single tank of fuel — done (ep650) | Mission Files | NASA just revealed the mission extended its life by decades by using gravity instead of thrusters to steer. |
| 2026-12-22 | Asteroseismology (1960): the study of acoustic oscillations that turn every star in the sky into a giant, singing musical instrument — dropped (ep649) | Space Got Weird | Trending via NASA's Astronomy Picture of the Day featuring the 'songs' of stars revealed by new Gaia data. |
| 2026-12-23 | Winter solstice (1672): the shortest day of the year does not have the earliest sunset — dropped (ep640) | Space Myths, Busted | Trending on Wikipedia with over 69,000 views around the December solstice. |
| 2026-12-24 | NGC 2264 (1784): a cluster of newborn stars whose X-ray emissions form a glowing cosmic Christmas tree — parked (ep658) | Space Got Weird | Featured on NASA APOD for the holiday season. |
| 2026-12-25 | Defense Support Program (1970): secret satellites built to detect nuclear launches revealed dozens of multi-kiloton asteroid explosions detonating in Earth's atmosphere — dropped (ep657) | Near Misses | Trending on Wikipedia with over 33,000 views in a day. |
| 2026-12-29 | Rings of Uranus (1977): they were discovered by accident when a star appeared to 'blink' five times before the planet actually reached it — parked (ep679) | Space Got Weird | It is currently featured on NASA’s Astronomy Picture of the Day. |
| 2026-12-29 | NGC 602 (1826): a star cluster located in a 'galactic wing' that acts as a time capsule, mimicking the primitive conditions of the early universe — parked (ep678) | Scale Breaker | The James Webb Space Telescope released new, high-resolution data on this cluster this week. |
| 2026-12-30 | Manned Maneuvering Unit (1984): NASA's nitrogen-powered spacewalk jetpack was permanently retired after just three missions because letting astronauts drift untethered was deemed too risky — done (ep667) | Mission Files | Trending on English Wikipedia with over 21,000 views in a single day. |
| 2027-01-01 | Quadrantids (1825): one of the year's most intense meteor showers is named after a forgotten constellation that astronomers erased a century ago — parked (ep680) | Space Got Weird | Featured in NASA's January skywatching tips as the premier meteor shower kicking off the new year. |
| 2027-01-01 | Comet Encke (1819): the solar system's fastest-orbiting comet swept past Earth four different times before anyone realized it was the exact same object — parked (ep681) | Space Got Weird | Highlighted in NASA's January skywatching guide as a featured target for backyard observers. |

## Anniversaries (publish on the date, 8 p.m. Eastern)

| Date | Story | Series |
|---|---|---|
| Jan 28 | Space Shuttle Challenger disaster (1986): on Jan 28, NASA's shuttle broke apart 73 seconds into flight after cold weather stiffened a critical rubber seal | Near Misses |
| Jan 1 | Ceres (dwarf planet) (1801): on Jan 1, an astronomer spotted a moving point of light between Mars and Jupiter, discovering the first asteroid and the king of the asteroid belt — parked (ep654) | Scale Breaker |
| Jan 3 | Chang'e 4 (2019): on Jan 3, humanity made its first soft landing on the far side of the Moon, carrying a mini-biosphere that sprouted the first plant seeds on another world — done (ep660) | Mission Files |
| Jan 10 | Project Diana (1946): on Jan 10, scientists bounced radar signals off the Moon for the first time, opening the era of radar astronomy | Mission Files |
| Jan 11 | Titania (moon) (1787): on Jan 11, astronomer William Herschel discovered Titania and Oberon, the first two moons ever found orbiting the ice giant Uranus | Scale Breaker |
| Jan 15 | Hubble Deep Field (1996): on Jan 15, astronomers revealed a photo of a dark, empty speck of sky that contained over 3,000 ancient galaxies | Scale Breaker |
| Jan 16 | NASA Astronaut Group 8 (1978): on Jan 16, NASA announced its landmark ' Thirty-Five New Guys' astronaut class, selecting its first female and minority space travelers | Mission Files |
| Jan 18 | Soyuz 5 (1969): on Jan 18, a cosmonaut survived a terrifying nose-first reentry when his service module failed to separate before atmospheric braking | Near Misses |
| Jan 22 | Apollo 5 (1968): on Jan 22, the Apollo lunar module made its first uncrewed spaceflight, nearly failing when guidance software shut down the engine until ground controllers manually took over | Mission Files |
| Jan 24 | Voyager 2 (1986): on Jan 24, humanity made its first and only close encounter with Uranus, discovering that its magnetic field was knocked completely lopsided | Mission Files |
| Jan 24 | Kosmos 954 (1978): on Jan 24, a nuclear-powered Soviet satellite reentered over Canada, scattering radioactive wreckage across thousands of square miles | The Universe Is Terrifying |
| Jan 25 | Clementine (spacecraft) (1994): on Jan 25, NASA launched a mission that found the first evidence of water ice at the Moon's poles | Mission Files |
| Jan 26 | Ranger 3 (1962): on Jan 26, NASA launched a probe to crash-land an instrument capsule on the Moon, but a guidance system failure made it miss the entire lunar surface by 22,000 miles | Near Misses |
| Jan 27 | Apollo 1 (1967): on Jan 27, a flash fire swept through the command module during a launchpad test, taking the lives of three astronauts and forcing NASA to rebuild the spacecraft | Near Misses |
| Jan 31 | Explorer 1 (1958): on Jan 31, America launched its first satellite, which accidentally discovered the Van Allen radiation belts when intense cosmic radiation overloaded its Geiger counter to zero | Mission Files |
| Jan 31 | Ham (chimpanzee) (1961): on Jan 31, the first hominid in space survived a runaway rocket boost and flooded capsule landing to prove humans could fly | Near Misses |
| Feb 2 | Kepler space telescope (2011): on Feb 2, NASA announced the observatory's first bounty of over 1,200 candidate worlds, proving that planets outnumber stars across the galaxy | Scale Breaker |
| Feb 3 | Luna 9 (1966): on Feb 3, humanity achieved the first soft landing on the Moon, disproving fears that spacecraft would sink into deep lunar dust | Mission Files |
| Feb 5 | Apollo 14 (1971): on Feb 5, a jammed landing radar nearly forced astronauts to abort their lunar descent until ground control bypassed the radar switch just 18,000 feet above the Moon | Near Misses |
| Feb 6 | Falcon Heavy test flight (2018): on Feb 6, a commercial rocket hurled an electric sports car into deep space carrying a dummy astronaut with a David Bowie track on continuous loop | Space Got Weird |
| Feb 7 | STS-41-B (1984): on Feb 7, Bruce McCandless stepped out of the shuttle with no safety tether, becoming the first human satellite floating free in space | Mission Files |
| Feb 8 | Allende meteorite (1969): on Feb 8, a massive fireball exploded over Mexico, scattering rocks containing stardust older than our own Sun | Scale Breaker |
| Feb 11 | First observation of gravitational waves (2016): on this day, scientists announced the detection of ripples in spacetime from two colliding black holes | Mission Files |
| Feb 12 | NEAR Shoemaker (2001): on this day, a spacecraft designed only to orbit an asteroid made a surprise landing and survived | Mission Files |
| Feb 14 | Pale Blue Dot (1990): on Feb 14, Voyager 1 turned its cameras back toward Earth from 3.7 billion miles away to snap a photo where our planet appears as a single tiny pixel | Scale Breaker |
| Feb 17 | Vanguard 2 (1959): on Feb 17, humanity launched its very first weather satellite into orbit, though unstable satellite wobble blurred most of its early climate photos | Mission Files |
| Feb 18 | Discovery of Pluto (1930): on Feb 18, astronomer Clyde Tombaugh discovered Pluto by comparing photographic plates taken at Lowell Observatory | Mission Files |
| Feb 19 | Mir (1986): the Soviet Union launched the core module of Mir, creating humanity's first continuously inhabited long-term modular space station | Mission Files |
| Feb 20 | Mercury-Atlas 6 (1962): on Feb 20, a faulty sensor made NASA fear John Glenn's heat shield was loose, forcing him to reenter in a ball of fire strapped to his retro-pack | Near Misses |
| Feb 21 | Operation Burnt Frost (2008): on Feb 21, the US military launched a missile into space to obliterate a dead spy satellite packed with half a ton of toxic hydrazine before it hit Earth | Near Misses |
| Dec 3 | Pioneer 10 (1973): on this day, Pioneer 10 made the first close flyby of Jupiter, braving lethal radiation to send back close-up images of the Great Red Spot — parked (ep514) | Mission Files |
| Dec 3 | Mars Polar Lander (1999): NASA lost contact with the probe during descent after a sensor mistakenly triggered engine shutdown early — done (ep515) | Mission Files |
| Dec 4 | Mars Pathfinder (1996): on this day, NASA launched a mission that used giant airbags to bounce across the Martian surface like a ball — done (ep516) | Mission Files |
| Dec 4 | Gemini 7 (1965): on Dec 4, NASA launched two astronauts on a harrowing 14-day endurance mission trapped inside a cockpit the size of a driver's seat — parked (ep517) | Mission Files |
| Dec 6 | Vanguard TV-3 (1957): on Dec 6, America's televised answer to Sputnik rose just four feet off the ground before bursting into a catastrophic launchpad fireball — dropped (ep518) | Mission Files |
| Dec 7 | Apollo 17 (1972): on Dec 7, NASA launched humanity's final Apollo moon mission, carrying Harrison Schmitt, the first and only professional geologist to walk on the Moon — done (ep529) | Mission Files |
| Dec 8 | SpaceX COTS Demo Flight 1 (2010): on Dec 8, SpaceX became the first private company to launch a spacecraft into orbit and recover it intact from the ocean — parked (ep541) | Mission Files |
| Dec 10 | Voyager 2 (2018): on Dec 10, Voyager 2 crossed the heliopause into interstellar space with its working plasma instrument intact, giving scientists their first direct look at deep space particle flow — done (ep565) | Mission Files |
| Dec 14 | Apollo 17 (1972): Gene Cernan left his daughter's initials traced in the lunar dust before stepping off the Moon on humanity's last Apollo spacewalk — done (ep579) | Mission Files |
| Dec 14 | Mariner 2 (1962): on Dec 14, Mariner 2 flew past Venus, completing humanity's first successful planetary encounter — done (ep580) | Mission Files |
| Dec 15 | Gemini 6A (1965): on Dec 15, NASA pulled off the first crewed spacecraft rendezvous, maneuvering within one foot of another capsule at 17,000 mph — dropped (ep582) | Near Misses |
| Dec 15 | Venera 7 (1970): on Dec 15, the Soviet probe made the first successful soft landing on another planet, surviving Venus's intense heat to beam back data — parked (ep583) | Mission Files |
| Dec 19 | Apollo 17 (1972): on Dec 19, humanity's final lunar crew splashed down safely in the Pacific Ocean, officially bringing the Apollo moon program to an end — done (ep603) | Mission Files |
| Dec 21 | Apollo 8 (1968): on this day, the first humans to ever leave Earth orbit entered lunar gravity and broadcast Christmas Eve from space — done (ep606) | Mission Files |
| Dec 21 | Apollo 8 (1968): on Dec 21, NASA launched Apollo 8, sending the first human crew beyond Earth orbit toward the Moon — done (ep607) | Mission Files |
| Dec 25 | James Webb Space Telescope (2021): on Christmas Day, NASA launched a $10 billion observatory into deep space to look back to the beginning of time — done (ep624) | Mission Files |
| Dec 27 | Allan Hills 84001 (1984): on Dec 27, scientists found a meteorite from Mars in Antarctica that later launched a global debate over alien microfossils — done (ep625) | Space Got Weird |
| Dec 27 | Johannes Kepler (1571): he discovered that planets don't move in perfect circles, but in 'squashed' ovals called ellipses — parked (ep626) | Space Myths, Busted |
| Dec 28 | Neptune (1612): on Dec 28, Galileo recorded Neptune in his notebook, but mistook the distant planet for a faint star — done (ep627) | Space Got Weird |
| Dec 30 | Edwin Hubble (1924): on this day, the astronomer officially proved that the 'nebula' Andromeda was actually an entire galaxy outside our own — done (ep634) | Scale Breaker |
| Dec 30 | Cassini–Huygens (2000): on this day, the probe used Jupiter’s massive gravity to slingshot toward Saturn, capturing the most detailed photos of the gas giant ever taken — done (ep635) | Mission Files |
| Jan 1 | 486958 Arrokoth (2019): on Jan 1, NASA's New Horizons probe flew past a primitive contact binary four billion miles away, revealing a celestial world shaped like a snowman — parked (ep655) | Space Got Weird |
| Jan 2 | Luna 1 (1959): on Jan 2, humanity launched the first probe meant to strike the Moon, but a timing glitch made it miss and become the first craft to orbit the Sun — parked (ep659) | Near Misses |
| Jan 4 | Spirit (rover) (2004): on Jan 4, NASA's Spirit rover slammed onto Mars wrapped in protective airbags, surviving a mission that lasted 20 times longer than intended — parked (ep661) | Mission Files |
| Jan 5 | Eris (dwarf planet) (2005): on this day, astronomers discovered a world so massive it challenged Pluto's status, eventually leading to its demotion as a planet — done (ep662) | Space Got Weird |
| Jan 6 | Lunar Prospector (1998): on Jan 6, NASA launched a polar orbiter that confirmed massive deposits of water ice hidden inside the permanently shadowed craters of the Moon — done (ep663) | Mission Files |
| Jan 7 | Galilean moons (1610): Galileo discovered four moons orbiting Jupiter, proving not everything revolved around Earth — parked (ep672) | Space Got Weird |
| Jan 14 | Huygens (spacecraft) (2005): on Jan 14, ESA's lander touched down on Saturn's moon Titan, revealing liquid methane rivers 800 million miles away | Mission Files |
| Jan 15 | New Horizons (2006): the mission to Pluto launched toward the outer solar system | Mission Files |
| Jan 15 | Stardust (spacecraft) (2006): on Jan 15, NASA's Stardust capsule parachuted back to Earth carrying humanity's first pristine sample of comet dust | Mission Files |
| Jan 15 | Lunokhod 2 (1973): on Jan 15, a Soviet lunar rover landed on the Moon and drove 37 kilometers, setting an off-world distance record that stood for 40 years | Mission Files |
| Jan 19 | New Horizons (2006): on this day, NASA launched the fastest-ever spacecraft carrying a small container of the ashes of the man who discovered Pluto | Mission Files |
| Jan 20 | Planet Nine (2016): on Jan 20, astronomers published mathematical evidence pointing to a massive ninth planet hiding in the deep fringes of our solar system | Scale Breaker |
| Jan 25 | Opportunity (rover) (2004): on Jan 25, NASA's Opportunity rover landed on Mars inside a small crater, making a cosmic hole-in-one | Mission Files |
| Oct 29 | 951 Gaspra (1991): became the first asteroid ever visited by a spacecraft when Galileo flew past it on this day — parked (ep217) | Mission Files |
| Nov 3 | Mariner 10 (1973): the first mission to use a "gravity assist," stealing momentum from Venus to reach Mercury — done (ep252) | Mission Files |
| Nov 8 | 2005 YU55 (2011): on this day, a giant 1,200-foot asteroid swept past Earth inside the orbit of the Moon, close enough to be tracked with commercial radar — parked (ep271) | Near Misses |
| Nov 9 | Apollo 4 (1967): the first launch of the Saturn V rocket was so loud its shockwaves shook buildings and shattered windows miles away — parked (ep282) | Scale Breaker |
| Nov 11 | SN 1572 (1572): on this day, Tycho Brahe spotted a 'new star' so bright it cast shadows, shattering the ancient belief that the heavens were unchanging — parked (ep343) | Space Myths, Busted |
| Nov 12 | Philae (spacecraft) (2014): the first probe to land on a comet bounced twice after its harpoons failed, landing in a dark shadow — parked (ep354) | Mission Files |
| Nov 13 | Mariner 9 (1971): on this day, Mariner 9 became the first spacecraft to orbit another planet, arriving at Mars during a planet-wide dust storm — done (ep365) | Mission Files |
| Nov 13 | 2020 VT4 (2020): an asteroid skimmed just 230 miles above Earth's surface on this day, flying closer than the International Space Station — parked (ep366) | Near Misses |
| Nov 13 | WT1190F (2015): an unknown piece of deep-space debris on a collision course with Earth burned up over the Indian Ocean and was identified as lost Apollo-era hardware — parked (ep368) | Space Got Weird |
| Nov 14 | 90377 Sedna (2003): discovered on this day, this freezing dwarf planet has an orbit so distant it takes over 11,000 years to circle the Sun once — parked (ep372) | Scale Breaker |
| Nov 15 | Buran (spacecraft) (1988): the Soviet Union's only shuttle flew to orbit and landed entirely on autopilot — parked (ep382) | Mission Files |
| Nov 15 | Kosmos 1408 (2021): a Russian anti-satellite missile test blasted this defunct satellite into over 1,500 pieces of shrapnel, forcing astronauts on the International Space Station to shelter in their escape capsules — parked (ep383) | Near Misses |
| Nov 17 | Lunokhod 1 (1970): the world's first robotic rover landed on the Moon on this day, steered by operators on Earth using joysticks across a frustrating 3-second delay — done (ep395) | Space Got Weird |
| Nov 20 | Edwin Hubble (1889): the astronomer who proved the universe is expanding was also a champion heavyweight boxer once offered a shot at the world title — done (ep412) | Space Got Weird |
| Nov 20 | Zarya (1998): the first module of the International Space Station launched into orbit on this day, beginning decades of continuous human presence in space — done (ep413) | Mission Files |
| Nov 26 | Mars Science Laboratory (2011): on Nov 26, NASA launched the Curiosity rover, which used a first-of-its-kind "sky crane" to land on the Martian surface — parked (ep448) | Mission Files |
| Nov 27 | Mars 2 (1971): the Soviet lander became the first human-made object to reach Mars on this day, crashing into the red planet after its parachute failed — done (ep460) | Mission Files |
| Nov 28 | Mariner 4 (1964): the first probe to send back close-up photos of Mars, revealing a dead, cratered moon-like world that shattered dreams of Martian civilizations — done (ep472) | Mission Files |
| Nov 28 | PSR B1919+21 (1967): the first discovered pulsar flashed with such unnatural precision that astronomers initially cataloged the signal as Little Green Men 1 — dropped (ep473) | Space Got Weird |
| Dec 2 | Solar and Heliospheric Observatory (1995): designed to monitor the Sun, this spacecraft accidentally became history's greatest comet finder with over 5,000 discoveries — parked (ep507) | Space Got Weird |
| Dec 2 | Mars 3 (1971): the first probe to make a soft landing on Mars transmitted data for only 14.5 seconds before mysteriously cutting out forever — parked (ep508) | Mission Files |
| Dec 2 | STS-61 (1993): astronauts conducted a record five spacewalks to repair the blurry optics of the Hubble Space Telescope — done (ep510) | Mission Files |
| Dec 6 | Hayabusa2 (2020): on this day, the spacecraft successfully returned pristine capsule samples from asteroid Ryugu back to Earth — done (ep519) | Mission Files |
| Dec 07 | Apollo 17 (1972): the final crewed flight to the Moon, whose astronauts snapped the iconic whole-Earth Blue Marble photograph — done (ep530) | Mission Files |
| Dec 7 | Galileo (spacecraft) (1995): dropped a probe directly into Jupiter's atmosphere that survived 1,000-degree heat and crushing pressures before being vaporized — parked (ep531) | Mission Files |
| Dec 14 | Mariner 2 (1962): the first successful mission to another planet proved Venus was a 900-degree hellscape, shattering myths of it being a tropical paradise — done (ep581) | Mission Files |
| Dec 24 | Apollo 8 (1968): on Christmas Eve, the first humans to orbit the Moon captured the "Earthrise" photo that forever changed how we see our home — done (ep614) | Mission Files |
| Oct 1 | NASA (1958): at the peak of its Apollo program, an estimated 5% of the entire American workforce contributed to it in some capacity — done (ep002) | Mission Files |
| Oct 4 | Sputnik 1 (1957): the "Sputnik" most people saw crossing the night sky was really its 85-foot rocket stage; the satellite was barely visible — parked (ep003) | Mission Files |
| Oct 7 | Luna 3 (1959): its first photos of the Moon's far side were shot on American film the Soviets salvaged from downed US spy balloons — done (ep004) | Mission Files |
| Oct 10 | Outer Space Treaty (1967): the law of space bans nuclear weapons in orbit and forbids any nation from claiming the Moon — done (ep033) | Space Got Weird |
| Oct 15 | Oh-My-God particle (1991): one subatomic particle hit Earth's atmosphere with the energy of a baseball thrown at about 63 mph — parked (ep091) | The Universe Is Terrifying |
| Oct 19 | 1I/ʻOumuamua (2017): the first known visitor from another star system sped up as it left, with no visible tail — parked (ep134) | Space Got Weird |
| Oct 21 | Orionids: the shooting stars peaking tonight are crumbs shed by Halley's Comet — done (ep146) | Space Myths, Busted |
| Oct 22 | Venera 9 (1975): the first photo ever taken on the surface of another planet came from Venus — parked (ep155) | Mission Files |
| Oct 24 | V-2 rocket (1946): a captured rocket took the first-ever photo of Earth from space, showing the planet's curve from 65 miles up — done (ep174) | Mission Files |
| Oct 29 | STS-95 (1998): John Glenn went back to space at 77, 36 years after his first orbit — parked (ep218) | Mission Files |
| Oct 31 | 2015 TB145 (2015): a skull-shaped asteroid flew past Earth on Halloween — parked (ep241) | Near Misses |
| Nov 2 | Expedition 1 (2000): since this crew moved in, the space station has had people aboard every single day — done (ep251) | Mission Files |
| Nov 3 | Laika (1957): the first animal to orbit Earth; the truth about how she died only came out in 2002 — done (ep253) | Mission Files |
| Nov 9 | Carl Sagan (1934): the astronomer famous for billions and billions never actually said it on Cosmos — parked (ep283) | Space Myths, Busted |
| Nov 14 | Apollo 12 (1969): lightning struck the rocket twice in its first minute, and the mission flew on — done (ep373) | Near Misses |
| Nov 16 | Arecibo message (1974): humanity beamed a picture message at a star cluster 25,000 light-years away — done (ep391) | Space Got Weird |
| Nov 17 | Leonids (1833): a meteor storm so intense it launched the science of meteors — done (ep396) | Space Got Weird |
| Nov 20 | International Space Station (1998): its first piece launched this day; NASA is paying SpaceX up to $843 million for a craft to steer it into the ocean — done (ep414) | Mission Files |
| Nov 26 | InSight (2018): its heat probe spent two years trying to dig into Mars and never got deep enough — dropped (ep449) | Mission Files |
| Nov 30 | Sylacauga (meteorite) (1954): after a meteorite hit a woman napping on her couch, her landlord claimed it, and her family paid $500 for the rock — done (ep495) | Space Got Weird |

## Backlog

### The Universe Is Terrifying

- Boötes Void (1981): a hole in space holding just 60 galaxies where about 2,000 would be expected — dropped (ep039)
- Sagittarius A* (1974): the black hole at the center of our galaxy weighs about four million Suns, and we photographed it in 2022 — done (ep008)
- Magnetar (1979): a dead star whose magnetic field would be lethal from 1,000 kilometers away — done (ep049)
- HD 189733 b (2005): a deep-blue planet where it may rain glass sideways in 5,400 mph winds — dropped (ep336)
- Great Attractor: an unseen mass pulling our galaxy and thousands of others toward it, hidden behind the Milky Way's glare — done (ep032)
- Kessler syndrome (1978): one collision in orbit could start a chain reaction of debris that closes some orbits for generations — dropped (ep157)
- WR 104: a pinwheel-shaped star system that could end in a gamma-ray burst, once feared to be pointed at Earth — done (ep055)
- Rogue planet (2011): billions of planets may drift through the Milky Way in total darkness, with no star at all — dropped (ep187)
- Spaghettification: a small black hole would stretch you like a noodle, but falling into a giant one you might cross the edge in one piece — dropped (ep068)
- Andromeda–Milky Way collision (2025): a new study found the famous galactic crash is closer to a coin flip than a certainty — done (ep071)
- R Coronae Borealis (1783): a star that acts like a reverse variable star, regularly fading to near invisibility as it chokes on its own soot — dropped (ep220)
- 3C 273 (1963): the first identified quasar, it is 4 trillion times brighter than the Sun but 2.4 billion light-years away — done (ep023)
- Hypervelocity star (2005): stars being flung out of the Milky Way at millions of miles per hour, doomed to wander intergalactic space alone — done (ep097)
- Hanny's Voorwerp (2007): a galaxy-sized green structure that is actually a light "echo" from a quasar that died 100,000 years ago — done (ep109)
- Abell 2261 (2012): a galaxy whose central supermassive black hole—one of the largest ever found—has mysteriously vanished — done (ep117)
- OGLE-2011-BLG-0462 (2022): the first confirmed rogue stellar-mass black hole detected wandering completely alone and invisible through our galaxy — dropped (ep233)
- False vacuum decay: a hypothetical cosmic catastrophe where a bubble of true vacuum could expand at the speed of light, rewriting the laws of physics and erasing our universe instantly — done (ep078)
- V404 Cygni (1989): a black hole system that suddenly wakes up every few decades to shoot relativistic plasma jets — dropped (ep319)
- Swift J1644+57 (2011): a dormant supermassive black hole ripped a star apart and fired a relativistic jet of X-rays directly at Earth — done (ep130)
- ASASSN-15lh (2015): a cosmic explosion that shone twenty times brighter than our entire galaxy combined, blasting out more energy than the Sun will in its lifetime — dropped (ep307)
- Barnard 68 (1919): a molecular cloud of freezing cosmic dust so dense it creates an ink-black void that looks like a hole in the universe — dropped (ep286)
- Tidal disruption event (1975): when a star wanders too close to a supermassive black hole, gravitational forces shred it into a blinding stream of stellar debris — dropped (ep144)
- Comet West (1976): a dazzling sungrazer that split into four pieces and was bright enough to be seen in broad daylight — dropped (ep331)
- Black widow pulsar (1988): a hyper-spinning dead star blasts its companion star with a relativistic particle beam, slowly vaporizing it down to nothing — dropped (ep322)
- GRB 221009A (2022): the brightest cosmic explosion ever recorded blinded space telescopes and physically warped Earth's upper atmosphere from two billion light-years away — dropped (ep342)
- SGR 1806-20 (2004): a starquake on a magnetar 50,000 light-years away blasted out more energy in a tenth of a second than the Sun emits in 150,000 years — done (ep181)
- Kilonova (2017): the violent collision of two neutron stars that ripples spacetime and forges thousands of Earth-masses worth of pure gold and platinum — done (ep191)
- Cygnus X-1 (1964): the first confirmed black hole is actively tearing away superheated gas from a blue supergiant companion at half the speed of light — dropped (ep376)
- Vela Pulsar (1968): a dead star spinning 11 times a second that shoots a violent jet of superheated plasma through space while glitching its spin rate — done (ep226)
- Thorne–Żytkow object (1977): a bizarre hybrid star that hides a dead neutron star core inside its red giant body — dropped (ep404)
- GRB 080319B (2008): a dying star 7.5 billion light-years away exploded with such fury it could be seen from Earth with the naked eye — done (ep346)
- Cassiopeia A (1947): the youngest known supernova remnant in the Milky Way, whose exploded star turned itself completely inside out as it died — dropped (ep479)
- Dark flow (2008): a mysterious, unseen force pulling hundreds of galaxy clusters toward a single point outside the observable universe — dropped (ep294)
- Space Shuttle Columbia disaster (2003): a piece of foam debris caused a hole in the wing that led to the shuttle's destruction during its return to Earth — done (ep417)
- Betelgeuse (2019): the famous red supergiant suddenly dimmed because it blew out a massive dust cloud that blocked its own light — done (ep451)
- Betelgeuse (2020): if this giant red star exploded today, it would shine as bright as a half-moon and cast visible shadows on Earth for weeks — done (ep483)
- Heat death of the universe: in the far future, all stars will die and even black holes will evaporate, leaving the universe completely dark forever — dropped (ep500)
- Future of Earth (1950): in about one billion years, the steadily brightening Sun will evaporate all of Earth's oceans and scorch the planet long before the star becomes a red giant — done (ep406)
- Sagittarius A* (2020): violent magnetic flaring around our central black hole accelerates subatomic particles to nearly the speed of light — done (ep425)
- Supermassive black hole (2024): the supermassive black hole at the center of the Milky Way is spinning so fast it warps space into a cosmic funnel — done (ep573)
- Voyager 1 (2012): as the probe entered interstellar space, it detected an eerie, low-frequency hum vibrating through deep space plasma — done (ep466)
- Supermassive black hole (2017): astronomers detected a rogue black hole weighing millions of Suns being violently kicked out of its host galaxy at 5 million mph — done (ep584)
- Rings of Saturn (2018): Cassini revealed that Saturn's rings are actively draining into the planet through a magnetic rain of ice, destined to vanish completely in under 300 million years — done (ep651)
- Chicxulub crater (1978): the asteroid strike that ended the dinosaurs unleashed a 300-foot megatsunami and heated Earth's atmosphere into a radiant oven — parked (ep668)

### Scale Breaker

- TON 618: a black hole estimated at roughly 40.7 billion Suns, first catalogued in 1957 as a faint blue star — dropped (ep150)
- Stephenson 2 DFK 1 (1990): a star so big that, put where the Sun is, it would swallow Saturn's orbit — dropped (ep067)
- UY Scuti (1860): crowned the biggest known star, then it shrank when astronomers remeasured its distance — done (ep201)
- Laniakea Supercluster (2014): our galaxy turned out to be one of about 100,000 in a supercluster only mapped in 2014 — done (ep048)
- Hercules–Corona Borealis Great Wall (2013): a structure about 10 billion light-years long, possibly too big for our models of the universe — dropped (ep193)
- Observable universe: 93 billion light-years across, though the universe is only 13.8 billion years old — done (ep175)
- Pale Blue Dot (1990): Earth fills just 0.12 of one pixel, and the beam of light it sits in is sunlight glinting off the camera itself — done (ep186)
- Voyager 1 (1977): to work around a failed memory chip in 2024, engineers deleted its old Jupiter code, because its total memory is only 68 kilobytes — dropped (ep148)
- Olympus Mons (1971): standing near its summit you wouldn't know you were on a mountain; its slope runs past a horizon just 3 kilometers away — done (ep013)
- Neutron star (1967): a teaspoon of it would weigh about 900 times as much as the Great Pyramid of Giza — done (ep030)
- Proxima Centauri (1915): the nearest star to the Sun, yet Voyager 1 would need 73,775 years to get there — dropped (ep166)
- IC 1101 (1790): a galaxy six million light-years wide that could fit 50 Milky Ways inside it — done (ep079)
- Eridanus Supervoid (2004): a region of space spanning a billion light-years that contains almost no matter and no galaxies — dropped (ep230)
- Great White Spot (1876): a periodic storm on Saturn so massive it wraps around the entire planet until it hits its own tail — done (ep105)
- Lunar distance: every other planet in the solar system can fit in the gap between the Earth and the Moon with room to spare — dropped (ep076)
- Boomerang Nebula (1980): the coldest place in the natural universe, colder than the background glow of the Big Bang — done (ep095)
- El Gordo (galaxy cluster) (2012): a colossal collision of two galaxy clusters that weighs about three quadrillion times more than our Sun — done (ep120)
- Giant Arc (2021): a crescent of galaxies 3.3 billion light-years long that is so massive it challenges our basic understanding of cosmology — done (ep111)
- Barnard's Star (1916): the fastest-moving star in our night sky, crossing a moon-width every 180 years — dropped (ep288)
- Tarantula Nebula (1751): a star nursery so intensely luminous that if it were at Orion's distance, it would cast visible shadows at night — dropped (ep317)
- Alcyoneus (galaxy) (2022): a colossal radio galaxy spanning 16 million light-years, making it more than 150 times wider than the Milky Way — done (ep349)
- Valles Marineris (1971): a Martian canyon system that would stretch across the entire continental United States, plunging four times deeper than the Grand Canyon — dropped (ep304)
- Solar wind (1958): a relentless stream of charged particles tearing through the solar system at a million miles per hour — dropped (ep291)
- Parker Solar Probe (2018): the fastest human-made craft in history plunges through the Sun's blistering outer atmosphere at over 400,000 miles per hour — done (ep161)
- R136a1 (2010): the most massive known star is over 200 times heavier than the Sun and shines millions of times brighter, burning so violently it will destroy itself completely — dropped (ep182)
- VY Canis Majoris (1801): a red hypergiant star so monstrously vast that a commercial passenger jet flying around its equator would take over 1,100 years to make a single trip — dropped (ep306)
- Messier 87 (1918): an enormous elliptical galaxy containing trillions of stars whose central supermassive black hole fires a relativistic plasma jet over 5,000 light-years into deep space — done (ep198)
- Perseus Cluster (2002): sound waves ripple through hot gas around a supermassive black hole, creating a cosmic hum 57 octaves below middle C — done (ep205)
- Pistol Star (1990): a hypergiant star shrouded in cosmic dust that radiates as much energy in twenty seconds as the Sun produces in an entire year — done (ep214)
- Phoenix Cluster (2010): an colossal galaxy cluster creating over 700 stars a year with a central black hole weighing 58 billion Suns — dropped (ep375)
- Sloan Great Wall (2003): a colossal thread of galaxies spanning 1.37 billion light-years across the cosmos — dropped (ep243)
- Shapley Supercluster (1930): a colossal concentration of over 8,000 galaxies that exerts a gravitational pull powerful enough to haul our entire Milky Way toward it — done (ep482)
- Huge-LQG (2013): a structure of 73 quasars so vast it spans four billion light-years and breaks the basic cosmological rules of universe uniformity — done (ep499)
- Coma Cluster (1933): a massive city of thousands of galaxies whose missing invisible mass provided the very first evidence for dark matter — done (ep347)
- Lyman-alpha blob (2000): enormous clouds of glowing gas, some of the largest objects in the universe, that are ten times larger than the Milky Way — done (ep484)
- CfA2 Great Wall (1989): a colossal sheet of galaxies over 500 million light-years long that was the largest structure in the universe when discovered — dropped (ep552)
- Oort cloud (1950): a colossal shell of icy objects that is so far away it takes sunlight over a year to reach its outer edge — done (ep260)
- Great Red Spot (1831): this massive storm on Jupiter is currently shrinking, but it is still large enough to swallow the entire Earth — dropped (ep461)
- Earth (1970): the brilliant pale blue dot that is invisible from beyond our solar system without special optics — done (ep356)
- Rings of Saturn (1659): despite spanning over 170,000 miles wide, Saturn's main rings are razor-thin, averaging just 30 feet in thickness — dropped (ep474)
- Jupiter (1979): Jupiter's invisible magnetosphere is so vast that if visible from Earth, it would look twice as large as the full Moon — done (ep380)
- Milky Way (2020): our home galaxy contains over 100 billion planets, meaning alien worlds outnumber stars in the night sky — done (ep384)
- International Space Station (1998): spanning 356 feet across, the space station is larger than an American football field and weighs over 900,000 pounds — done (ep386)
- Sirius (1862): the brightest star in the night sky is orbited by a white dwarf star so dense that one cubic inch of it weighs over a ton — done (ep389)
- Andromeda Galaxy (2015): Andromeda's gigantic halo of hot gas is so immense that it is already physically touching the Milky Way — dropped (ep393)
- Fermi bubbles (2010): two gargantuan bubbles of high-energy gamma rays extend 25,000 light-years above and below the center of the Milky Way — dropped (ep496)
- Solar System: if the Sun were the size of a white blood cell, the Milky Way galaxy would be roughly the size of the continental United States — dropped (ep525)
- Intergalactic space: the voids between galaxies are so empty that there is often only one single atom of matter per cubic meter — dropped (ep534)
- Neptune (2011): the ice giant completed its very first full orbit around the Sun since its human discovery in 1846, taking 165 Earth years to circle once — dropped (ep532)
- Jupiter (1610): Jupiter is so massive that every other planet in the solar system combined could fit inside it twice over — dropped (ep527)
- Sagittarius A* (2022): our galaxy's supermassive black hole contains four million solar masses packed into a space that could fit inside Mercury's orbit — done (ep423)
- Moon (1969): Earth's Moon is so disproportionately large that it dwarfs Pluto and is wider than all other inner solar system moons combined — done (ep442)
- Pluto (1930): despite being famous worldwide as a planet for 76 years, Pluto's total surface area is smaller than the country of Russia — dropped (ep559)
- Messier 87 (2019): the first-ever photo of a black hole revealed a ring of light so colossal it could swallow our entire solar system — done (ep450)
- Betelgeuse (2022): the iconic red supergiant is so vast that if swapped with our Sun, its surface would swallow the orbit of Jupiter — done (ep566)
- White dwarf (1910): when our Sun dies, it will shrink into a dead core so dense that a single sugar cube of its matter would weigh over a ton — dropped (ep456)
- Great Red Spot (2019): Jupiter's iconic planetary storm is not just wide, but plunges over 200 miles deep into the gas giant's atmosphere — dropped (ep575)
- Rings of Saturn (2004): Cassini revealed Saturn's iconic rings contain mountain-sized ice chunks that constantly smash and reform — done (ep467)
- Atmosphere of Earth (1946): if Earth were a standard desktop globe, the entire layer of air that supports all life would be thinner than a single coat of spray-on varnish — dropped (ep477)
- Solar System (2006): the Sun contains 99.86 percent of all mass in our solar system, leaving all eight planets and millions of asteroids to share what tiny fraction remains — dropped (ep590)
- International Space Station (1998): orbiting Earth at 17,500 miles per hour, astronauts aboard the space station experience 16 sunrises and 16 sunsets every 24 hours — done (ep491)
- Voyager 1 (1998): became the most distant human-made object in history, overtaking Pioneer 10 while traveling over 38,000 miles per hour relative to the Sun — done (ep586)
- Solar eclipse: the Sun is roughly 400 times wider than the Moon and 400 times farther away, creating a near-perfect cosmic matching size in our sky — done (ep504)
- Nereid (moon) (1989): Neptune's moon has such an elongated orbit that its distance from the planet swings by over five million miles every single loop — done (ep643)
- Observable universe (2024): there are an estimated two trillion galaxies in space, meaning there are more galaxies than grains of sand on Earth — done (ep548)
- Saturn V (1967): burning 20 tons of propellant every single second at liftoff, this Moon rocket unleashed more raw power than 85 Hoover Dams combined — done (ep572)
- Orion Nebula (1610): a stellar nursery 24 light-years across that packs enough dense gas and cosmic dust to build over 2,000 stars like our Sun — done (ep577)
- Heliosphere (1977): our Sun inflates a colossal magnetic shield around the entire solar system that blocks deadly deep-space cosmic rays — dropped (ep591)
- Moon (1969): despite dominating our night sky, the Moon's entire diameter is actually narrower than the United States from coast to coast — done (ep630)
- Speed of light (1676): despite being the universe's ultimate speed limit at 186,000 miles per second, light moves so agonizingly slow on cosmic scales that talking to Mars takes up to twenty minutes — parked (ep638)
- Helium (1868): the second most common element in the universe was actually discovered in the Sun's atmosphere decades before it was found on Earth — done (ep641)
- Moon (1969): laser reflectors left behind by Apollo astronauts proved the Moon is steadily spiraling away from Earth at 1.5 inches every year — done (ep665)
- Comet Hale–Bopp (1995): a gargantuan comet nucleus 37 miles wide that remained visible to the naked eye for a record 18 consecutive months — parked (ep674)
- Mars Reconnaissance Orbiter (2005): radar instruments discovered vast underground glaciers of pure water ice buried beneath dust on Mars — parked (ep670)
- Light-year (1838): a single light-year spans six trillion miles, meaning a commercial airliner would take 1.3 million years to cross it — dropped (ep676)
- Asteroid belt (1801): if you swept up every single asteroid between Mars and Jupiter into a single sphere, it would still weigh less than 4 percent of our Moon

### Mission Files

- Soyuz 11 (1971): the only people ever to die in space, killed when a valve opened as their capsule separated — dropped (ep178)
- Venera 13 (1982): a lander built to last 32 minutes on Venus kept working for 127 — dropped (ep212)
- Mars Climate Orbiter (1999): lost at Mars because one team's software used pound-force and another's used newtons — done (ep194)
- OSIRIS-REx (2020): it grabbed so much of asteroid Bennu that rocks jammed its lid open and pieces drifted off into space — done (ep210)
- Double Asteroid Redirection Test (2022): we crashed a spacecraft into an asteroid on purpose and shortened its orbit by about half an hour — dropped (ep206)
- Cassini–Huygens (2017): the mission ended by diving into Saturn on purpose, to protect moons that might hold life — done (ep045)
- New Horizons (2015): the probe that flew past Pluto carries some of the ashes of the man who discovered it — done (ep177)
- Hubble Space Telescope (1990): a backup mirror polished the traditional way by Kodak never flew; it's on display at the National Air and Space Museum — dropped (ep016)
- James Webb Space Telescope (2021): 344 potential single-point failures all had to work, 930,000 miles from any repair crew — dropped (ep015)
- Voyager 2 (1977): despite its name it launched first, two weeks before its twin Voyager 1, and is still the only probe to visit Uranus and Neptune — done (ep017)
- Churyumov–Gerasimenko (2014): the comet smelled like rotten eggs, horse urine, and bitter almonds when we finally landed on it — done (ep084)
- Skylab 4 (1973): astronauts staged the first strike in space by cutting off communication with mission control after a brutal workload — dropped (ep350)
- Venera 7 (1970): the first probe to transmit data from the surface of another planet, though it landed on its side and barely signaled — done (ep234)
- Mariner 1 (1962): a missing hyphen in a line of guidance code caused NASA's first planetary probe to veer off course and be destroyed — done (ep106)
- Genesis (spacecraft) (2004): a sample return probe crashed into the desert because its parachute switches were installed upside down — done (ep051)
- Pioneer 10 (1972): the first spacecraft to navigate through the asteroid belt and reach Jupiter, carrying a golden plaque designed for alien life — dropped (ep242)
- Magellan (spacecraft) (1989): mapped 98 percent of Venus's surface with radar before intentionally diving into its crushing atmosphere — done (ep116)
- Project Orion (nuclear propulsion) (1958): a Cold War plan to launch a massive spaceship using a rapid-fire series of atomic bomb explosions — done (ep125)
- Giotto (spacecraft) (1986): a probe survived a battering of 150,000 mph comet dust to capture the first close-up images of Halley's nucleus — dropped (ep312)
- Deep Impact (spacecraft) (2005): NASA intentionally fired an 820-pound copper projectile into a speeding comet at 23,000 mph just to study the blast crater — dropped (ep280)
- Lucy (spacecraft) (2021): a mission designed to tour a record number of asteroids, featuring a twelve-year journey past the Trojan swarms — dropped (ep333)
- Stardust (spacecraft) (1999): NASA captured cometary dust at hypersonic speeds using 'frozen smoke' aerogel and safely parachuted the samples back to Earth — done (ep190)
- Venera 4 (1967): the first probe to enter another planet's atmosphere and send back data, transmitting as it fell through Venus's crushing skies — done (ep352)
- 2001 Mars Odyssey (2001): the longest-continually active spacecraft at another planet has been mapping the Martian surface for over 23 years — dropped (ep489)
- Project Echo (1960): NASA's first communication satellites were giant, 100-foot-wide metallic balloons that reflected radio signals back to Earth — done (ep563)
- Deep Space 1 (1998): NASA launched an experimental probe that used autonomous artificial intelligence to navigate deep space without human commands — done (ep351)
- Ulysses (spacecraft) (1990): the first probe to fly over the Sun's poles, discovering that solar winds travel twice as fast at the poles than at the equator — dropped (ep502)
- Apollo 11 (1969): the astronauts were quarantined for three weeks after returning because NASA feared they might bring back Moon germs — dropped (ep431)
- James Webb Space Telescope (2022): its sunshield is as big as a tennis court and made of material so thin it keeps one side at 185 degrees while the other is minus 388 — done (ep436)
- Voyager 2 (1989): the probe discovered Neptune had supersonic winds blowing at 1,300 miles per hour, the fastest recorded anywhere in the solar system — done (ep439)
- Apollo 1 (1967): a silent fire on the launchpad that completely reshaped NASA safety protocols — done (ep360)
- Voyager 1 (2017): NASA successfully fired backup thrusters on the interstellar probe that had been completely dormant for 37 years — done (ep475)
- Galileo (spacecraft) (1991): its main high-gain antenna failed to unfold in deep space, forcing engineers to rewrite mission software from Earth — done (ep535)
- Voyager 1 (1980): used a high-speed flyby of Saturn's giant moon Titan to sling itself right out of the planetary plane and into interstellar space — done (ep421)
- Sojourner (rover) (1997): NASA's first Martian rover was only the size of a microwave oven and moved at just 0.02 miles per hour — done (ep443)
- Apollo 12 (1969): astronaut Alan Bean accidentally ruined the mission's live color TV camera by pointing its lens directly into the Sun, cutting off video to millions of viewers — done (ep459)
- Voyager 1 (1990): after taking the iconic 'Pale Blue Dot' photo, NASA permanently turned off the probe's cameras to conserve power — done (ep533)
- Rosetta (spacecraft) (2014): tracked a comet for two years and deployed the first lander on its surface — done (ep537)
- Apollo 12 (1969): lightning struck the rocket twice seconds after liftoff, knocking out all power before crew action saved it — dropped (ep538)
- International Space Station (2018): astronauts discovered a mysterious, man-made drill hole in a docked capsule that was slowly leaking the station's air into the vacuum of space — done (ep567)
- Apollo 12 (1969): astronauts pinpoint-landed next to a robotic probe that had sat on the Moon for years, retrieving parts to find Earth bacteria had seemingly survived — done (ep574)
- Voyager 1 (1979): mission scientists discovered the first active extraterrestrial volcanoes when Io spewed massive plumes live on camera — done (ep593)
- Michael Collins (astronaut) (1969): while orbiting behind the far side of the Moon alone, he became the most isolated human in history — parked (ep642)
- Apollo 11 (1969): a simple white bag used to collect the first Moon rocks was accidentally sold by the government for $995 before being auctioned for $1.8 million — parked (ep639)
- Apollo 17 (1972): after breaking their lunar rover's fender, the astronauts saved the mission from blinding moon dust by taping together cardboard landing maps — dropped (ep671)

### Space Got Weird

- PSR B1257+12 (1992): the first planets ever confirmed outside our solar system orbit a dead star — dropped (ep083)
- Przybylski's Star (1961): a star whose light seems to show short-lived elements astronomers still can't fully explain — dropped (ep232)
- Hoag's Object (1950): look through the gap in this rare ring galaxy and you can see another, more distant ring galaxy — done (ep058)
- Wow! signal (1977): it lasted the full 72 seconds the telescope could watch one spot, exactly as a signal from deep space should — dropped (ep164)
- Tabby's Star (2015): a star that dimmed by up to 22 percent sparked talk of alien megastructures; dust was the answer — done (ep052)
- Gamma-ray burst (1967): the brightest explosions in the universe were found by satellites watching for secret nuclear tests — done (ep046)
- Betelgeuse: a runaway star flung from its birthplace near Orion's Belt, plowing through space at 30 km/s with a bow shock over four light-years wide — dropped (ep147)
- Enceladus (2005): the most reflective body in the Solar System, and its water jets supply most of the material in one of Saturn's rings — done (ep176)
- Voyager Golden Record (1977): its cover carries ultra-pure uranium-238, a clock that could tell whoever finds it how old the record is — done (ep156)
- Moon tree (1971): most NASA staff didn't know these trees existed until 1996, when a third-grade teacher and her students found one — done (ep110)
- Skylab (1979): a shire in Western Australia fined NASA A$400 for littering; a radio show's listeners finally paid it in 2009 — done (ep040)
- SNC 420 (2020): a meteorite that sat in a museum drawer for decades before scientists realized it was from Mars — dropped (ep348)
- 55 Cancri e (2004): a planet twice the size of Earth where the pressure and heat likely turned its interior into solid diamond — done (ep066)
- 16 Psyche (1852): a giant metal asteroid that might be the exposed core of a destroyed protoplanet — dropped (ep064)
- Gliese 436 b (2004): a planet where gravity is so intense it forces water into solid ice despite temperatures reaching 800 degrees Fahrenheit — dropped (ep314)
- Tennis racket theorem (1985): a physical law in zero gravity that causes any spinning asymmetrical object to spontaneously flip back and forth without outside force — dropped (ep082)
- Miranda (moon) (1986): a moon of Uranus that looks like it was shattered into pieces and hastily glued back together — done (ep118)
- WASP-12b (2008): a pitch-black planet that is actively being eaten alive by its parent star — done (ep245)
- Stephan's Quintet (1877): a visual galaxy group where one interloper is actually much closer, plowing through the others at supersonic speeds — done (ep127)
- Saturn's hexagon (1981): a bizarre six-sided jet stream spinning at Saturn's north pole that is wide enough to swallow two whole Earths — done (ep133)
- Iapetus (moon) (1671): a bizarre world shaped like a walnut, with a 12-mile-high equatorial ridge and one hemisphere ten times darker than the other — dropped (ep289)
- WASP-76b (2020): an ultra-hot world where extreme temperatures vaporize iron on the dayside, driving winds that make it rain liquid iron droplets at night — dropped (ep339)
- Titan (moon) (1655): a freezing world with liquid methane seas and an atmosphere so dense that a human strapped with artificial wings could take off and fly — dropped (ep295)
- 10199 Chariklo (2014): a tiny 155-mile-wide minor planet stunned astronomers when they discovered it possesses its own system of dense rings, a feature thought possible only around giant gas worlds — done (ep195)
- 3200 Phaethon (1983): a bizarre rock orbiting so close to the Sun that it bakes and breaks apart, acting like a comet to create the Geminids — done (ep345)
- PSR J1719−1438 b (2011): an exoplanet made almost entirely of ultra-dense crystalline carbon, effectively forming a planet-sized diamond — done (ep225)
- Haumea (2004): a dwarf planet spinning so fast it deformed into an egg shape and grew its own ring system — dropped (ep403)
- Arp 273 (1966): two interacting galaxies that gravity has twisted into the shape of a perfect cosmic rose — dropped (ep493)
- Gliese 1214 b (2009): a steamy ocean planet enveloped in a dense atmospheric blanket of hot high-pressure water ice — dropped (ep424)
- TRAPPIST-1e (2017): an Earth-sized exoplanet permanently locked facing its star, creating a world divided into eternal scorching day and endless frozen night — dropped (ep478)
- Alan Shepard (1971): the first American in space famously smuggled a six-iron golf club head to the Moon and hit two balls — done (ep457)
- Moon (1969): Apollo astronauts discovered that lunar dust smells exactly like spent gunpowder and can cause moon hay fever — done (ep265)
- Saturn (2013): extreme pressure in the atmosphere may create diamond rain, where 1,000 tons of diamonds are produced every year — dropped (ep267)
- Uranus (1781): discoverer William Herschel originally wanted to name the newly found seventh planet after King George III — done (ep268)
- Charon (moon) (1978): Pluto's primary moon is so massive that the two bodies orbit a shared point in empty space outside Pluto itself — dropped (ep454)
- Uranus (1986): the planet orbits the Sun knocked completely on its side, causing 42-year-long seasons of nonstop daylight and darkness — done (ep434)
- Pluto (2015): the distant dwarf planet with towering water-ice mountains and a sprawling heart of nitrogen glaciers — done (ep357)
- Saturn (1659): Saturn is so light and fluffy that it is the only planet in the solar system that would float in water — done (ep359)
- Apollo 11 (1969): Buzz Aldrin took communion on the lunar surface right after landing, making wine the first liquid consumed on the Moon — dropped (ep361)
- Uranus (1986): Uranus has the coldest planetary atmosphere in the solar system at minus 371°F, despite not being the farthest from the Sun — done (ep379)
- Saturn (1848): the ringed planet radiates twice as much energy into space as it absorbs from the Sun, powered by liquid helium rain — done (ep422)
- Triton (moon) (1989): Neptune's largest moon orbits backward and spews giant icy nitrogen geysers eight kilometers into space — dropped (ep426)
- Hubble Space Telescope (1990): every iconic photo released by Hubble starts as pure black and white, with colors reconstructed later from separate filtered exposures — dropped (ep432)
- Uranus (2018): scientists confirmed the planet’s upper atmosphere is composed of hydrogen sulfide, making the entire world smell like rotten eggs — done (ep441)
- Pluto (2015): as the dwarf planet moves farther from the Sun, its entire atmosphere cools down and freezes onto its surface — done (ep585)
- Venus (1962): a planet that takes longer to rotate once on its axis than it does to complete a full orbit around the Sun — dropped (ep608)
- Atmosphere of Neptune (2020): deep inside Neptune's atmosphere, intense pressure literally crushes methane into continuous showers of real diamonds — dropped (ep610)
- Lagrange point (1772): invisible gravitational balance pockets where spacecraft can hover permanently without burning any fuel — done (ep597)
- Apollo 11 (1969): upon returning to Earth, Neil Armstrong and Buzz Aldrin had to fill out a signed US Customs declaration form listing 'moon rocks and dust' at Honolulu airport — dropped (ep609)
- International Space Station (2019): a dozen bottles of French Bordeaux were aged in orbit for a year to see how weightlessness affects the taste of wine — dropped (ep632)
- Rings of Saturn (1980): Voyager 1 revealed the solid rings are actually thousands of individual ringlets like grooves on a record — parked (ep636)
- International Space Station (2008): NASA installed an advanced life support recycling system that converts 93 percent of all astronaut sweat and urine back into drinkable water — parked (ep652)

### Near Misses

- Apollo 13 (1970): after the lunar module carried the crippled ship home, its builder Grumman jokingly sent the command module's maker an invoice for "towing" — dropped (ep007)
- Carrington Event (1859): the biggest solar storm on record; some telegraph lines kept working with their batteries unplugged — done (ep009)
- 99942 Apophis (2004): once given a 2.7 percent chance of hitting Earth, it will pass closer than some satellites in 2029 — done (ep035)
- 2024 YR4 (2024): for a few weeks the most threatening asteroid ever measured, with a 3.1 percent chance of hitting Earth in 2032 — dropped (ep324)
- Chelyabinsk meteor (2013): nobody saw it coming, on the same day astronomers were watching a different asteroid fly past — done (ep050)
- July 2012 solar storm (2012): a Carrington-class blast crossed Earth's orbit about nine days after Earth had passed that spot — done (ep072)
- Gemini 8 (1966): Neil Armstrong's first spaceflight nearly killed him when a stuck thruster sent the capsule into a violent spin — dropped (ep199)
- Mir (1997): a fire and then a crash with a cargo ship nearly doomed the space station within four months — dropped (ep332)
- 1983 Soviet nuclear false alarm incident (1983): a satellite mistook sunlight on clouds for incoming missiles, and one officer decided it was a false alarm — done (ep184)
- Tunguska event (1908): an explosion in the sky flattened forest across 2,150 square kilometers and left no crater — done (ep024)
- Gliese 710: a star is on course to pass through the Sun's cloud of comets in about 1.29 million years — done (ep063)
- 4581 Asclepius (1989): a 300-meter asteroid missed Earth by just six hours, and we didn't see it until it had already passed — dropped (ep237)
- 2019 OK (2019): a city-killer sized asteroid that came from the Sun's direction and was detected just hours before its closest approach — done (ep112)
- 4179 Toutatis (2004): a 5-kilometer asteroid that passed within four lunar distances of Earth, close enough to see its strange "ginger-root" shape — done (ep208)
- 1972 Great Daylight Fireball (1972): a meteoroid bounced off Earth's atmosphere like a skipping stone and escaped back into space — dropped (ep229)
- 2023 NT1 (2023): a 200-foot asteroid approached from the direction of the Sun and flew past Earth undetected until two days later — done (ep119)
- Voskhod 2 (1965): the first spacewalker was trapped outside his ship when his suit ballooned stiff, forcing him to bleed off vital oxygen to squeeze back inside — done (ep137)
- STS-27 (1988): space shuttle Atlantis lost over 700 thermal tiles on ascent, surviving fiery reentry only because a missing tile sat over a thick steel antenna plate — done (ep162)
- STS-93 (1999): an electrical short and a stray pin nearly forced the space shuttle into a catastrophic emergency ditching in the Atlantic Ocean — dropped (ep290)
- Apollo 11 (1969): computer overloads and a boulder-strewn landing zone forced astronauts to fly manually, touching down on the Moon with under 30 seconds of fuel left — dropped (ep180)
- 2020 QG (2020): an asteroid zoomed just 1,830 miles above Earth, making it the closest non-impacting flyby recorded at the time, detected after it passed — done (ep203)
- 2023 DZ2 (2023): a city-bus-sized asteroid that passed halfway between Earth and the Moon, discovered just days before its closest approach — dropped (ep377)
- STS-1 (1981): NASA's first shuttle launch created a shockwave so unexpectedly violent it warped the craft's flight controls and nearly doomed the crew — dropped (ep464)
- 2018 AH (2018): an asteroid the size of the Washington Monument zipped past Earth closer than the Moon before astronomers even noticed it — done (ep471)
- Soyuz T-10a (1983): an emergency escape system yanked a crew capsule free just seconds before the launchpad below exploded into a massive fireball — dropped (ep469)
- International Space Station (2022): astronauts had to fire the station's thrusters to dodge a piece of space junk traveling at 17,500 mph — dropped (ep270)
- Apollo 11 (1969): a broken switch nearly stranded the astronauts on the Moon forever until Buzz Aldrin jammed a felt-tip pen into the circuit breaker — dropped (ep297)
- Skylab 1 (1973): launch damage tore off the station's heat shield and solar panels, forcing astronauts to deploy an emergency parasol in space to prevent it from melting — dropped (ep433)
- Apollo 13 (1970): the stranded crew survived their return journey by building a makeshift air filter out of duct tape, cardboard, and a sock — done (ep369)
- Apollo 13 (1970): the oxygen tank explosion was so violent it blew an entire 13-foot panel off the service module, which the crew only saw right before reentry — dropped (ep420)
- Apollo 13 (1970): the crew only survived because they were on a 'free-return' path that used the Moon's gravity as a slingshot to hurl them back toward Earth — done (ep628)

### Space Myths, Busted

- Great Wall of China: you can't see it from the Moon with the naked eye, and astronauts struggle to spot it even from orbit — done (ep159)
- Far side of the Moon: there's no dark side of the Moon; the far side gets as much sunlight as the side we see — done (ep047)
- Season: Earth is closest to the Sun in early January, so distance isn't what makes summer — dropped (ep037)
- Venus: it's hotter than Mercury, though it's nearly twice as far from the Sun — dropped (ep021)
- Uncontrolled decompression: a body exposed to the vacuum of space doesn't explode; that's a persistent movie myth — done (ep185)
- Sun: sunlight's energy spent 10,000 to 170,000 years escaping the core; neutrinos from the same reactions reach the surface in 2.3 seconds — dropped (ep211)
- Meteoroid: shooting stars aren't stars at all; an estimated 25 million meteoroids and bits of debris hit Earth's atmosphere each day — done (ep053)
- Pluto (2006): it hasn't finished a single orbit since its discovery in 1930, and won't until 2178 — done (ep165)
- Polaris: the North Star isn't the brightest star in the sky, and it isn't even close — done (ep028)
- Black hole: if the Sun became a black hole of the same mass, Earth would keep orbiting just as before — dropped (ep149)
- Weightlessness: astronauts don't float because gravity is gone; they're falling around Earth nonstop — dropped (ep200)
- Sun (1970): it's actually pure white; Earth's atmosphere scatters blue light to make it look yellow to our eyes — dropped (ep325)
- Comet tail (1531): comet tails do not trail behind them as they travel, but always point directly away from the Sun — dropped (ep207)
- Micro-g environment (1961): astronauts are not beyond Earth's gravity, which is still about 90 percent as strong on the space station as on the ground — done (ep059)
- Tidal locking (1959): the Moon actually rotates on its axis, but at the exact same speed it orbits Earth, hiding its far side forever — dropped (ep231)
- Asteroid belt (1801): despite movie scenes of ships dodging giant rocks, the average distance between asteroids in the belt is about 600,000 miles — done (ep087)
- Halley's Comet (1910): rumors that its toxic tail would wipe out life on Earth led people to buy 'comet pills' and gas masks — dropped (ep227)
- Lunar soil (1969): early scientists feared lunar landers would sink into deep dust, but the surface proved to be compact rock and abrasive glass shards — done (ep244)
- Pioneer anomaly (1980): deep-space probes that mysteriously drifted off course, baffling scientists for decades until thermal radiation provided the answer — dropped (ep318)
- Vulcan (hypothetical planet) (1859): astronomers spent half a century hunting a phantom world inside Mercury's orbit before Einstein proved space itself was warping — done (ep168)
- Space Pen (1965): the famous legend claims NASA spent millions while Soviets used pencils, but pencil graphite was a dangerous fire hazard and the pen was funded privately — dropped (ep315)
- Van Allen radiation belt (1958): critics claimed Apollo astronauts would be fried passing through them, but their high-speed trajectory meant they received less radiation than a standard CT scan — done (ep172)
- Big Bang (1927): it was not a giant explosion bursting into empty space, but the rapid expansion of space itself everywhere at once — dropped (ep284)
- Mercury (planet) (1965): radar observations shattered the long-held belief that it permanently keeps one face to the Sun, proving it actually rotates three times for every two orbits — done (ep197)
- Lunar phase: the changing appearance of the Moon is not caused by Earth's shadow, but by our shifting perspective of its sunlit side — dropped (ep374)
- Escape velocity (1859): you do not need to reach 25,000 miles per hour to escape Earth's gravity; any speed will work as long as you have continuous thrust — done (ep216)
- Lunar effect (1978): centuries of claims that a full moon causes spikes in crime and emergency room visits are entirely unsupported by data — done (ep410)
- Outer space (2002): space actually has a distinct smell, described by astronauts as a mix of "seared steak," "hot metal," and "welding fumes" — dropped (ep256)
- Cydonia (region of Mars) (1976): high-resolution satellite imagery proved the spooky 'Face on Mars' was just an eroded rock mesa illuminated by sunlight — done (ep542)
- Rings of Saturn (1610): Galileo first described the planet as having "ears" because his telescope wasn't clear enough to reveal the rings — done (ep258)
- Black hole (1916): they don't actually function like cosmic vacuum cleaners; if the Sun were replaced by one, Earth wouldn't be sucked in — done (ep263)
- Milky Way (1610): the "milk" in the sky isn't a cloud of gas, but the combined light of billions of individual stars too faint to see alone — done (ep266)
- Mars (1976): the "Red Planet" is actually a golden-brown butterscotch color; its red hue is just a thin layer of iron oxide dust — dropped (ep269)
- Apollo 11 (1969): the US flag didn't "wave" in the wind; it was held up by a horizontal rod that jammed, creating a wrinkled look — dropped (ep444)
- Rings of Saturn (2023): Cassini data proved Saturn's massive ring system is not ancient, but young debris from a shattered moon born during the age of dinosaurs — done (ep455)
- Hawking radiation (1974): theoretical proof revealed black holes are not completely black, but slowly leak thermal radiation until they explode and evaporate — dropped (ep539)
- Jupiter (1979): Jupiter doesn't actually orbit the Sun, but a barycenter in empty space just above the solar surface — dropped (ep438)
- Neil Armstrong (1969): his iconic 'one small step for man' quote was missing the word 'a', changing its literal meaning — done (ep440)
- Halley's Comet (1910): tail gases that sparked widespread panic over earthly suffocation — done (ep355)
- Venus (1962): Venus spins in the opposite direction of almost every other planet, meaning the Sun rises in the west and sets in the east — done (ep378)
- Apollo Guidance Computer (1969): the computer that navigated astronauts to the Moon operated on just 64 kilobytes of memory and a clock speed under 1 MHz — done (ep381)
- Red dwarf: though our Sun is a Yellow Dwarf, these tiny, dim stars are actually the most common in the universe, making up 75% of all stars — done (ep397)
- Big Dipper (1869): the stars of the famous asterism are not physically bound together in space, and their differing velocities will bend the handle and break the spoon apart over time — dropped (ep528)
- Space Shuttle (1981): space shuttles did not land using engine power, but dropped out of orbit as unpowered 80-ton gliders — dropped (ep524)
- Comet (1950): comets are not burning meteors, but dirty snowballs composed of primitive ice, dust, and toxic frozen gases — dropped (ep416)
- Jupiter (1978): despite the persistent myth that Jupiter is a 'failed star', it would need to gain over 80 times its mass to trigger nuclear fusion — dropped (ep437)
- Nuclear fusion (1920): the Sun is not actually on fire, as fire is a chemical reaction requiring oxygen, whereas the Sun glows via nuclear fusion of hydrogen into helium — done (ep446)
- Polaris (2018): the iconic North Star is actually a triple star system dominated by a supergiant four times more massive than the Sun — done (ep468)
- Outer space: despite popular depictions of instant freezing, the vacuum of space is an insulator where overheating is a bigger danger than losing body heat — done (ep503)
- Moon (2010): high-resolution lunar orbiter images revealed that Earth's Moon is shrinking as its core slowly cools — dropped (ep611)
- Moon (2014): Earth's Moon isn't a perfect sphere, but is shaped like a lopsided lemon due to early Earth's gravitational pull — dropped (ep613)
- Outer space (2000): empty space itself isn't cold, as a vacuum has no temperature at all because there are no particles to hold heat — dropped (ep616)
- Moon (1969): despite glowing bright white in the night sky, the Moon's surface is actually as dark and reflective as worn asphalt — done (ep589)
- Galileo Galilei (1609): Galileo did not invent the telescope, but was simply among the first to turn an existing Dutch spyglass toward the night sky — done (ep592)
- Tide (1687): the Moon's gravity doesn't just pull the oceans toward it, but creates a matching high-tide bulge on the exact opposite side of Earth — dropped (ep647)
- Jupiter (2007): for decades we called Jupiter our 'cosmic vacuum cleaner', but supercomputers revealed it hurls just as many lethal comets toward Earth as it blocks — dropped (ep601)
- Pluto (1930): Pluto was found hunting for a giant planet that didn't exist; its discovery was an astronomical coincidence based on faulty math — done (ep602)
- Sputnik 1 (1957): the iconic satellite didn't send complex scientific data, but a simple radio beep designed for civilian ham radio operators — dropped (ep673)
- Plasma (physics) (1879): the Sun is not actually a ball of gas, but a superheated state of matter called plasma that conducts electricity — done (ep633)
- Rings of Saturn (1859): James Clerk Maxwell proved the rings aren't solid sheets, as gravity would shatter any solid ring into the billions of particles we see today — done (ep637)
- Mars (1976): the planet isn't actually red; a simple scratch on its surface reveals that Martian rocks are actually grey — parked (ep629)
- Pluto (2006): it wasn't demoted for being too small, but because it shares its orbit with thousands of other icy objects — parked (ep631)
- Jupiter (1979): despite being called a 'gas giant', you could never fly through Jupiter because its atmospheric pressure turns hydrogen gas into a crushing liquid metal ocean — parked (ep664)
- International Space Station (1998): the space station does not float in free space, but constantly drags against Earth's upper atmosphere and requires frequent thruster boosts to keep from falling out of the sky — done (ep666)
- Supermoon (1979): the Moon doesn't actually look giant during a supermoon, as the size difference is nearly invisible to the naked eye — done (ep669)
