---
title: "On the assignment of people to voting centers, revised edition"
date: 2026-11-28T11:01:00-0500
summary: "Or, \"The lament of electors: Why do we always have to travel Ever Farther?\" Which presents (what is believed to be) the criteria used to assign voters to centers in Ecuador's elections, as well as a visualizer with which to cross-check your own assignments, and suggests a possible way to not have to travel as far in future elections."
series: ['elections']
toc: true
---

(This post is accompanied by the web application <https://jrvs.jreyesr.com>)

Hello again! I'm back after the better part of a year without publishing anything. Like last year, I blame in-office work again (it has a thing for deleting precisely the time and energy that would normally go to side projects, which in turn would become blog posts), plus this year there's been a huge amount of the AI Song, which goes something like this "we'll strip-mine the entire Internet for text, then we'll sell intelligence via pay-as-you-go packages. It'll be great!" (the strip-mining is real, the intelligence being sold... _ahem_). I, in my role as the writer of this blog, am very much one of the strip-minees, and I dislike my things being strip-mined. Add other (non-bloggable) personal projects and the loss of the writing habit incurred by the aforementioned circumstances, and that's why the last post was nine months ago. This is my 2026 attempt to restart the blog.

(update after writing half of this post or more: turns out I'm still capable of writing 3K or 4K words in a good weekend day, which is fine and what I used to do before the big hiatus. I can still write apparently!)

In this post, and to celebrate a new round of elections (it's been two years since the last elections, you know, it's time for another one, and this one comes early because apparently there's a certain El Niño incoming) I study ([once](/posts/election-locations-1/) [again](/posts/election-locations-2/)) the problem of the assignment of voters (such as yours truly) to voting centers, ideally in such a way that doesn't force said voters to travel for an hour or two in order to cast their vote(s), which is a completely hypothetical problem that voters _could_ have, definitely not something that happens to anyone that I know. Even worse, a hypothetical household of voters with father + mother + sons + daughters of voting age could be spread across four different centers, and there's no guarantee that those four centers would even be geographically close, thus easily multiplying the total time spent by four[^2]. In fact, [unlike in the previous posts](/posts/election-locations-2/), in this one there's no attempt at finding an optimal algorithm that our benevolent election authorities could run before every election, armed with complete knowledge of every voter (which they should, or at least could, have), which would yield the best assignments of people to centers (e.g. whatever mapping of people to centers minimizes the average distance that people must travel). I'm older now and I've seen how the world works, and such beautiful algorithms just don't happen.

![the Pepe Silvia meme from It's Always Sunny In Philadelphia showing a character going on a conspiracy rant in front of an evidence board covered with papers and red twine](./_resources/pepesilvia.png "A rare picture of jreyesr's first explanation of the arrangement of voting centers")

(One notes that the social commentary writes itself. The author's change of opinion may or may not have happened because he was, once again, assigned to a new center, creatively located 30% farther than the previous one, which was already easily the furthest center I _I mean, the author_ had ever been assigned to)

Instead, this post no longer expects The Government to do anything. We (the voters, and in fact every voter as an individual) must do everything ourselves, for it's futile to expect others to look out for us. We're all just here to survive.[^3] Everything that is presented in this post can be done by individuals; in fact, I don't know what would happen if too many people read this post and did what it suggests (namely, changing to each person's optimal choice of electoral zone), it shouldn't break anything but really, who knows.

## Context for non-Ecuadorians

People from Ecuador (hello!) may safely skip this whole section, you most likely know eveything here. But we must think of all those poor people from other countries who may not know how the world works here. In particular, the sections below introduce the English words that will be used across this post in place of the Spanish words that would be normally used, as well as the meanings of each (as in, would you expect someone from Europe to know what the _parroquias urbanas_ of Guayaquil are?). Much of this information is also for local flavor only, in the spirit of "did you know that in Ecuador you can't sell, or drink, alcohol since Friday noon before an election?" and may be skipped without loss of understanding of the rest of the post. Or not.

### Ecuadorian territorial organization

Ecuador is territorially divided in three[^1] hierarchy levels, as described in the table below, along with their European and US (rough) equivalents. Please substitute your local equivalents for optimal comprehension of this post.

|Generic (as per [this table](https://en.wikipedia.org/wiki/List_of_administrative_divisions_by_country)|Ecuador|Approx. European ([NUTS](https://ec.europa.eu/eurostat/web/nuts)) equivalent|Approx. US equivalent|
|---|---|---|---|
|First-level|_Provincia_ (province), × 24|NUTS 2 region|State|
|Second-level|_Cantón_ (canton), × many|NUTS 3 region|County|
|Third-level|_Parroquia_ (parish), × even more|LAU|... something?|

In this post, since it's in English, I'll attempt to use the English versions of the names, except on screenshots of the app, which is entirely in Spanish because it's supposed to be used by Ecuadorians and why would it be in another language.

There are additional authorities that don't map cleanly onto this hierarchy, e.g. city mayors are elected for a city, not for a canton (a canton may have parishes that aren't part of the city itself) nor for a parish (a city usually has multiple parishes), but somewhere in between. Those don't have any impact on this post, and even elections for those authorities (for example the election that we're about to have is, among multiple other authorities, for city mayors, which as we've just established don't use the standard province>canton>parish hierarchy) are still organized using the same three-level hierarchy.

### Ecuadorian electoral customs

Ecuador's authorities are usually elected for 4-year periods (with 1 reelection possible, at least for presidents). There are two major electoral processes:

* President, Vice-President and National Assembly, i.e. executive and legislative branch
* City mayors, city councils (or equivalent authorities in the case of smaller villages that don't have a mayor and council), and CPCCS (Consejo de Participación Ciudadana y Control Social)[^8]

These two are staggered so we have one major election every two years. Normally they happen at the start of the year, in February or March, so there's time to count votes, then (if necessary[^9]) have a second round between the two most-voted candidates, then count _those_ votes, then resolve whatever impugnation or vote recounts come up, and then know the winners in time for the outgoing authorities' terms to expire on May (at least the presidential transfer is supposed to happen on May 24, date of the Battle of Pichincha in 1822, which led to the separation of now-Ecuador from the Spanish Empire and its integration to the Gran Colombia, which was to be then dissolved eight years later and become Ecuador itself). We had the last presidential election in 2025, there's now one for city mayors et al. incoming (nominally for February 2027, but it has been moved to November 2026 due to small rumors of El Niño), there should then be a presidential one again in 2029, and so on. This is in addition to out-of-order elections (e.g. due to mandate revocations or other... [more handmade methods](https://es.wikipedia.org/wiki/Rebeli%C3%B3n_de_los_forajidos)), and other voting processes such as referendums (which aren't for choosing authorities, but for Yes/No question(s)) which can happen at any point in time, with only a few months' warning. Elections always _always_ happen on a Sunday (which apparently isn't a given! The last US midterms were on a Thursday or something).

Ecuador's election authority is the CNE (Consejo Nacional Electoral AKA National Electoral Council) <https://www.cne.gob.ec> which I'll just call CNE in this post. They organize the whole election and are a full-featured government department which does have real power to e.g. force candidates to attend a debate (under penalty of disqualification, AKA the only way you could get seventeen presidential candidates to debate), disqualify candidates, suspend people's right to be candidates for X period of time, and impose fines. The one for not voting is 10% of minimum wage i.e. \\$48, the one for people chosen to man the polling stations who didn't attend the course is also 10% minimum wage, the one for not actually going to man the polling station is 15% minimum wage i.e. \\$72, the one for leaving the polling station before everything is done is from 600% to 1000% minimum wage i.e. \\$2900 to \\$4800 plus other fun perks, selling or distributing or consuming alcohol from the previous Friday to the next Monday is \\$240, same for political propaganda in election day or the couple of days before (the "electoral silence" period), the same for carrying weapons to a voting center or being drunk in it or causing disturbances in or near one, and my personal favorite and a new contender, 2100% to 7000% minimum wage i.e. \\$10K to \\$33K[^10] for taking photos or recording either the act of voting or the marked ballots, or for polling station members who use phones after 17:00 during counting, except for one member per station who is allowed to use a smartphone to make calculations. As a government dependency, one would expect them to have access to non-public data (e.g. census information about precisely where each person of the country lived in the last census, information from the civil registry on familial relationships, information from the power company on possible locations for people who have electricity meters registered to them) and one may also expect them to use that information to inform the assignments of people to voting centers, such as to reduce the average distance that voters need to travel (foreshadowing...)

Voting in elections is optional for people between 16 and 18 years of age (age measured on election day, I believe? Everyone just says "people between 16 and 18" with no specification of the exact way the age is computed), perhaps for people over a certain age too (65 years? 70?), and for police and military personnel that are in active duty that day, such as guarding a voting center somewhere. Voting is mandatory for everyone else, and not voting carries with it a fine (currently about \\$48, defined as 10% of minimum wage), which the CNE may (?) hound you for at unexpected times, such as when you go to pay for a car's registration or such. Otherwise, you can drag unpaid non-voting fines for years without much consequence. And they don't incur interest either, which is very good and voter-friendly, and it means you can pay a fine five or ten years later and have it be the same value as when it was issued. In fact, owing to inflation and to minimum wage increases over time, unpaid voting fines do technically become cheaper over time[^11], for example from what I know the non-voting fine has been 10% of minimum wage for a looong time, and the absence fine for voting station members has been 15% minimum wage since at least 2019. Minimum wage tends to grow over time, or stay stagnant at least, but it would be really politically unpopular to lower it, so on the long term it ratchets up. Furthermore, we use US dollars so on average there's a small amount of positive inflation, which means that money-related numbers roughly grow over time i.e. things become numerically more expensive, which (as long as income roughly follows inflation, which to be fair isn't a given) means that a \\$50 fine incurred in 2015 is smaller, even if you just had salary raises due to inflation, if you pay it in 2026 (as long as the fine itself wasn't adjusted for inflation, which doesn't seem to be the case). All in all, that means that old fines are less economically impactful that fresh fines (and let's not even talk about the net present value of the money that would be dedicated to immediately paying the fine). Additionally, if you don't vote then you don't get the Voting Certificate, a small piece of paper that is signed by the president of your voting station and is randomly required for such random and superfluous things as opening a bank account or getting a job or getting a driver's license or getting married (actually I'm not sure it's in fact required for any one of those, but it wouldn't surprise any Ecuadorian to see "Up-to-date voting certificate (2025 presidential elections, 2nd round)" listed as a document that is necessary for any given paperwork). If you didn't vote, you must either pay the fine, after which you can get the voting certificate (which is weird, though! In that case it's no longer a "certificate of having voted", but it still gets called a voting certificate), or wait until the next election (which could be two years later under normal circumstances, or a month or two later if it's the second round of a presidential election, or actually at any point when you take into account random surprise elections), at which point you get another chance to vote and receive that new election's voting certificate, which supersedes the old one to all effects (this isn't affected by any outstanding fines that the voter may have, it's not like it's necessary to cancel all fines to get the next election's voting certificate. You still carry the old fine with you though, it just doesn't prevent you from receiving the new voting certificate).

I don't know how other countries do it, but in Ecuador every voter is assigned to exactly one voting station on exactly one voting center in the entire country. Assistance to any other voting center or station doesn't qualify people to vote there (with the single exception of police and military personnel that have been deployed to voting centers, they can vote on any station on the center they've been assigned to since they may be arbitrarily far away from their normal place of residence. For that purpose, they get a special voting credential, exactly one per person, which must be turned in at the station they vote at and isn't returned to them, see [step 6 in page 5 here](https://www.cne.gob.ec/wp-content/uploads/2026/09/INSTRUCTIVO-MJRV-SECCIONALES-Y-CPCCS-2027.pdf). This credential is what ensures that they can't vote multiple times, without tying them to a particular station), and in fact is treated as non-presentation for the purposes of the 10% fine, though if you go to a station that isn't yours, you can get a "presentation certificate" which can be used in place of the voting certificate but only for 90 days, presumably to give you some time to pay your fine and get the full voting (not really!) certificate. The same applies to people who were still in the queue at 5PM when voting ends and counting starts, they won't vote and just get the lite presentation certificate (plus the fine for not voting, of course! For free!). There isn't supposed to be any valid legal reason to keep accepting votes after 17:00, as far as I know. 

Voting stations are normally manned by 4 people: a president and three _vocales_ numbered from first to third (there's no clean English translation for the word _vocal_, it's using the [third meaning of the word](https://dle.rae.es/vocal), "a person who has voice in a council, congregation or assembly"). The first _vocal_ is also called the secretary. There are also other three backup _vocales_ also numbered from first to third, which have the same obligations as the primary ones and are subject to the same non-presentation and abandonment fines. All seven people per station must (are supposed to) be there half an hour to an hour before voting starts, early in the morning, to help with setting up the station, and then the first four present (in numerical order: president > all three primary _vocales_ from first to third > all three backup _vocales_ also in order) will actually make up that station. Any absences are covered by people after the absent person sliding forward one step. Any people that are left (i.e. any additional people over the 4 that are needed for the station) may be used to cover absences in nearby stations where not even four people were present. If there's still people left (e.g. all nearby stations were responsible and there's no need for reinforcements), they may leave in peace (possibly cast their votes before they leave and then they no longer have to come back later). There's also talk, though only in whispers, that if there's still people needed to fill the stations, they start grabbing normal voters that went to vote early, sit them on a station and make them members of it. This is part of the considerations when deciding when to vote in the day (going to vote early in the morning means that you risk getting caught by the Hand of Democracy). In case of emergencies, stations can operate with less members, down to two or three I believe. Each member has a set of actions to perform both during the election and during vote counting, e.g. the president (or whoever ended up acting as such) is the one that signs the voting certificates that are given to people as they vote. While counting the votes there's also a bunch of documents that must be signed by a different set of people each (there is, or at least used to be, a huge flowchart of all documents, printed at least on A3 or maybe larger, that came with the package of documents that each station worked with, just so the station members would know who signs what before placing it on red envelope B4).

Each station has a list of (currently) 350 people that are assigned to that station, plus four empty spaces for police and military. Some stations have less people, namely the last M and F stations in each zone (more on that later). There are separate stations for men and women. Stations are numbered in order starting at 1, e.g. a large zone may have station 412F, which would handle 350 women (and there may be station 412M somewhere nearby (or not nearby), which would handle 350 men). All seven people who are chosen to man each station are chosen _among_ the 350 people that are assigned to that station (which in effect means that all seven station members, at least in zones with a lot of people, have very similar last names, and if you have siblings it's entirely possible that multiple of you are chosen to man the station. The stations where I vote have always been manned by people with the family name Reyes), though of course this no longer holds if a backup station member gets pulled into another station to cover absences there. The criteria used to choose which seven people of each station will receive The Great Calling to be members isn't widely known. Common popular knowledge is that university students are particularly ~~at risk~~ eligible to receive the Gift, though scholars disagree on whether students from public/state universities have a higher change than students from private universities. [Apparently](https://www.eldiario.ec/ecuador/cne-sorteara-este-miercoles-a-los-miembros-de-juntas-electorales-nacionales-01092026/) (and there's notaries to vouch for it!) there's a set of "priority groups" from which people are randomly drawn (though how they reconcile the concepts of "a random draw" with "priority groups" is anyone's guess): first university students, then people with a professional title and who are employed on the public or private sector, then employed people with high-school diplomas, then high-school students, and it eventually expands to "please send anyone in the voting rolls". If you have been graced with The Gift, there are multiple ways of knowing it: the web app where voters can check to see where they have to vote also alerts Gifted people, invoices emitted by at least some large local businesses (supermarkets and such) also include a small message at the bottom informing the payer of such joyous news, and CNE people have been known to come into classrooms in universities and literally call out the names of the Chosen that would be in that room at that time. It's normal for people to be chosen as station members for multiple subsequent elections (popular knowledge puts it at three distinct elections, second rounds in presidential elections don't count as a separate election) after which eventually you'll be released (probably), though release isn't necessarily for life.

Voting _stations_ are located inside voting _centers_, which are typically schools, universities or sports coliseums. There's a lot of public/state schools (which makes sense, it's a governmental affair after all, they can easily be commandeered for elections) but many private schools and universities are voting centers too. On small villages, I've also seen whatever building the local government works from, the square that is in front of the church in the middle of town, or the village coliseum being used. It's unclear how places get _invited_ to participate in the Great Periodic Celebrations of Democracy (as in, can a school decline?). Once a location becomes a voting center, it appears to be a mostly stable, long-term relationship (it's not like a particular school is used in one election, then disappears and is never used again), which makes sense from a logistical point of view. For the 2027 (actually 2026) election, there are voting centers that handle as little as 20 voters (for a very small village with just 2 stations, one for men and one for women) and as many as over 20K voters (which at 350 voters per stations means around 60 stations). The center is useful for rough/large-scale navigation, analogous to highway mode in Google Maps and other similar apps, and then the station number is used for local navigation: first you need to plan how to go from your home to the center in question, and once you're there you can focus on getting to your assigned station by its number[^12].

Voters can request a change of "electoral domicile" in [a CNE web application](https://servicios.cne.gob.ec) (available since the start of 2026, at least the current version), which should influence the centers they are assigned to. For example, after a change of home or city, without changing the electoral domicile then you'll still keep getting assigned to the same centers that you did before. There's people that have to travel even to other cities to vote and can remember the time when they were registered there, and since they haven't updated their electoral domicile they keep getting assigned there. Changes of electoral domicile are free (though it's said that they require paying off any outstanding fines to the CNE) and reasonably easy (they don't require submitting triplicate forms in Quito at midnight during a solar eclipse, just creating an account on a web page and clicking around a bunch). People whisper that changing your electoral domicile causes you to be re-chosen for manning the voting stations in the next election(s), though whether that's true is unclear. It may just be a rumor to keep the populace subdued and discourage them from changing their domicile.

### Ecuadorian naming customs

(related reading: [Falsehoods Programmers Believe About Names](https://www.kalzumeus.com/2010/06/17/falsehoods-programmers-believe-about-names/). Ecuador's naming customs break at least points 2, 4, 6, definitely 9, 19, 21, 22, definitely 27, 29, 37 and definitely 38, and you could find a few more if you're being pedantic)

The naming scheme (for people, that is) that I've most commonly seen in Ecuador[^5] is as follows:

* Two names (given names), what you would find in a web form as First Name
* Two family names, what would be called Surname or Last Name

This is similar to Spain's modern custom, except that in Spain the common use is to have a single given name, whereas in Ecuador it's rare to find that, most people have two given names. Naming customs in countries close to Ecuador are similar to those of Ecuador too. There are, of course, variations such as less or more than two given names, or more complex family names. And this is only what a person from Guayaquil has seen, without looking especially hard for variations. Other places of the country, or people from other ethnic descents, have different naming schemes. The [Wikipedia article](https://en.wikipedia.org/wiki/Naming_customs_of_Hispanic_America#Ecuador) on "Naming customs of Hispanic America" is also pretty accurate to what I've seen.

The given names are freely chosen (e.g. by the parents), and they come from whatever the imagination of the parents can come up with (hence the existence of people called Uber, Maikol, Yunior, Hitler, Bagner, Welinton, Gumercindo, Ányelo, Euro, Milcíades, Aladino, Jonaiker, Cristo, Primitivo, Yimi, Atilio and so on[^4]), or the name of one of the parents or grandparents or another relative, or that day's saint, or _another_ day's saint, or some kind of popular event that happened shortly before the child's name was chosen (e.g. there's an interesting peak in Lionels born in 2023, presumably after Argentina won the FIFA World Cup in 2022, in which Lionel Messi participated). Which of the two given names is more commonly used in daily life to address that person highly depends on the person (and arguably the circumstances), some people are usually called by their first given name A, others by the second B, sometimes it depends on the context (A in some social groups, B in others), there are some people who go by the two names together A B (in fact there's an interesting phenomenon that some A B combinations sound extremely weird if separated. For example, the first president of Ecuador was [Juan José Flores](https://en.wikipedia.org/wiki/Juan_Jos%C3%A9_Flores), _most definitely not_ Juan Flores or José Flores, always _Juan José_ Flores. That is common-ish with people called Juan José, Juan Pablo, José Luis, María José, and probably more).

The two family names are (supposed to be? I don't know if it's encoded in law or something) the first family name of the father, and the first family name of the mother, usually in that order (though Wikipedia claims it can be reversed). In other words, a person called A B **X Y** (with A and B being the given names, and X and Y being the family names) most likely had a father called A1 B1 **X** Y1 and a mother called A2 B2 **Y** Y2. The family names are what is commonly used to alphabetically order people, starting with children in school. That's also where the reversed X Y A B naming system is first encountered (for example, our current president is Daniel Roy-Gilchrist Noboa Azín, with B=Roy-Gilchrist. In school, he may have been listed as "Noboa Azín Daniel Roy-Gilchrist"). Expressing people's names in that reversed order allows for direct sorting in computer systems (e.g. if you have people's names in X Y A B order in an Excel sheet, then ordering them from A-Z will order them "the correct way"[^6] for e.g. a school list or a list of attendants to an event... or the list of voters in a particular zone)

## Previous work (by me, that is)

For the previous elections (presidential elections in 2025), I explored ways in which the CNE could (assuming some knowledge that they may or may not have about voters, namely their home location, ideally with a precision of a city block i.e. ± 50 or 100 meters or so) optimally assign people to voting centers, such that the average distance from people's home location to their assigned voting centers, when computed over all ~15M voters, is as small as possible. [The first post](/posts/election-locations-1/), released for the first round of elections, covered a greedy algorithm that doesn't actually guarantee optimality, but could maybe be used as a first-effort pass that could then be incrementally enhanced, or maybe even just left for people to self-correct via electoral domicile changes, but at least the bulk of people would probably be assigned close-ish to their home. [The second post](/posts/election-locations-2/), released in commemoration of the second round of elections, covered three algorithms that provide fully optimal solutions to the problem (as in, they could find the combination of people that should be assigned to each voting center, taking into account the number of voters that each center was assigned in the most recent election, which would be an indication of that center's physical capacity, and find the combination that would yield the lowest average home-to-center distance for all voters). This second post covered Optimal Transport AKA minimizing the earth-mover's distance (in 2D), treating it as a Stable Matching problem AKA stable marriage AKA the Gale-Shapley problem, and expressing it as a linear programming problem to be solved via Google OR-Tools. However, it turned out that computing an exact optimal solution takes a bunch of RAM, more than I have available locally (and that was _before_ the Great RAM Shortage of 2025-2026, now it'd be even worse!), so I just ran the algorithms on Galápagos, which is a very small area all things considered, with just ~20K voters. These methods worked well, though with the time and resources limitations that come with having an old-ish PC and no reason to spend any real-world money on this.

![a map of a city with some voting centers in red and many lines that join simulated people locations to the voting centers, attempting to assign people to near centers](./_resources/optimaltransport.png)

In the image above (which is Puerto Ayora in Galápagos) the voting centers are the red hexagons. The colored lines that all converge in the voting centers have one person each at their other end, which have been randomly placed but following census information for population densities. As can be seen, the optimal algorithms do attempt to link people to their nearest voting centers, though that isn't always possible because centers have a limited capacity and therefore a center may not be able to handle all the people for whom that center is their closest center. Those people need to either be diverted to another center that wouldn't be their "first" choice, or someone that is already assigned to the center must be kicked off in order to make space. The various algorithms studied control who gets kicked off and to where, such that the global distance is minimized.

Now, while those algorithms are supposed to be 100% optimal and correct (there's maths behind it! As long as the implementation is sound, that is), they suffer from the obvious issue that they should be implemented by the CNE itself. In fact, my own implementation isn't actually real, since I don't have access to the exact place of residence of everyone in the country within a radius of 10 m, so the people's locations are actually fake (sorry, in the AI era we say _synthetic data_, I forgot). And even if I had access to everyone's location and lots of RAM, and managed to computed the perfect optimal assignment that resulted in minimal travel time (which as we all know is mathematically equivalent to maximum social happiness), I'm not the CNE so my mapping wouldn't have any real-world effects. Since those posts, the time for a new election has come, and it appears that the CNE hasn't implemented the algorithms described in those blog posts (how dare they disregard such genius!).

That is, I got moved to a new center, again, even farther away than all the previous ones. In fact, we're now reaching the limits of how far I can be sent, we're now on a center that is 5.5km away as the crow flies and at least 9km away on roads, which will easily be an hour's drive and then back when taking into account how the traffic will be that day. There are only four or five possible voting centers that are farther away, up to 7.5/11 km away (straight-line and over road respectively), but honestly at that point we start getting nihilistic (what's the difference between 9 and 11 km anyway? Over a long enough timespan we'll all die and turn to dust, and even the stars will fade). If the CNE wanted to send us too much farther, either we'd have to move to a new home to the other side of the city, to make the centers be farther away so we can be sent even farther, or they would have to open new centers even farther away in order to send us there. It appears they forgot the tyrant's rule #1 or something: don't allow things to come to a state in which your subjects have nothing to lose.

So, in this post, we do things a different way. This post attempts to reverse engineer the data model that is used when assigning people to centers (which isn't formally documented anywhere, as far as I know), from which a reasonable attempt can be made at guessing how people are assigned to centers (under the possibly non-reasonable assumption that the CNE is being reasonable and using a reasonable and simple rule to assign people to centers). Additionally, this post presents some data visualizations that, although directly derived from CNE-provided data (that is, the exact geographic locations of all voting centers), for some reason are never officially displayed in the natural shape for geolocated data (that is, a map), but just as an Excel file with WGS-84 and EPSG:32717 coordinates, which is utterly useless for visualizing the distribution of voting centers on 2D space. Under that assumed rule and using the most recent geographical arrangement of voting centers, an individual or small group of people may be able to determine a new zone to change their electoral domicile to, all with the purpose of not having to travel as far.

## Sources of data

The main/only source of data is what the CNE calls the "Distributivo de recintos electorales", which is published per election (sometimes there's a different one for second-round presidential elections, such as in [the 2017 election](https://www.cne.gob.ec/elecciones-generales-2017/), sometimes there isn't such as in [the 2025 election](https://www.cne.gob.ec/segunda-vuelta2025/)). Sometimes (e.g. in [the 2025 election](https://www.cne.gob.ec/primeravuelta2025/)) there's _two_ different Distributivos, a "Distributivo de recintos electorales" and a "Distributivo de electores", the difference of which is unclear. All elections that are currently tracked in CNE's [Previous Elections page](https://www.cne.gob.ec/elecciones-anteriores/) (which are those from 2017 onwards, apparently all elections before 2017 were actually the product of the Mandela effect and didn't actually happen) do contain a distributive of centers, though as we'll see later the amount of data in each one varies rather widely.

Interestingly, the distributives for the 2017, 2019, 2021 and 2025 elections are all XLS files, not even XLSX! Which was available since Office 2007, one might add. Somewhere deep in the catacombs at the CNE there must be a Sumerian tablet in which is inscribed the binary code to recreate the XLS file.

The sparsest files are those for the 2018 referendum and 2019 mayor elections, which lack most numeric identifiers (e.g. for the canton, parish, zone and the center itself) and don't come with coordinates for the centers either. A couple of other elections don't have coordinates for the centers, but they can be recovered with some manual work because there's at least a numerical ID for each center, which can be used to look up the coordinate-less centers in other elections where they do have coordinates, which works for the bulk of the centers, and then whatever is left can be manually geolocated. All in all, the most complete distributives have the following fields (each row is a voting center, so there's a few thousand rows per file, and between 10 and 20 columns):

* Name and numerical ID for the province
* Name and numerical ID for the canton
* Name and numerical ID for the parish
* Name and numerical ID for a "zone", which while not part of the administrative divisions of the country is actually very important for people-assignment purposes as we'll later see
* Name and numerical ID for the voting center itself
* Address (free text) and phone number for the center
* Whether or not the center is a digitalization center (i.e. one where results are scanned and transmitted to CNE headquarters for quicker reporting of results. Some centers, particularly those in more rural areas, aren't able to scan results, which means that all documents must be physically moved to Quito. All documents are moved to Quito in the end too, but being able to scan them is useful for the initial preliminary results)
* Number of men's and women's stations in the center, plus a total number of stations in the center which is technically redundant because it's the sum of the former two
* The number of voters assigned to that center, which is usually 350 times the number of stations in the center, but not always, since stations may not be operating at the full amount of people
* Geographical coordinates of the center, in some combination of WGS-84 (normal latitude and longitude, in degrees, but in decimal degrees rather than degree-minute-second and using positive/negative instead of North/South and East/West) and [EPSG:32717](https://epsg.io/32717) (which uses meters as its unit instead of decimal degrees and can therefore be quickly recognized because you see huge numbers like Y=9659608 instead of lat=-3.07881598). Note that there is no guarantee that, if the two coordinate systems are present in the same file, they refer to the same point! I've absolutely seen cases in which the two coordinate systems don't match on the same center, which is very much strange. It may be a copy-paste error because it felt like it was clustered and only affected some centers, though
* Finally, and very important for optimization purposes, each center carries four numbers, its start and end numbers for the men's and women's stations. More on the numbering scheme later

All in all, a good file's columns may look like this:

|Data|Column name|Assumed etymology|
|---|---|---|
|Province name|`PROVINCIA`|Self-explaining|
|Canton name|`CANTON`|Same|
|Parish name|`PARROQUIA`|Same|
|Zone name|`ZONA`|Same|
|Voting center name|`NOMBRE RECINTO`|Same|
|Number of women's stations|`JUN FEM`|Likely from "juntas femeninas" = female stations|
|Number of men's stations|`JUN MAS`|Likely from "juntas masculinas" = male stations|
|Total number of stations|`NUM JUNR`|Likely from "número de juntas receptoras del voto" = number of voting stations|
|First women's station number|`JUN INIF`|Likely from "junta inicial femenina" = start female station|
|Last women's station number|`JUN FINF`|Likely from "junta final femenina" = end female station|
|First men's station number|`JUN INIM`|Likely from "junta inicial masculina" = start male station|
|Last men's station number|`JUN FINM`|Likely from "junta final masculina" = end male station|
|Total number of voters|`NUMERO ELECTORES`|Self-explaining|
|EPSG:32717 coordinates|`X` and `Y`||
|WGS-84 coordinates|`long` and `lat`|Likely from "longitud" and "latitud"|

![a screenshot of an Excel file showing a table of voting centers, each of which has the columns mentioned just above such as location information for the center, the center's name and the counts of stations that are within it](./_resources/distributivo.png)

## The data model of the problem

Now that we can see what properties are tracked by the CNE for each center, it's possible to start theorizing. The first few columns are always for the location of the center in the hierarchy of administrative divisions that we discussed before: Province (first-level administrative division) > Canton (second-level) > Parish (third-level). But then there's a so-called Zone too, which doesn't correspond to any official division. In fact, there are no more official administrative divisions below parishes, at least as far as large cities are concerned. Any sub-parish division would be unofficial "neighborhoods" (_barrios_ or _ciudadelas_ especially if not enclosed) or "urbanizations" (_ciudadelas_ or _urbanizaciones_ especially if with limited and/or controlled access). The zones that appear as the lowest level of hierarchy for voting centers correspond well, in position and name, with the common names of neighborhoods or nearby landmarks (e.g. the zone La Puntilla (Satélite) covers the zone called La Puntilla, and the zone Estero Salado is located close to the Estero Salado, which is an estuary linked to the gulf of the Guayas river). Thus, the final hierarchy is:

Province > Canton > Parish > Zone > Center > Station > Voter

Provinces, cantons, parishes, zones and centers sometimes have a numerical ID (it depends on what election's distributive you're looking at). Province IDs are the official standard IDs that are used for national ID numbers and other purposes too (e.g. 1 is Azuay, the first province by alphabetical order, all the way to 19 which is Zamora Chinchipe. Those 19 were, I assume, the provinces at the time the numbering system was first established. Afterwards, 20 Galápagos, 21 Sucumbíos, 22 Orellana, 23 Santo Domingo de los Tsáchilas and 24 Santa Elena were gradually created). Canton and parish IDs I haven't checked, but one would hope they use the standardized geocoding that is used for the national census and other assorted statistics. Finally, zone IDs may be arbitrary or whatever happened to be on whatever database this data is stored in. It doesn't mean anything in particular as far as I know. The same goes for the center ID.

As we've discussed above, all voting stations have a number assigned to them, so voters can know that they have to go to "school X located in Y street, station 273F". Men's stations have numbers like 123M and women's stations have numbers like 123F, and 123M is _not_ equivalent to 123F, they have entirely different sets of voters and may even be in separate voting centers (though usually they are in the same one).

A key discovery that can be made using the distributives is that the numbering is reset **for every zone** (in every parish in every canton in every province). That is, each zone has one center that has 1F and 1M stations, and numbers for each zone increase from there, with no jumps and no gaps, until all people assigned to that zone have been covered. For example, here are all the centers that have province=Sucumbíos, canton=Shushufindi, parish=Shushufindi Central and zone=Shushufindi Central (what we would refer as "zone Shushufindi Central"):

![a screenshot of an Excel table showing all centers that share a zone, with arrows that indicate the progression of station numbers across the centers](./_resources/zone_counters.png)

By focusing on either the `JUN INIF` and `JUN FINF` numbers or the other pair `JUN INIM` and `JUN FINM`, it's possible to see that the Shushufindi Central zone has its own two unbroken numerical sequences, one for men's and one for women's stations. For example, focusing on the women's sequence (columns Q and R in the screenshot above), the first center handles stations 1F to 10F. Then the fourth center in the table is the one that has stations 11F to 20F. Then the third center has stations 21F to 24F, then the second center has 25F to 28F, and finally the fifth center has 29F to 33F. This same pattern repeats for every other zone: they all have a center that has its own 1F and 1M, and it goes up from there. The numbers for men's and women's stations may not go up exactly in lockstep: for example, in the screenshot above, the first center at the top is already out of sync, since it handles women's 1F to 10F and men's 1M to 14M, that is, for whatever values of X and Y there's no requirement for a center to handle XF to YF and also exactly XM to YM.

Further supporting this theory, I've also observed that the stations that aren't full (i.e. that don't have exactly 350 voters per station, but a smaller amount) are always at the tail-end of the sequence, i.e. always the highest-numbered stations that belong to that zone. For example, in the Shushufindi Central zone above, the center with the first stations, the top one, has 24 stations (1F to 10F + 1M to 14M) and exactly 8400 voters, which matches 350 voters per station. The second, third and fourth centers (by station number order, not by position in the Excel file) also have the expected number of voters (20 stations=7000 voters at 350 voters per station, 10 stations=3500 voters at 350 voters per station, and 8 stations=2800), but then the final center in the zone (the final one both by station order, and also incidentally by position in the Excel file, as it's the bottom one there too) has 10 stations but only 3213 voters rather than the 3500 it ought to have at 350 voters per station. This highly suggests that the last center couldn't be filled, that is, the last center just ran out of people that were domiciled in that zone.

In other words, it appears as if centers are placed in some kind of order (it appears random, it certainly isn't geographical e.g. from North to South, it isn't alphabetical ordering of the center names, it isn't sorting based on the number of voters per center, either from large centers to small or viceversa, and it isn't sorted, either numerically or lexicographically, on the center's numeric ID). Given the centers that share a zone (plus all their associated information), there doesn't appear to be a standard way to know in which order they'll be used. In any case, whatever the ordering rule is, once the centers are ordered they are filled to capacity, in order, as long as there's people left. This is the reason that the final center may not have an exact multiple of 350 people, because people may have run out midway. Observe:

![a diagram with people icons representing voters, voting urn icons representing centers, and colors that indicate how each center takes as many people as it can, except for the final one where people may run out before the center is full](./_resources/zonefill.svg)

Let's say that the first (for whatever mysterious order criteria is used) center has 1400 voters of capacity, then it'll get the first 1400 voters of that zone. The second one is smaller and can just handle 700 voters, so it gets that amount. Then comes a center that receives 2100 voters. Finally, the last center in the zone has 1197 voters, which isn't a neat multiple of 350 people. This means that the final center has 3 full stations of 350 people each, and finally one station that receives whatever is left, namely 147 voters. While the Excel file can't prove that it's so, it's highly likely that the station that received the smaller number of voters is the last station in the center (that is, if that center handles stations 14F to 17F, then stations 14F to 16F are probably the ones that have the full complement of 350 voters, and station 17F is the one that is half-full).

So, to summarize: voting centers sit within a hierarchy of province > canton > parish > zone > **voting center** > voting station > voter. They contain voting stations, which in turn receive voters (typically 350 voters per station, though maybe less). Voting stations are numbered (starting at 1F for women and 1M for men, and then going up from there in two separate sequences), and each voting center holds the numbers of the first and last men's and women's stations that are inside that center (so four numbers in total). The number sequences for stations are separate for each province > canton > parish > zone combination (i.e. for each zone there's a new 1F and 1M station and two new sequences starting from there). Voting centers also usually have geographical coordinates which are useful and occasionally wrong.

## Visualization of voting center locations

The Excel file (as long as it's for one of the elections that do carry geographical information for the centers) is enough to start drawing the centers on a map. I quite like [QGIS](https://qgis.org) for quick geographic visualizations, it's open source and fast and extremely powerful and quite intuitive to use and it's just a desktop application like Word used to be (before the Microsoft Copilot 365+ Office Suite, Professional Plus era), which reads and writes to a completely normal, local `.qgz` file. QGIS can read CSV files so it's enough to just copy-and-paste the table from CNE's Excel file into another document, save it as a CSV, and load it (the original file can't be loaded directly, because it's an Excel file which QGIS doesn't read, and also because it contains headers that are composed of merged cells and multiple sheets and sometimes even images, so it isn't just "the data"). Upon loading the CSV in QGIS, we can verify that the coordinates are correct:

![a map of Ecuador's continental area with all voting centers overlaid as red circles](./_resources/allcenters.png)

Of course, each of those points carries with it a bunch of attributes, one for each column in the CSV. This means that we can do fun things to the styling of the voting centers, driven by whatever attributes of the associated data we choose. For example, as we saw before, the numbering for the voting stations is shared only across a single zone, that is, each zone has its own stations 1F and 1M and so on. If we configure the layer so the color of the points is controlled by the zone ID (this is done in QGIS by configuring the Symbology of the layer to be Categorized, and then choosing the zone ID field as the value and creating a random color ramp, since zone IDs are essentially arbitrary numbers and therefore have no inherent gradient), then we can visualize the different zones by the colors of their respective centers. For example, in Quito zones are usually rather small (i.e. contain very few centers each, or more properly, there are usually few centers that share the same zone, since zones don't actually exist as separate entities, they're just the name that happens to be used by one or more centers). On a rough selection of Quito's urban-ish areas (plus some neighboring suburbia), there are about 330 voting centers that have 200 different zones between them. That means that, on average, each zone has about 1.5 centers, or in the other direction, each center can expect to share a zone with no other centers or maybe one other center. There are some zones that are shared by more centers, to be sure, I can find one zone that is shared by maybe 10 centers, but there are also a lot of centers whose zone doesn't appear in any other center. This is expressed on the map, once centers are colored by their zone ID, by centers having a lot of different colors with a few centers each, rather than a few colors with a lot of centers each:

![a map of a portion of Quito with voting centers overlaid as circles. The color of each circle indicates the zone that the respective center belongs to. There are about 140 centers and 90 different colors for them](./_resources/uio_color_zones.png)

By contrast, Guayaquil (which is an even larger city, mind you!) also has about 330 voting centers, but they are only placed on 80 distinct zones. This means that the average voting center in Guayaquil shares its zone with about 3 other centers, and in fact Guayaquil has the three largest zones in the country (that is, the zone names that more centers share): Tarqui which is shared by 57 (!) centers, Ximena with 33 centers, and Febres Cordero by 28 centers. These correspond roughly to the north half of the city, the south-east quarter, and the south-west quarter. In fact, those zones are easily distinguishable in the map by looking for colors that are used by many points: Tarqui is the purple circles on the top half of the map below, Febres Cordero is the red circles at the bottom left, and Ximena is the blue circles at the bottom right.

![a map of Guayaquil with voting centers overlaid as colored circles, whose color indicates the zone of the respective center. There are many different colors, but three of them are repeated across many centers, indicating that those three zones are used by many centers each](./_resources/gye_color_zones.png)

(me computing the "average centers per zone" metric is foreshadowing, by the way. As we'll see later, zones with many centers directly affect the unfortunate people that happen to be assigned to them, and result in large and unpredictable travel times)

### Now let's see zones

(Suggested companion page: <https://jrvs.jreyesr.com/>, which displays all the elections for which there's public data, across the entire country. It displays zones and centers, and it's possible to see how they've changed over time. It can also show the user's geolocation and the distance from that location to any particular voting center)

The next interesting way to visualize zones, apart from using the color of each center, would be to draw some sort of polygon for each zone, something like that zone's "area of influence", or the area where there are centers that belong to the zone. This isn't as straightforward as drawing, say, country borders would be, because country borders do actually exist and have a defined shape. However, electoral zones here don't exist on their own, but just as a property of (a set of) voting centers, which are points in 2D space. That is, even though there is such as thing as "the Tarqui zone" (the largest one in the country both by number of centers, and by total number of voters handled by those centers), it doesn't exist as an entity, but just as the name "TARQUI" that multiple centers happen to share. The only thing that has coordinates is the centers themselves. Now, the usual way to convert a set of scattered points into a geometric shape (a polygon) that envelops said set of points is called, in GIS parlance, [computing the convex hull of the set of points](https://atcoordinates.info/2024/09/12/points-to-areas-with-convex-hulls-in-gis/). There are other shapes that can be computed from a set of points, for example ArcGIS can compute [the convex hull, the minimum circle, the minimum rotated rectangles by area or by width, and the minimum non-rotated rectangle AKA the envelope](https://doc.esri.com/en/arcgis-pro/latest/tool-reference/data-management/minimum-bounding-geometry.html). The convex hull is what you'd get if the points were nails hammered into the map, then a rubber band was stretched over all the points and let go so it wraps the points. The convex hull is a polygon that touches the "outer" ones among the set of points, and envelops the "inner" points, or if you prefer, the "outer" points of the polygon are those that make up the convex hull, and the "inner" points are those that don't. For example, see below the zone Febres Cordero in Guayaquil, and its computed convex hull. 

{{< img_wiper >}}
![a map of Guayaquil with some dots on the locations of voting centers](./_resources/centers_fc.png "Just the points")

![a map of Guayaquil with a red polygon that envelopes all the points. The points that are directly on the polygon's boundary are colored differently than the ones that lie somewhere on the inside of the polygon](./_resources/centers_fc_convexhull.png "The points plus the convex hull computed from them. Note that the outer points and the inner points are colored differently")
{{< /img_wiper >}}

That polygon can now be considered something like the "area of influence" of the Febres Cordero zone, given that the zone itself doesn't have a boundary proper. When the same process is repeated for each group of points that share a province+canton+parish+zone, AKA "all centers of each zone", that yields polygons for each zone in the country. There are two degenerate cases that must be taken care of manually, since normal convex-hull algorithms won't handle them. One is zones that have a single center (AKA centers that don't share their zone with any others), of which there are many (in fact, that's the normal state of affairs on small rural locations that would have neither the infrastructure nor the people to warrant multiple centers, and there's also plenty of single-center zones in large cities too). The convex hull for a single point makes no sense, as it'd be a point itself, or a zero-area polygon, and the vertices of a zero-area polygon just don't make sense (does it have one vertex? Zero? Infinitely many, all in the same location, like a circle with radius 0?), so QGIS for example just refuses to compute the convex hull of a set of points that just has one element. Similarly, if a zone is made up of just two points, the convex hull (AKA the rubber band stretched over then and then left to snap) would be just a line, but a line isn't a polygon except in the same degenerate sense in which a point is "just" a line with length 0, since it'd have just two vertices (coincident with the two points that generated the polygon) and two edges from one vertex to the other and back, which would also be identical. From three points onward (as long as they aren't collinear) the convex hull can be computed normally (e.g. for three points it'll be a triangle, for four points it may be a triangle or some sort of four-sided polygon, and so on). To cover the one-center and two-center cases, we can declare that the "area of influence" for a single-center zone shall be a circle around that zone, and the "area of influence" for a two-center zone shall be a rectangle that envelops the two centers. The area of influence for a three-or-more-center zone is just the convex hull computed as normal.

With those two edge cases defined, we can plot the areas of influence of all the zones in the country, and get something like this (this is a part of  Guayaquil, which is the largest city and the one with the most complex zones by far):

![a map of Guayaquil with all voting centers marked by dots, with different colors for each zone, and polygons that wrap all the centers of the same color](./_resources/gye_zones_polygons.png)

The red lines mark the edges of the convex hulls for each zone's centers. There are many, but if you focus on a single red shape, it's possible to see the centers that it corresponds to. For example, the two green voting centers near the middle of the image above are the two centers of the Urdesa zone, and there's a red rounded rectangle that surrounds them. It's not quite a circle because that would be for single-center zones, instead it's a rectangle that is capped with semicircles on the top and bottom edges (this can also be seen as a rounded rectangle with the roundedness taken as far as it can go, it's also called a "stadium" or "pill" shape especially in [game engines](https://box2d.org/documentation/md_collision.html), where it's one of the most basic primitives for collision detection). There are also red circles scattered all around the map, those are the ones that come from zones that only appear on a single center (that center is, of course, at the center of the circle). And, finally, when there's three or more centers that share a zone, there's a normal polygon that surrounds them all. For example, see the five purple circles at the top right of the image, tagged La Puntilla - Satélite, and the red triangle with rounded corners that surrounds them. Theoretically, the convex hull of a set of points doesn't have padding around the points as the ones here do, that is, the lines of the convex hull polygon should be exactly on top of the points that define it, but for visualization purposes it's nicer to add some padding around it (which is usually called a "buffer" in GIS toolkits). The image above (and the app that accompanies this post) uses a buffer of 500 meters for 1- and 2-center zones (the circles and the capsules), and 200 meters for the other normal polygons, which looks nice enough to me. The exact boundaries of the areas are just used for visualization, not to compute anything, so the exact buffer distances aren't critical.

### Why Guayaquil in particular is unfortunate

This is in fact the ultimate reason for this post: Guayaquil's arrangement of zones can cause a considerable amount of voters to be assigned inordinately far from their homes, and in very variable places, thus teaching them "that's just the way it is" and denying them of even dreaming of a better future. Or, in other words: Guayaquil has three very large zones (by number of voters: Tarqui, Ximena and Febres Cordero) which together receive three quarters of a million voters, but the extension of these zones causes said voters to never have much hope of being assigned near their homes, except by accident, and even those fortunate enough to be assigned near their homes only enjoy such luxury on loantime and can lose it at any election. Even more, the closest to Z your last name is, the more you'll feel this effect, much like the common saying that people at the back end of an airplane feel turbulence more.

This is the Tarqui zone, covering almost the entire image (it's the blue/purple centers, and the largest red polygon):

![a map of part of Guayaquil with voting centers marked as dots and zones marked as red lines. There's a large zone that encompasses the entire screen, which is Tarqui, and about 15 much smaller zones inside Tarqui](./_resources/tarqui.png)

Also see it on the app: <https://jrvs.jreyesr.com/zone/GUAYAS;GUAYAQUIL;TARQUI;TARQUI>.

Notice, however, that the Tarqui zone isn't the only one to cover that part of the city. There are voting centers that belong to the Tarqui zone (the dark blue ones) scattered all around the place, but there are, depending on how you count, fifteen or twenty other smaller zones (the dots with other non-dark-blue colors) which partially or completely overlap Tarqui. For example, at the top left corner, there's two centers colored in light blue, which make up the zone La Florida. These zones are much smaller, there are those that are composed of just one single center, or of two, and even the largest most daring zones (e.g. Alborada in orange at the top right) only have four or five centers in total and handle 20K or 30K voters at most, whereas Tarqui the big zone concentrates 55 voting centers and 330K voters. Ximena and Febres Cordero, which are more to the south, are more of the same (a very large zone with many much smaller zones embedded throughout). In effect, these three problem zones behave somewhat like how Italy completely envelops the Vatican (as in the Vatican City nation-state, not the hill by which it's named, the technical term for that is [an enclave](https://www.britannica.com/topic/Whats-the-Difference-Between-Enclaves-and-Exclaves)), but if Italy had twenty or thirty different Vatican-like enclaves spread throughout Italy, and also France and Switzerland also had twenty or thirty enclaves each.

The reason that is a source of much confusion for voters is that, while they're geographically intermixed together (that is, voting centers for the big zone can be extremely nearby centers for the small zones, for example the zones Alborada and Tarqui each have a center that are literally just separated by a wall, they're two schools that are back-to-back in the same city block), voting centers for the big zone and for the small zones do _not_ intermix in terms of the voter population that they accept. For example, if you're registered in the Tarqui zone, you won't _ever_ get assigned to a center in the Alborada zone, and viceversa. The zone in which you're registered controls the universe of centers you may be assigned to (or, from a center's point of view, the zone it belongs to controls the universe of voters that it may receive).

For the people that are domiciled in small zones, assuming that they live reasonably close to the centers of their respective zone, there isn't much issue: they'll reliably get assigned to one of those few centers that are all more or less near each other, so any changes in voting center that they experience from one election to the next shouldn't be too drastic. _However_, the people in the largest zones (which, by virtue of those zones being the largest, are also more numerous) do get affected: first, their potential voting centers are spread over a large area (the convex hull of Tarqui's voting centers has an area of over 36 square kilometers in the latest election!), which means that any given voter can only be sure of being assigned _somewhere_ within that area, with no other guarantees. This increases both the average/expected distance to travel, and also the variability from election to election: on a very small zone with, say two voting centers that are close together, if a voter for some reason now gets assigned to another center, then it'll be "the only other center" in that zone, which is close to the first one anyways, so not much changes. By contrast, for a voter in one of the large zones, being assigned to another center can mean now going to the other side of the city.

On the other hand, Quito's centers (and associated zone boundaries) look like the image below. This is only a part of Quito (Quito is very long, narrow and mostly vertical so it's awkward to take a screenshot of Quito's map on a normal screen which is wider than it's tall), but the rest of the city isn't much different. Notice how there are many more zones, and how each zone contains fewer centers, one- and two-center zones are the norm and even the largest zones don't contain more than five or maybe six centers each. And, crucially, there's no extremely large zones that overlap many other zones, like Tarqui or Ximena or Febres Cordero do in Guayaquil:

![a map of Quito showing the voting centers and red lines that surround each zone. Most zones are very small and composed of one, two or at most four or five centers](./_resources/uio_zones.png)

For a city that only or mostly contains small zones (e.g. Quito), there are only two possibilities for each voter as shown in the diagram below: (A, red arrows) a voter is domiciled in a zone that is very close to his actual place of residence, so he'd reliably be assigned to a nearby voting center (possibly always the same one, if that zone only contains one center); this is the optimal case, or (B, blue arrows) a voter is domiciled (i.e. registered to vote in) a zone that is far from his place of residence, in which case he'll reliably be assigned to a far away center, but since zones are small it'll always be the same area of the city, at least. This is denoted by the blue arrows from B, which are roughly the same length and point roughly in the same direction, despite being long.

![a diagram containing four equal-sized circles that don't overlap, which are voting zones. Two short arrows that start and end inside one of the circles indicate possible assignments of a voter to the closest zone. Three long arrows that start outside of the circles and end inside one of the circles indicate possible assignments of a voter to a zone that is far away](./_resources/smallzones.png)

Cities that also include large overlapping zones, on the other hand, cause voters to be assigned anywhere inside that area, which creates a new possibility (C, green arrows) in which a voter can be assigned near or far, unpredictably. This holds even if, as is the case in the image below, the voter actually lives very close to a voting center that belongs to another zone, since voters don't ever cross zone boundaries. Notice how the green arrows for C all come from inside one of the small circles (which would be an enclave zone inside the big zone), but that doesn't mean the voter is assigned to the small zone's centers. If the voter is registered to vote on the big zone, then to the big zone he'll go, even if passing nearby centers on the way that would be far more desirable.

![a diagram containing four small circles for voting zones, and a fifth circle that encompasses the other four. Seven arrows of varied lengths point at various points inside the large circle, indicating how a voter may be assigned anywhere in that area](./_resources/largezones.png)

This, of course, means that people (particularly in Guayaquil) who are registered on large zones may substantially reduce the distance to their assigned centers by changing their electoral domicile to a smaller zone. Now, of course, it could be argued that such large zones should not exist to begin with, the CNE clearly knows what small zones are and how to use them exclusively in a large city (see Quito!), it's just that Guayaquil doesn't get such a luxury. Or maybe big zones are present due to, for instance, them having existed since forever (the publicly available data only reaches back to 2017, so who knows how things were arranged before that), but even in that case, they could very well be removed from existence and their centers assigned to much smaller zones. However, that doesn't happen for some reason. At least the three big zones in Guayaquil aren't receiving _more_ voters over time (for example, Tarqui handled 338K voters in 2017, and 336K voters in 2027), so the number of people affected doesn't get worse over time, but they do keep expanding geographically, Tarqui is the worst offender here as it grew from 9 km² in 2017, to 27 km² in 2021, 35 km² in 2023, 38 km² in 2024, and it now sits at 40 km². This is the potential area to which voters that are registered in Tarqui can be sent to, and as it becomes larger and larger the average travel distance also grows. Instead of adding new centers to the big zones and pushing out the boundaries even more, those new centers could be added to smaller/more granular zones, either ones that already exist or entirely new zones (but small ones, not large ones!)

Arguably, there may be an issue when creating all-new zones (or, more precisely, assigning voting centers to new zone names that didn't exist before), since centers need people to also be assigned to those zones in order to work. And, before a zone exists, there is no one assigned to it... because it doesn't exist, of course. Or, to put it another way, zones that don't exist don't have any reason to exist either, as there's no people assigned to the non-existent zone and just waiting for a center to be assigned on it to just start merrily casting votes. And so, it could be argued that simply "creating new zones" and assigning centers to them would have no effect, since those new zones would have no people to serve. However, I don't believe that to be an issue, since the CNE is, somehow, capable of introducing new people into electoral zones, which is in fact a normal part of their operation, which they must perform with everyone who becomes of voting age. Upon becoming 16 years old, every Ecuadorian gets inducted into the voter rolls, which involves assigning everyone into a zone, through some unknown mysterious set of criteria. I can easily see them using civil registry information to determine the province of each new voter, such as where was the most recent copy of that person's national ID card requested. However, attempting to use the location where a voter's ID card was last printed as that person's voting location wouldn't be a smart idea at all, since there are relatively few places (in the country) where ID cards are emitted from. Large cities definitely have a Civil Registry office, but smaller ones won't. And even in large cities, there may only be two or three large Civil Registry offices in the city, which would be extremely low-resolution information to infer the voter's optimal parish and zone from, and there's also a bunch of smaller offices in e.g. shopping centers, but usage of those doesn't necessarily correlate with place of residence. For smaller villages, I understand there's also Civil Registry mobile brigades that just [roam the country](https://www.registrocivil.gob.ec/brigadas-moviles-de-cedulacion-en-coordinacion-entre-registro-civil-y-conadis/) and emit ID cards on demand, especially focusing on hard-to-access areas or those whose residents would have difficulties reaching a normal office. Those may work to locate people down to a particular village, perhaps. Or newly-added voters may have My First Voting Zone! assigned based on census information, which does take personal information (national ID number) and house-level information (which locates people down to a block of buildings at most, possibly even more precise than that). Census information can be up to 10 years old, since that's the census frequency, but perhaps that's deemed acceptable. Or maybe family information is used and new voters are assigned to the same province+canton+parish+zone where their parent(s) are already registered to vote. Who knows! In any case, upon turning 16 people do get assigned to a zone somehow, and if it's good enough to choose the zone for freshly-created voters, then it's good enough to choose the voters for freshly-created zones too.

However, this means relying on the CNE itself to do something, which as we said at the start of the post is _not_ the theme this year[^3]. Instead, we want to help people Help Themselves And Take Matters Into Their Own Hands In View Of The Government's Manifest Incompetence and change their assigned zone themselves, without waiting for a CNE optimization that will never come.

## Optimization of zone assignments

### How to change your zone

So, people want to change their voting centers (right? They better, this post is coming out one way or the other). This is easily (since [the start of 2026 only, apparently, so quite new](https://www.ecuavisa.com/ecuador/cne-habilita-servicio-permanente-cambio-domicilio-electoral-20260120-0111.html)) done online on [a CNE-provided webpage](https://www.cne.gob.ec/servicios-en-linea/), which [according to the FAQ](https://www.cne.gob.ec/faq/#elementor-tab-title-1429) only requires a) the voter's physical ID card and b) not having any outstanding fines to be paid (e.g. for not having voted). Changing electoral domiciles requires taking a selfie of the voter holding his ID card, presumably as some sort of proof that the person indeed wants to change his electoral domicile. There's no information on whether changes will always be automatically approved, or if it needs to go to the Great Hall Where Peasants' Requests Are Requested, whereupon The Royal Presence will decide whether or not to grant the humble petition petitioned by the party of the first part. Who knows!

Anyways, let's create an account, and go to the "Integrated System for Domicile Changes - Permanent Processes" module (you have to appreciate how they call them "modules", as is expected of enterprise software developers everywhere, at least around these parts. Do enterprise developers in other countries also love calling everything "modules"?). After confirming the current domicile, we go to the next page, choose the option called "Electoral Address" and we see... four dropdowns, titled (in order) Province, Canton, Parish and Zone! Who would have thought?

![a screenshot of a web form for changing a person's electoral domicile, which shows four dropdowns for choosing a province, a canton inside the province, a parish inside the canton, and a zone inside the parish](./_resources/cneapp.png)

Now, this isn't the suggested way of using the app. The normal way is by choosing an "Exact Address" (not an Electoral Address), in which you only pick a province+canton+parish (which are the real administrative divisions that people would be aware of), and then a map appears below in which you're supposed to click on your place of residence, after which the app magically chooses a zone for you. There's also a search via postcodes (which hangs! Yay! Apparently Ecuador's post is still down, I thought it had been resurrected a few years ago), or via a code that is unique to the electricity meter that measures and bills a home's electricity consumption (those are also geolocated down to a meter or two of precision, across the entire country, so it makes sense to use them as a proxy for the user's home). But for some reason (not that I'm complaining), they've also provided a way for Very Expert & Advanced voters to just bypass CNE's choice of the optimal center for you, and they just let the user choose it directly, via the Electoral Address option.

### What to change your zone to

So, since the domicile change application supports just specifying a province+canton+parish+zone, all that's left is to determine which would be the appropriate choice.

For some situations, especially when there's one obvious optimal choice and no competing alternatives, it's probably enough to just look at the map, locate your home, and pick the nearest zone. For example:

![a screenshot of a map of part of Guayaquil, with an arrow that says "You are here" and points to a location near the only voting center of a zone](./_resources/you_are_here_easy.png)

That person has very little to deliberate on, as there's a very clear zone to change to (Alborada Oeste in that case): it has a single center, which means that by changing into that zone the voter is sure to be sent there, as long as no other centers are added to the zone in future elections, and it's very close to the voter's home. However, other cases may be more ambiguous:

![a screenshot of a map of part of Guayaquil, with an arrow that says "You are here" and points to a location that is close to two different zones](./_resources/you_are_here_difficult.png)

This one is more difficult. Should that person change his domicile to the El Cóndor zone or to Alborada Oeste? (Although, if that person is right now domiciled in Tarqui, then either one is preferable. Whichever one, just get out of the big zone). The naïve approach would be to see that the nearest center is in El Cóndor, therefore the voter should move there. However, El Cóndor, although it's true that it has the nearest center to the person's location (the brown center at the lower corner of the El Cóndor triangle), also has other centers which are farther away. And people can't control the exact center they get assigned to, just the zone, and then they get assigned to _some_ center that is in that zone. So, our hypothetical voter who changes to El Cóndor hoping to go to that very close center may indeed get that center, but he may also get one of the other centers that are more to the North and farther away. By contrast, since Alborada Oeste has only one center, then that's guaranteed to be the center used, so in effect there's a possible tradeoff between minimum distance and expected/average distance (or we could also measure the worst case, if we're being ~~pessimistic~~ realistic, in an attempt to take Mr. Murphy's well-known influence into account).

To formalize that, given a person's place of residence, we'd want to suggest the zone which has the smallest "distance" to the person, according to some calculation. Now, technically distance between "a person" and "a zone" doesn't exist, a zone isn't a location in space to which distance can be measured. What exists are the distances between the person's location and the _centers_ that belong to the zone, so we need a way to convert all those distances into a single number for the entire zone. And then, we need to rank the zones by their distance-ish metric, in ascending order, and suggest the first one.

To reduce all the person->center distances into one single number, one obvious candidate is to compute the average of all the distances to all the centers of the zone. This would naturally favor zones whose centers are closer to the person, and punish zones that are far from the person or that, despite the person being inside the zone's convex hull, are large and contain many centers (as is the case with Tarqui, Ximena and Febres Cordero), since the spread-out centers would also have large distances to the voter and thus push the average up for that zone, which makes it less desirable (since we're choosing the zone with the smallest distance). One refinement here is to not just compute the average of the distances to the centers (that is, if the zone has 5 centers, compute the person's distance to each, sum all and divide by 5), since that doesn't take into account whether centers are big and receive fifty thousand voters, or just a tiny school that receives a couple thousands of them. Therefore, it makes sense to actually compute a _weighted_ average of distances to centers, where the weights are the number of voters handled by each center. That is, if a zone has two centers, one which handles 700 voters and another which handles 350, then the distance from the voter to the first center should weigh twice as much as the second center's distance, because the first one has twice as many voters and therefore, absent any more information, the voter is twice as likely to end up in the first center as he is to end up in the second.

### Pareto optimality

Just using this criteria should be perfectly fine for most people, especially those who are just attempting to flee the large zones that wish to send you on a journey worthy of Jules Verne, and a different one each election also. However, we can ~~complicate~~ enhance this further by introducing a second metric to concurrently optimize for. The main idea is that, while minimizing the average distance is fine, some people may also value consistency of assignments across elections, for whatever reason. That is, some people may prefer to have a stable distance, even if slightly farther, than a shorter (average) distance but with more variability[^13] and therefore the possibility of being sent further away. It's much like the classical [accuracy vs. precision](https://chem.libretexts.org/Bookshelves/Introductory_Chemistry/Introductory_Chemistry_(CK-12)/03:_Measurements/3.12:_Accuracy_and_Precision) distinction, some people may value accuracy more (shorter average distances) even if lower precision (more variability from one election to the next), whereas other people may be willing to lose some accuracy (having to go further, on average) in exchange for increased precision (smaller changes across elections, ideally no changes at all). Reducing variability is achieved by preferring zones with fewer voting centers (at the extreme, which is a zone with a single voting center, the inter-election variability is zero as long as no more centers are added to the zone, since a person that is registered in that zone will repeatedly, reliably get assigned to that center, because it's the only option available)

Much like the average is the standard way of computing... well, the average value of a set of numbers, the standard way of computing the variability/spread of the same set of numbers is the standard (heh) deviation (or the variance, which is the square of the standard deviation so they are uniquely related, but the standard deviation has the advantage that it has the same units as the numbers being measured). Assuming the numbers being measured are drawn from a normal distribution (the statistician's super-ultra-secret weapon is to assume normality, by the way), then the average ± the standard deviation should encompass about 68% of the values, ± 2 times the standard deviation should encompass about 95% of the values, and ± 3 times the standard deviation should encompass about 99% of the values. Of course, if the source data isn't drawn from a normal distribution then all bets are off, but the standard deviation is still a number that can be computed from the source data, and it still captures the idea of how spread out or variable the data is (in the extreme, if all the source numbers are exactly the same, the standard deviation is zero. It can only go up from there as the source numbers become more and more variable). In this post's scenario, computing the standard deviation of a person's distance to all the centers in a zone produces one number for each zone, also in units of distance (meters or kilometers), which indicates the variability of the distances that person could expect on the long term, after being repeatedly assigned to that zone over multiple elections. For example, for a zone that has only one center, the expected distance always has zero standard deviation, because no matter how many times the voter is assigned to a center in that zone, since there's only one center, the distance will always be the same and thus have zero variability (the average won't be zero unless the voter happens to live in the voting center, but the standard deviation will be zero). By contrast, larger zones will have a larger standard deviation, since the distances from the person to all of the zone's centers can vary, especially if the person lives somewhere inside the zone's convex hull: there may be some centers in the zone that are very close to the voter's residence, but others will be farther away, which increases the standard deviation.

The application assumes that people will prefer lower average distances and also lower standard deviations. Maybe there's some thrill-seekers that would prefer zones with a higher standard deviation, in the spirit of having new experiences and visiting new and interesting places every election, but honestly at that point I can't help you. Just get domiciled in a big zone and the CNE will be more than happy to give you new experiences and places to visit every couple of years. For the rest of us, smaller average and smaller variation is better.

However, now that each zone is graded on two different criteria (average distance and standard deviation of distances), they can no longer be cleanly ordered from smaller to larger numbers, as they can be when there's a single number that describes each zone. Formally, this is because the less-than-or-equal operator over the real numbers defines a total order, whereas higher-dimensions such as 2D coordinates (which are what happens when each zone is described by two or more metrics) don't have a clear total order relation (there's several orderings that can be defined such as lexicographical or product ordering, but neither of these is completely equivalent to the less-than or greater-than relation on normal numbers). Or, to put it otherwise, given a number line and two points on it there's a very clear notion of which one is larger (the one more to the right), whereas given a number _plane_ and two points on _it_ there is no longer one clear answer (is it the one farther from the origin? the one that is more upwards? the one more to the right?). Or to put it *other*otherwise, it may very well be the case that we find two zones, one with better (smaller) average distance but worse (larger) standard deviation, and another with worse (larger) average distance but better (smaller) standard deviation. The app uses the weighted standard deviation, using a formula that is very similar to that of the weighted average (it's the same as the usual standard deviation, but multiplying by the number of voters in each center and then, instead of dividing by the number of centers, doing so by the number of voters summed across all centers). This is for the same reason that the weighted average was computed: to give more influence to larger centers, since they serve more people and thus any given person has a larger chance of ending up in a larger center than in a smaller one.

The concept of [Pareto optimality](https://web.stanford.edu/group/sisl/k12/optimization/MO-unit5-pdfs/5.8Pareto.pdf) comes up sometimes when discussing situations that have that kind of tradeoffs (that is, it may be possible to enhance one of the desired quantities, but at the cost of worsening another). However, not _all_ choices between two options have tradeoffs. Consider:

1. A zone that has 1km average distance and 1km standard deviation
2. A zone that has 1.5km average distance and 0.5km standard deviation
3. A zone that has 1.8km average distance and 0.8km standard deviation

Zones 1 and 2 do present a tradeoff: 1 has better average, but 2 has better standard deviation. The same thing happens for 1 and 3, 1 has better average but 3 has better standard deviation. However, 2 and 3 do _not_ present any tradeoff, and there's definitely a single best choice between them, namely 2, which is better both in average (1.5 vs. 1.8km) and standard deviation (0.5 vs 0.8km). It is said that zone 2 _dominates_ zone 3, because 2 is better than 3 in all respects (given this very myopic view of the world where the only thing that matters is two numbers. Real-world considerations may vary). However, between 1 and 2 (or 1 and 3), neither of them dominates the other, which is the fancy way of saying "it depends". However, given that 2 dominates 3, that means that whatever choice is made may safely ignore 3 (because, if you were intending to choose 3 for whatever reason, you may as well choose 2, you'll get a strictly better deal in both metrics and won't have to sacrifice anything). That is, there's two classes of choices: those that are dominated by at least one other choice, and those that aren't dominated by any others. (Note that domination relations can be chained, if there were another zone 4 with 2km average and 1km stddev, it would be dominated by 3, which in turn is already dominated by 2. That would put 3 and 4 in the dominated-by-at-least-one-other-choice class, and 1 and 2 in the not-dominated-by-any-others class). Those choices that are not dominated by any others are called _Pareto-optimal_, or that they make up the _Pareto frontier_, whereas those that are dominated by at least one other are called _Pareto inefficient_ or suboptimal, and the act of switching from a choice that is dominated by another to the choice that dominates it is called a _Pareto improvement_ (also described as "improving one or several metrics without harming any others", or a no-brainer incremental improvement). Whichever choices are left after discarding those that can be Pareto-improved form the Pareto frontier, which is the set of choices across which tradeoffs must be made, which can't be mechanically optimized anymore. Pareto-optimality is thus a neat way of capturing tradeoffs rather than discarding them in the pursuit of a single number, while still being able to discard any "redundant" choices that are clearly worse, in all relevant metrics, than some other choice.

For optimal zone selection, the Pareto frontier is made up of the zones that have better average distance but worse standard deviation (or viceversa) than another zone (i.e. zones 1 and 2 in the example above), while the suboptimal region contains all zones that are worse in both respects that some other zone (i.e. zones 3 and 4). Each possible user location has its own set of Pareto-optimal zones (because which zones are best for you depend on where exactly you live). By messing around with my reported geolocation, I've mostly seen that each possible voter residence location may have one or two Pareto-optimal zones, but I've seen up to four. Whether the Pareto-optimal set contains just one zone or more than one depends on whether the closest average zone to the user is a zone with only one center or not. For example, let's consider a voter who somehow lives in the air traffic control tower of Guayaquil's airport:

![a photo of the air traffic control tower in Guayaquil's airport](./_resources/atc.png "Typical Guayaquilean residence, colonial style, built circa 2006")

which looks like this on the map, with all nearby zones:

![a map of the vicinity of Guayaquil's airport, showing a simulated voter's location and all nearby voting centers and zones](./_resources/atc_map.png)

That voter has multiple choices: there's the Atarazana zone to the south (in green, one center), the Garzota zone to the northwest (in violet, one center), and of course the Tarqui zone (in blue, the big one, many many centers). We're ignoring Samborondón/La Puntilla to the east (purple, one center visible) because our ATC tower resident knows that to get there you have to cross the bridge to Samborondón, which is sure to become a bottleneck on election day (it does so even on non-election days, plus it's farther away anyways and thus Pareto-suboptimal). And technically our voter has _all the zones in the country_ available as choices (most of them horribly bad, but choices nonetheless). After computing the average distance (weighted by the number of voters in each center as described previously) and the standard deviation (weighted in the same manner) for each zone in the country, our voter sees this page:

<https://jrvs.jreyesr.com/optimize/-2.1602498%2C-79.8814398>

![a screenshot of a web application that suggests the best zone for the user, and also lists five other options that aren't optimal below the optimal one](./_resources/atc_optimizer.png)

This page tells the voter that his optimal zone is Atarazana, for its average distance is 1.36km and its standard deviation is 0 (as expected, since the Atarazana zone has one center and thus only one possible distance and thus no variation in that metric). Given that it has zero standard deviation, we know that the Atarazana zone (in this particular case; in the general case, it'll be whichever zone with one center has the smallest distance to the user's location) will be in the Pareto frontier, since it can't be dominated by any others (since, to dominate Atarazana, there would need to be another zone that is better than it both in average distance _and_ standard deviation, but Atarazana has a standard deviation of 0 and the standard deviation, which is the square root of the variance, can't be negative, so there's no possible zone that can offer a better deal than Atarazana in both dimensions). And for that particular voter residence, the Atarazana zone _also_ happens to be the one with the smallest average distance, thus making it the sole winner of the Pareto optimality contest. All other zones can at best match it on standard deviation, since it's already as good as it can get, and they're all worse on average distance, which means that, for a voter who resides in the ATC tower of the José Joaquín de Olmedo International Airport (IATA code GYE, ICAO code SEGU), the optimal zone is Atarazana, no questions asked.

Just for fun and to encourage some personal exploration of alternative choices, the app also presents the top 5 choices that aren't Pareto-optimal, ordered by average distance. This is to cover, for example, cases in which the "optimal" choice (as far as the app is concerned) happens to be somewhere that would be obviously stupid to a local resident. For example, since averages and standard deviations are computed from the straight-line distances, not real-world travel distances such as on roads or walkways, it could be possible that the optimal choice is across a river with no way to cross it, or through a very unsafe part of town, or through a street that has been closed for years for renovations, or requires traveling on a street that is a main artery for election day traffic and thus always jams up on those days. In those cases, one of the Pareto-suboptimal choices may still be preferable to the blind optimal choice(s) made by the app, so the app shows the 5 non-optimal choices that are the least bad in respect to average distance.

Another way of visualizing the choices, both optimal and suboptimal, is via a scatter plot (_not_ called a Pareto chart, by the way! That has [a particular meaning](https://kaizen.com/insights/pareto-chart-improvement-efforts/) and it isn't a scatter plot) in which each axis corresponds to one of the measured metrics. Here, X is the average distance, and Y is the standard deviation. Each point is one zone with its associated X and Y values, computed against the user's current location. Zones that are Pareto-optimal are shown in blue and with larger points, whereas zones that are Pareto-suboptimal are shown in yellow and smaller. For our voter who lives in the ATC tower, this is the corresponding scatter plot of zones:

![a scatter plot with one large blue circle towards the bottom left, and several small yellow circles to the right and/or upwards of the blue circle](./_resources/atc_scatter.png)

The Atarazana zone is the large blue circle at the bottom of the chart. It's part of the Pareto frontier since it isn't dominated by any other zones, which means that there are no other zones that are better than it both in average and standard deviation, which in this plot means that it doesn't have any other zone that is simultaneously more to the left (better in average) and lower (better in standard deviation) than it. The small yellow dots are some zones that aren't part of the Pareto frontier, in this case all due to being dominated by the Atarazana zone (and possibly by each other, but definitely by Atarazana), which can be seen in the chart as all of them being more to the right (worse average) and higher (worse standard deviation) than Atarazana. Note that, in order to reduce the number of optimal zones, we consider that zone A dominates zone B if they have one metric with the same value, but A is better in the other one (here, there are many zones whose standard deviation is 0 like Atarazana, so it could be argued that they aren't _worse_ worse than Atarazana in _both_ dimensions, but since they have the same value for Y and a worse value for X, we still count Atarazana as dominating them). 

By contrast, here's another location in Guayaquil, the one with the most Pareto-optimal choices (four of them!) that I've been able to find. It's to the west of Alborada, in the Juan Montalvo area:

<https://jrvs.jreyesr.com/optimize/-2.125%2C-79.918>

It has four optimal zones and also displays five other non-optimal zones. Below is a gallery with all nine choices, click on the arrows to the left and right of the images to browse them and compare the distances.

{{< gallery instant=true >}}
![a screenshot of a map showing part of Guayaquil, a person's location and several voting centers. There are lines connecting the person's location to the voting centers of the El Cóndor zone](./_resources/elcondor_1.png "Optimal choice 1, zone El Cóndor")
![a screenshot of a map showing part of Guayaquil, a person's location and several voting centers. There are lines connecting the person's location to the voting centers of the Juan Montalvo zone](./_resources/elcondor_2.png "Optimal choice 2, zone Juan Montalvo")
![a screenshot of a map showing part of Guayaquil, a person's location and several voting centers. There are lines connecting the person's location to the voting centers of the Quinto Guayas zone](./_resources/elcondor_3.png "Optimal choice 3, zone Quinto Guayas")
![a screenshot of a map showing part of Guayaquil, a person's location and several voting centers. There are lines connecting the person's location to the voting centers of the Alborada Oeste zone](./_resources/elcondor_4.png "Optimal choice 4, zone Alborada Oeste")
![a screenshot of a map showing part of Guayaquil, a person's location and several voting centers. There are lines connecting the person's location to the voting centers of a zone](./_resources/elcondor_5.png "From here one are the top 5 suboptimal choices")
![a screenshot of a map showing part of Guayaquil, a person's location and several voting centers. There are lines connecting the person's location to the voting centers of a zone](./_resources/elcondor_6.png " ")
![a screenshot of a map showing part of Guayaquil, a person's location and several voting centers. There are lines connecting the person's location to the voting centers of a zone](./_resources/elcondor_7.png " ")
![a screenshot of a map showing part of Guayaquil, a person's location and several voting centers. There are lines connecting the person's location to the voting centers of a zone](./_resources/elcondor_8.png " ")
![a screenshot of a map showing part of Guayaquil, a person's location and several voting centers. There are lines connecting the person's location to the voting centers of a zone](./_resources/elcondor_9.png " ")
{{< /gallery >}}

There are four zones (the first four in the gallery above) which are Pareto-optimal. In increasing order of average distance (but, at the same time, decreasing order of standard deviation), they're the El Cóndor, Juan Montalvo, Quinto Guayas and Alborada Oeste zones. El Cóndor has the lowest average distance (0.7km) but a fairly high standard deviation due to it having multiple centers whose distances to the user vary quite a lot. Then they start becoming worse on average distance, while at the same time becoming better on standard deviation. This sequence of tradeoffs ends on the Alborada Oeste zone, which has comparatively much worse average distance (1.9km) but the best possible standard deviation (zero, owing to it being a single-center zone which can't therefore have any standard deviation other than zero). A user may reasonably want any of those, maybe the lowest-average zone so walking there is more feasible, or other people may prefer the single-center zone so an entire family (or even non-family such as friends or acquaintances that live nearby) can carpool and vote there in a single trip, as opposed to zones with more centers where a group of people can be split, which becomes more likely the more centers a zone has.

And the scatter plot of all the Pareto-optimal zones and some suboptimal zones too:

![a scatter plot with average distance in the X axis and standard deviation in the Y axis, with four large blue circles joined by square blue lines placed diagonally towards the bottom left of the chart, and multiple smaller yellow dots located upwards and to the right of the blue circles](./_resources/elcondor_scatter.png)

We can also see all the optimal (and suboptimal) choices in the scatter plot, this time they do draw a Pareto frontier. It's the blue line that runs between the blue circles and has a stairstep shape. The Pareto frontier delimits the area where possible new optimal choices may appear (towards the bottom left corner, the origin) and separates it from the area where, if a new choice lands, it's definitely not optimal because it's dominated by one of the choices that already exist (if it happens to land towards the upper right corner). In fact, the Pareto frontier is the result of drawing two lines from each of the currently-known optimal choices, one from its position straight up and one from its position to the right. That rectangle (for each choice/voting zone) is the area which is _dominated by_ that choice (because every choice, when we're aiming to minimize both the X and Y dimensions, will dominate other choices that have higher X and Y coordinates than itself, AKA other choices that are more up and to the right than itself). So, given all the optimal choices and their respective rectangles thrown towards the upper right quadrant, the combination of all those rectangles is the area that is already dominated by a choice, and anything that lands there can't possibly be an optimal choice. If, however, another choice comes in that is towards the bottom left half of the plane (as seen from the Pareto frontier), then that is a new Pareto-optimal choice (and it may, in the process, suppress some of the current optimal choice(s) due to them becoming dominated by the new incoming choice).

### Okay, fine, let's listen to the CNE, just a bit

If you're an Ecuadorian citizen and go to change your electoral domicile on the new CNE-provided webapp (<https://servicios.cne.gob.ec/camdom/camdom>, though that complete URL is decorative anyways, if you navigate directly to it then it won't work, go figure), one of the ways to choose a new domicile (in fact, the recommended one, by virtue of it being the first and default one) is by "Exact Address". This mode asks for a province, canton and parish, which most people would know about their place of residence. It then displays a map which shows that parish's rough outline. I assume you're then supposed to locate your home in the map and click on it. It then loads for a bit, and finally it displays an outline in blue, and a popup containing the names of a province, canton, parish and zone.

{{< video "./_resources/cne_optimal.webm" >}}

This zone is the new electoral domicile that the voter will change into, if he then continues with the process, which involves taking a selfie while holding the voter's national ID card, giving a phone number, home address and email (why though? You already need an email to log into <https://servicios.cne.gob.ec>), and ticking a checkbox that says "I consent to having my electoral domicile changed".

The interesting part is that they clearly have some list of the areas that are optimal for each particular point, that is, for each electoral zone, which area of the country's territory has that zone as its "best" choice. Whoever developed the CNE app even makes things easy, just a matter of opening that very advanced hacking tool known as "the browser Developer Tools panel" (using the very advanced hacking key F12 or the very advanced key sequence Ctrl+Shift+I, of course), and then observing that there's a log line that prints `this.zonasCollection: (an object)`. Upon expanding that object, we see that it's a FeatureCollection (which indicates it's [a GeoJSON object](https://geojson.org) AKA [RFC7946](https://www.rfc-editor.org/info/rfc7946/), GeoJSON is the standard that has the concept of a FeatureCollection which contains Features). Its name is `SHP_ZONAS_corte_2026-07-27`, which suggests it comes from a [Shapefile](https://doc.esri.com/en/arcgis-online/latest/reference/shapefiles.html), which is a different data format but roughly similar in usage and data model to GeoJSON.

![a screenshot of the CNE app for changing electoral domiciles with the DevTools panel open, which shows that the code for the app prints "this.zonasCollection" with over 2K zones](./_resources/cne_devtools.png)

The Network tab shows that, when loading the domicile change page, a request is made to the URL <https://backend-apps.cne.gob.ec/repository/api/File/Get?file=camdom/shapes/ZONAS_ELECTORALES_2024_SIM.zip> (this can be found by filtering for the term "zona" on the requests view, otherwise it can hide among a ton of other requests). This URL doesn't require authentication and visiting it triggers a file download, it appears to be just some sort of file server. The file that it downloads is a ZIP file which contains five files, which [are normal parts](https://desktop.arcgis.com/en/arcmap/latest/manage-data/shapefiles/shapefile-file-extensions.htm) of a Shapefile, all with the same base name but different extensions. The `.shp` file itself contains the geometries of the zones, the `.shx` file contains "an index", and the `.dbf` file contains any data that is linked to features, polygons in this case. There's also a tiny (5 bytes) `.cpg` file that contains the text `UTF-8`, which indicates that all other files should be interpreted as UTF-8, and a `.prj` file that contains [a WKT CRS string](https://uw-cryo.github.io/3D_CRS_Transformation_Resources/wkts/) which defines the coordinate system used in the file, which incidentally is UTM zone 17S, the typical UTM zone used near Ecuador. That set of files contains the information that they use to decide what zone to recommend to people depending on where in the map they click. Let's open it on QGIS and have a look:

![a map of Ecuador with blue outlines overlaid indicating optimal areas](./_resources/cne_optimal_qgis.png)

Oh hey would you look at that. It certainly looks like a collection of polygon features! If we zoom closer into Guayaquil and use the Identify Features tool on the polygon that is covering the airport's air traffic control tower, we see that each polygon has some properties linked to it:

![a screenshot of QGIS showing a set of blue zones, one of them is selected and highlighted in red, and a panel to the right shows that the selected zone has attributes for the name and code of a province, canton, parish and zone](./_resources/cne_optimal_attrs.png)

Each polygon has eight properties or attributes, that is, the name and code for a province (`PROVINCIA` and `CODPRO` respectively), canton (`CANTON` and `CODCAN`), parish (`PARROQUIA` and `CODPAR`) and zone (`ZONA` and `CODZON`). These aren't polygons generated in the same manner as our convex hulls computed from the set of voting center positions for each zone; their boundaries are much more detailed and they nest with each other with no gaps, like puzzle pieces. They appear to be more to be interpreted like "if someone lives somewhere within this polygon, suggest that they vote on the zone that this polygon has as attributes", which is probably what the CNE app does when you click on the map: try to find the polygon that contains the clicked point (of which there shouldn't be multiple, since these polygons don't seem to ever overlap, so there shouldn't be any point which is contained within several polygons), then read the province+canton+parish+zone from that polygon, and suggest that to the user. I don't know how they handle people who click on a point that isn't covered by any polygon, which do exist (see two images above, there are gaps in the country's territory that aren't enveloped by any polygon).

<https://jrvs.jreyesr.com> now integrates that information alongside the computed Pareto-optimal zones, just so the CNE can't complain that we're entirely ignoring their hard work:

![a screenshot of the web app that lists two separate "optimal zones", the one that is defined by the app itself and the one that the CNE suggests](./_resources/cne_optimal_suggestion_1.png)

It appears as a line of text that says "CNE thinks you should go here", because that's literally all you can say from this dataset. There's no reason for that suggestion, just that since the user's location is inside polygon X, then X's province+canton+parish+zone is where the user should go. The app shows that and also its own Explainable&trade; Reasoned suggestions (see, unlike the CNE suggestions, I have _evidence_ for what the app suggests, and I can _prove it_. You don't need to trust that what I say is in fact the optimal zone, so you can be sure I don't have any nefarious purposes and am not taking money from Big Voting to present sponsored zones that are suggested despite being suboptimal)

![the Pepe Silvia meme from It's Always Sunny In Philadelphia showing a character going on a conspiracy rant in front of an evidence board covered with papers and red twine](./_resources/pepesilvia.png)

Ahem.

So yes, the app also includes the CNE suggestions alongside the app's own. Sometimes they coincide such as in the screenshot above, where the CNE-suggested zone is one of the Pareto-optimal zones computed by the app. But sometimes, they _don't_ match, for example if our hypothetical resident of the airport's control tower wished to change his electoral domicile, he'd go to the app provided for that purpose, click his residence location, and he'd be assigned to the Garzota zone. However, our app sees all and reveals The Hidden Truth, which is that Garzota is _not_ the optimal zone!

![a screenshot of a map showing two different "optimal zones", one suggested by the app and a different one suggested by the CNE. The one suggested by the CNE is in the list of non-optimal zones](./_resources/cne_optimal_suggestion_2.png)

The _only_ optimal zone for ATC tower residents is Atarazana, at 1.4km average distance and zero standard deviation (because it's a single-center zone). However, the CNE wants to send people to Garzota, which is 1.9km away and has zero standard deviation too, therefore it's strictly worse on the average distance metric and equal in standard deviation, therefore the Garzota choice is dominated by the Atarazana choice and it can't ever be Pareto-optimal.

This can't even be salvaged by charitably assuming that the CNE-generated polygons take into account the real-world distance such as on roads, rather than the straight-line distance that the app uses everywhere (since it's much easier to compute, especially in bulk, which we do need since the optimization needs to compute the distance from the person to every voting center in the entire country). Google Maps can be used to get the distance over roads, assuming the voter will take a car. The Atarazana center is 2.7km away from the ATC tower by car, whereas the Garzota center is 5.5km away, so over twice the distance! To be sure, the travel times don't show that much of a difference (7mins vs. 9mins), but that is computed on a Sunday night with very little traffic. You can bet that on election day the distance will be much more relevant, because pretty much every major road jams up and becomes a bottleneck.

{{< gallery >}}
![a screenshot from Google Maps showing the best route between a person's location and a school in the Atarazana zone, which is 2.7km by car](./_resources/cne_optimal_atarazana.png "Atarazana, the *real* optimal choice")

![a screenshot from Google Maps showing the best route between a person's location and a school in the Garzota zone, which is 5.5km by car](./_resources/cne_optimal_garzota.png "Garzota, the false optimal choice that some people want you to believe is the real optimal choice for some nefarious purpose")
{{< /gallery >}}

See? They were in fact lying. Don't trust them. Trust me instead. I'm not lying, and this sentence isn't a lie.

## The final optimizer

<https://jrvs.jreyesr.com/optimize/-2.125%2C-79.918> (or other similar pages, the exact URL varies depending on the exact location of the user) extracts the latitude and longitude from the URL (this is so optimal choices for a particular location can be shared just by sharing the link, if the page was instead just `/optimize` and it read the true location from the user at the moment the page was visited, then it wouldn't be possible to share links). Based on that location, the app runs over all the zones (in the entire country, as it appears to be Fast Enough to just do it without any further optimization), computes the weighted average and weighted standard deviation of distances from the user's location to all the centers in each zone (which produces two numbers per zone), computes the Pareto-optimal choices as described above, and shows them as a list, as a scatter plot, and in a map. The user can then explore the suggested zones that would be optimal for their location. Much happiness and optimality ensues from this app[^14].

Also, since we're magnanimous people who are always open to other opinions, this app most graciously shows what the CNE's opinion for an optimal zone is, primitive as their criteria are. One mustn't be unkind to lesser intellects than one's own, after all[^3], and it's nice to see them at least try, so we must recognize them for that.

## Placing people in centers via family name percentiles

Previously, we saw that centers that belong to the same zone are ordered (via some unknown criteria, or possibly the lack thereof) such that one center takes stations 1F and 1M and some more (always in order, 2F/M, 3F/M and so on), then once that center is full (which is probably given by the physical size of the center, e.g. if the center is a school that'd be the number of classrooms that they're willing to allocate for stations to set up on) then another center continues the sequence of F and M stations, then another one, and so on. If one of the two sequences ends early (e.g. there's more women than men registered to vote in that zone, so the M stations are finished sooner) then the subsequent centers only get stations from the remaining sequence (i.e. only F stations in our example) until the second sequence (the one with more people) is also exhausted.

That is, the centers in a zone can be viewed as an ordered chain of centers, from 1F and 1M to whatever-the-last-F and whatever-the-last-M are. This chain of centers is _not_ related, at least in any obvious way, to the geographic position of the centers. For instance, below is the chain of centers of the Tarqui zone for the upcoming 2027 election, the biggest one in the country and also the most complex. Observe how the first center in the chain (the one that contains stations 1F and 1M, and also 2F/M and so on) is at the top right, near the Daule river at the right, and then the sequence of centers just snakes over the whole North side of Guayaquil, roughly drawing a U in reverse but not really (South and then North up, and simultaneously roughly from East to West). Tarqui has fewer women's stations than it has men's, so the F stations are done sooner, in the center that is at the top left corner which houses up to station 482F. However, since there are still men's stations to attend to, the chain continues, except now only M stations are ever assigned. Once the M stations are also complete in station 511M, the chain ends.

![a map of part of Guayaquil with voting centers as blue circles, joined by arrows that indicate the order in which centers are assigned](./_resources/tarqui_chain.png)

Here's the chain for Ximena, the second largest zone in the country by number of centers, which goes roughly North-to-South but with plenty of detours:

![a map of part of Guayaquil with voting centers as blue circles, joined by arrows that indicate the order in which centers are assigned](./_resources/ximena_chain.png)

and the one for Santa Rosa in the El Oro province, the zone with the most centers that isn't located in Guayaquil, which roughly goes in an outward spiral:

![a map of a city with voting centers as blue circles, joined by arrows that indicate the order in which centers are assigned](./_resources/santarosa_chain.png)

Note how all these chains snake around the entire place, they don't seem to follow any kind of order that is related to the positions of the centers. Whatever ordering they use, if any, is not cartographic.

From previous experience in elections (in which I've been ~~chosen to~~ graced with the opportunity of manning a voting station), I strongly suspect that people are assigned to stations based on the alphabetical order of their last names/family names. For example, each station has a banner that is usually placed outside of the room where the station has been set up, so voters can see it and go into the correct room. The banner for each station looks like this (this is on page 3 of [the instruction booklet for station members](https://www.cne.gob.ec/wp-content/uploads/2026/09/INSTRUCTIVO-MJRV-SECCIONALES-Y-CPCCS-2027.pdf)):

![a banner that shows a station's location, number, whether it's for men or women, and the full names of two people, one labeled "From" and another one labeled "To"](./_resources/jrv_cartel.png)

At the top, in small blue letters, is a bunch of center information (the center's name, province, canton, parish and zone), and then, marked by the red rectangle in the image above, the station's number (001 in the example above) and whether it's for men or women. The one above would thus be station 1F in a particular zone. The bulk of the banner is taken up by the full names of two people (recall that Ecuador's typical full name has four words, two given names/first names and two family names/last names/surnames). The top one is labeled "Desde" and the second one is labeled "Hasta", which when appearing as a pair indicate a range of values, as if it said "From"-"To" or "Start"-"End" or "Since"-"Until". Furthermore, the names aren't in normal order, like Name1 Name2 Surname1 Surname2, but in the reverse order that everyone is called for in school when checking attendance, Surname1 Surname2 Name1 Name2. The mere presence of names in said reverse order is a strong indicator that there's alphabetical ordering being performed on surnames.

As a former-servant-of-the-station, I've also seen the voter list (with approx. 350 voters) that every station has to handle. In my station, for example, they've always been all kinds of Reyes Surname Name Name, and always in alphabetic order (in fact, that's the way station members locate people to mark them in the voter roll, and how you locate that person's voting certificate in a booklet of 300+ certificates, the quickest way to find a particular voter is to use the alphabetical ordering of names and something like binary search). When we received people that were just wrong by just one or two stations (e.g. we get a Ramírez Something or a Rivas Something, located slightly before or slightly after Reyes), we also told them to look for station N-1 or N-2 (with N whatever station number we had) or N+1 or N+2 (if their name was slightly after what our station handled). That is, everyone took for granted that the ordering of people alphabetically by last names was the same as the numerical ordering of stations, and we never found a situation in which that assumption didn't hold. I can't find the CNE explicitly stating so, but it thus seems quite likely that stations contain people ordered by their last names, alphabetically.

Now assuming that to be true, we can estimate how far along the chain of centers a particular last name would fall. Intuitively, people whose family name starts with A should expect to be very near the start of the chain, in stations 1 or 2 or 3 or so, whereas people whose family name starts with Z should expect to be placed at the absolute tail end of the chain, in stations with the largest numbers that the zone has. People whose last names start with, I don't know, M or so (which is more or less in the middle of the alphabet), could expect to be placed more or less in the middle of the stations, halfway between the first station and the last station of the zone.

However, the exact distribution isn't just a direct mapping from the letter's position in the alphabet to a percentile of stations. For example, the Spanish alphabet has 27 letters, and the ninth letter is I, so the letter I is exactly one third of the way into the alphabet. If a zone has exactly 300 men's stations (from 1M to 300M), it doesn't necessarily follow that Mr. Ibarra will land exactly in station 100 (which is accordingly one third of the way into the sequence of stations), or even anywhere close. Similarly, the 18th letter of the alphabet is Q, exactly two thirds of the way in, but it doesn't follow that Mr. Proaño or Mr. Quezada (the two family names in Guayas that come immediately before and immediately after Q) will be assigned exactly to station 200, two thirds of the way in. This is because some last names are more popular than others, and therefore the distribution of last names isn't uniform across the alphabet. Some letters (e.g. in Guayas, M and C, as in family names such as Morán or Castro, each of which letters is carried by half a million people) are much more commonly used than others (e.g. in Guayas, U or W, as in family names such as Urbina or Wong, which are used by fewer than 10K people each), and the letters that are more and less common vary per province, as the most common family names also vary per province. If a letter can be used by fifty times more people than another, that also entails that the more common letters will take up more space and require more stations to handle their people, whereas less common letters will be finished in fewer stations.

Our national census authority (INEC, Instituto Nacional de Estadísticas y Censos, roughly National Institute of Statistics and Censuses[^15]) publishes [a New Visualizer of Names and Surnames](https://app.powerbi.com/view?r=eyJrIjoiNDliNmRkNzUtNThlZi00NDAyLWI1NGEtZGIwYmY0MDNjZTczIiwidCI6ImYxNThhMmU4LWNhZWMtNDQwNi1iMGFiLWY1ZTI1OWJkYTExMiJ9), which is a PowerBI dashboard that can be used to view some (rather limited) patterns of the most and least common given and family names across the country, either in aggregate or broken down by province. In particular, it can show the top 5 most common family names by province, in the fourth tab, the one titled "Perfil Territorial", after choosing the Last Names mode and the Province level of detail, and one specific province in the dropdown that is at the top of the page:

![a visualizer showing the five most common family names for the province of Pichincha](./_resources/inec_commonsurnames.png)

Here we can see that the most common last name in the Pichincha province is Rodríguez (26K people), followed by Sánchez (also 26K people but this 26K is smaller than the other 26K), then Flores, Morales and López. We can repeat the exercise for each province, since they all have different set of most-common names. However, just the 5 most common surnames for each province isn't enough data, and we need _all of them_ to compute the exact distribution.

Once again, the Very Advanced Hacker Tool known as (your browser of choice)'s developer tools (Network tab) comes to the rescue. If we inspect the requests that are fired off when, for example, changing the province (so as to force the dashboard to fetch the new province's data), we can find one request (among a bunch of other requests made to the same URL, `https://wabi-paas-1-scus-api.analysis.windows.net/public/reports/querydata?synchronous=true`) which is interesting because, in its response, it contains the same data that is shown in the dashboard's top panel (that is, the five most common last names for the province that was just loaded, and the count of people who have each of those last names), albeit buried in about ten levels of nesting.

![a screenshot of a BI dashboard with the DevTools open in a side panel, displaying a captured request whose response contains the five most common last names and the count of people that have each one](./_resources/inec_devtools.png)

The payload of that request (not the response, the request itself) is a horrible JSON object. Observe:

```json
{
  "version": "1.0.0",
  "queries": [
    {
      "Query": {
        "Commands": [
          {
            "SemanticQueryDataShapeCommand": {
              "Query": {
                "Version": 2,
                "From": [
                  {
                    "Name": "d",
                    "Entity": "Dim_Apellidos",
                    "Type": 0
                  },
                  {
                    "Name": "m",
                    "Entity": "Medidas",
                    "Type": 0
                  },
                  {
                    "Name": "subquery",
                    "Expression": {
                      "Subquery": {
                        "Query": {
                          "Version": 2,
                          "From": [
                            {
                              "Name": "d2",
                              "Entity": "Dim_Apellidos",
                              "Type": 0
                            },
                            {
                              "Name": "m1",
                              "Entity": "Medidas",
                              "Type": 0
                            },
                            {
                              "Name": "d11",
                              "Entity": "Dim_Provincias_Apellidos",
                              "Type": 0
                            }
                          ],
                          "Select": [
                            {
                              "Column": {
                                "Expression": {
                                  "SourceRef": {
                                    "Source": "d2"
                                  }
                                },
                                "Property": "nombres"
                              },
                              "Name": "field"
                            }
                          ],
                          "Where": [
                            {
                              "Condition": {
                                "Comparison": {
                                  "ComparisonKind": 0,
                                  "Left": {
                                    "Column": {
                                      "Expression": {
                                        "SourceRef": {
                                          "Source": "d2"
                                        }
                                      },
                                      "Property": "nombres"
                                    }
                                  },
                                  "Right": {
                                    "AnyValue": {
                                      "DefaultValueOverridesAncestors": true
                                    }
                                  }
                                }
                              }
                            },
                            {
                              "Condition": {
                                "In": {
                                  "Expressions": [
                                    {
                                      "Column": {
                                        "Expression": {
                                          "SourceRef": {
                                            "Source": "d11"
                                          }
                                        },
                                        "Property": "prov_nac"
                                      }
                                    }
                                  ],
                                  "Values": [
                                    [
                                      {
                                        "Literal": {
                                          "Value": "'CARCHI'"
                                        }
                                      }
                                    ]
                                  ]
                                }
                              }
                            }
                          ],
                          "OrderBy": [
                            {
                              "Direction": 2,
                              "Expression": {
                                "Measure": {
                                  "Expression": {
                                    "SourceRef": {
                                      "Source": "m1"
                                    }
                                  },
                                  "Property": "Top 5 Apellidos Treemap"
                                }
                              }
                            }
                          ],
                          "Top": 5
                        }
                      }
                    },
                    "Type": 2
                  },
                  {
                    "Name": "d1",
                    "Entity": "Dim_Provincias_Apellidos",
                    "Type": 0
                  }
                ],
                "Select": [
                  {
                    "Column": {
                      "Expression": {
                        "SourceRef": {
                          "Source": "d"
                        }
                      },
                      "Property": "nombres"
                    },
                    "Name": "Dim_Apellidos.nombres",
                    "NativeReferenceName": "Nombres"
                  },
                  {
                    "Measure": {
                      "Expression": {
                        "SourceRef": {
                          "Source": "m"
                        }
                      },
                      "Property": "Top 5 Apellidos Treemap"
                    },
                    "Name": "Medidas.Top 5 Apellidos Treemap",
                    "NativeReferenceName": "Top 5 Apellidos Treemap"
                  }
                ],
                "Where": [
                  {
                    "Condition": {
                      "In": {
                        "Expressions": [
                          {
                            "Column": {
                              "Expression": {
                                "SourceRef": {
                                  "Source": "d"
                                }
                              },
                              "Property": "nombres"
                            }
                          }
                        ],
                        "Table": {
                          "SourceRef": {
                            "Source": "subquery"
                          }
                        }
                      }
                    }
                  },
                  {
                    "Condition": {
                      "In": {
                        "Expressions": [
                          {
                            "Column": {
                              "Expression": {
                                "SourceRef": {
                                  "Source": "d1"
                                }
                              },
                              "Property": "prov_nac"
                            }
                          }
                        ],
                        "Values": [
                          [
                            {
                              "Literal": {
                                "Value": "'CARCHI'"
                              }
                            }
                          ]
                        ]
                      }
                    }
                  }
                ],
                "OrderBy": [
                  {
                    "Direction": 2,
                    "Expression": {
                      "Measure": {
                        "Expression": {
                          "SourceRef": {
                            "Source": "m"
                          }
                        },
                        "Property": "Top 5 Apellidos Treemap"
                      }
                    }
                  }
                ]
              },
              "Binding": {
                "Primary": {
                  "Groupings": [
                    {
                      "Projections": [
                        0,
                        1
                      ]
                    }
                  ]
                },
                "DataReduction": {
                  "DataVolume": 3,
                  "Primary": {
                    "Top": {}
                  }
                },
                "Version": 1
              },
              "ExecutionMetricsKind": 1
            }
          }
        ]
      },
      "QueryId": "",
      "ApplicationContext": {
        "DatasetId": "a2a05034-7ee5-41f0-9129-1af82ee7b0de",
        "Sources": [
          {
            "ReportId": "77ac2d06-82bd-4bed-9cfc-78e0bd7ca844",
            "VisualId": "8bb0a334700967a833e9"
          }
        ]
      }
    }
  ],
  "cancelQueries": [],
  "modelId": 5011002
}
```

You're welcome.

In any case, buried deep in that query, there's two important bits. First, there's three separate places that contain the object `{"Literal":{"Value":"'CARCHI'"}}`, which in that horrible JSON-materialization-of-something-like-a-SQL-query must be the equivalent of SQL's `'CARCHI'` (a string literal, e.g. to be used in the condition `WHERE prov_nac IN ('CARCHI')`). If we want to pull every province's data, we need to vary all those three appearances of the province name, all in sync. The second thing to change is one appearance of the key-value pair `"Top":5`, which is the only thing controlling how many results get returned for one province. If we were to _accidentally_ alter that to be, say, _one million_ instead of just 5 puny results, we'd then get a much larger response, which contains something like this:

```js
[
  {"C": ["ROSERO",5810]},
  {"C": ["POZO",5639]},
  {"C": ["ENRIQUEZ",4122]},
  {"C": ["NARVAEZ",4058]},
  {"C": ["BENAVIDES",4028]},
  {"C": ["LOPEZ",3598]},
  {"C": ["GUERRERO",3525]},
  {"C": ["CHAMORRO",3492]},
  {"C": ["MONTENEGRO",3447]},
  {"C": ["RODRIGUEZ",3291]},
  // ... many other last names here
  {"C": ["CAHUEÑAS",21]},
  {"C": ["ARMIJOS",20]},
  {"C": ["ACHICANOY",19]}
]
```

Thus we liberate the counts of _all_ last names for a single province. Since there's only 24 provinces in the entire country, it's easy enough to repeat the same request for all of them (changing the province name as described above), and obtain the full counts of last names per province.

The last names come ordered by count of people that have each of them, descending. We can easily reorder by the last name instead, so we see the list from A to Z. With the names ordered alphabetically, we can compute the cumulative frequency, which is the cumulative sum from the start of the names to each cell, divided by the total number of people. It's a number that increases from 0 to 1 (or 0% to 100%, same difference) and indicates how "far along" we are in the sequence of people, when they're ordered by their surname. That is, for example, when we reach the first surname whose cumulative frequency is over 0.5 or 50%, that means we've just passed the halfway point, which means that half the people in that province have surnames that, when ordered alphabetically, go before this one, and the other half have surnames that go after this one.

This cumulative frequency is useful because, as we've seen before, the centers in the zone are also filled in a specific order, starting from whichever center has stations 1F and 1M and continuing from there. This means that the order of stations and the order of the cumulative frequency increase in sync, e.g. station 1F/M will receive the people whose family names start with AAA... or so, which are in turn the people whose cumulative frequencies are very near 0. As centers get filled, the three things increase at the same time: the station number increases, the family names advance across the alphabet (towards ZZZ...), and the cumulative frequency increases.

There's another cumulative frequency that goes from 0 to 1, this time computed from the number of voters handled by stations 1F/M to the current one, divided by the total number of (respectively, men and women) voters. For example, if a zone has three centers for women, the first one handles 1000 voters, the second one handles 2000 voters, and the third one handles 3000 voters (total, 6000 voters), then the first center would be responsible for cumulative frequencies 0 to 0.167 (one sixth, because it handles one sixth of the voters, starting from 0 because it's the first one). The second center would be responsible for cumulative frequencies 0.167 to 0.5 (from one sixth to half, because it handles a third of the voters, starting at 1/6th, so it ends at 1/6+1/3=1/2). The third and final center would handle cumulative frequencies from 0.5 to 1 (because it starts at 0.5 where the second center ended, and it handles 3000 of 6000 voters which is half of them, so from 0.5 to 0.5+0.5=1). Thus, we have two sequences of cumulative frequencies:

* One for family names, e.g. AAA... goes from 0 to 0.001, AAB... goes from 0.001 to .003, AAC... goes from 0.003 to 0.004, and so on until ZZZ which goes from 0.999 to 1. For this one, we can have a table that shows the cumulative frequency that corresponds to each family name
* And another for centers, e.g. the first center goes from 0 to 0.16, the second center goes from 0.167 to 0.5, and the third center goes from 0.5 to 1. For this one, we can have a table of the start&end frequencies covered by each voting center

The sequence for family names contains information about which family names are more or less common (the ones that are more common have a larger distance between the start and end of their range), whereas the sequence for centers contains information on which centers handle more voters (the centers that are larger have a larger distance between the start and end of their range).

Assuming distributions are absolutely perfectly sampled (which isn't the case, they're by necessity approximations of the real distribution of last names), then with those two sequences it would be possible to know where exactly a person is assigned to vote. The reason why we went to the trouble of converting both the family names distribution to a cumulative frequency from 0 to 1, and each center's range of assigned voters also to a cumulative frequency from 0 to 1, is that both scales can be directly compared by placing them side by side. Observe:

![a diagram with two parallel bars divided in colored sections, the top one is for the first letter of the family names from A to Z, and the bottom one is for voting centers. Each center handles the people with names that correspond to its part of the bar](./_resources/parallel_percentiles.svg)

The top bar would be the amount of people whose last names start with A, B, C and so on. Note that the diagram above only shows the first letter, e.g. everyone whose family name starts with A would be on the first red bar at the top. However, we can add arbitrary detail to each bar in order to capture higher-resolution information (for example, the first red bar for people whose family name is A... could be itself divided into 27 smaller bars, for the last names that start with AA and AB and ... and AZ, and the AA sub-bar could itself be divided into even smaller bars for AAA and AAB and ... and AAZ). The width of each bar is controlled by the amount of people that fall within, i.e. whose family name starts with that letter or sequence of letters. For example, in the diagram above, there would be more people whose family name starts with B than with A, because the B bar in orange is wider than the A bar in red. All bars together, for all the letters, sum exactly to 1.

Or, if we were to plot the frequencies (here the actual counts, not the relative frequencies, which is why the Y axis has numbers in the hundreds of thousands as opposed to just the range between 0 and 1) as a bar chart:

{{< video "./_resources/letters_guayas.webm" >}}

Notice how, for example, the bar for the letter M is actually composed of five sub-bars, MA and ME and MI and MO and MU, and each of _those_ bars is in turn composed of several sub-sub-bars, e.g. MO is actually the sum of MOL, MON, MOR, MOS, MOT and MOY.

The bottom bar in the diagram above, on the other hand, is similar in that the widths of each color are controlled by an amount of people, but here each color is a different voting center and the width is how many people vote in that center. The diagram above has five centers labeled from C1 to C5, and the third center C3 is the largest one (because its bar, the yellow one, is the widest). Like on the people bar, this one also sums exactly to 1, which we denote by making both bars (the people one and the centers one) the same overall width.

Given that both bars have the same width (they represent percentiles, in fact), they can be aligned to know which people go to each center. Notice the gray dotted lines that join the two bars in the diagram above. Center C1 (the bottom red bar) covers everyone whose last name starts with A, and a portion of the B's too (the entire top red bar and part of the top orange bar). Center C2 (bottom orange) covers the rest of the B's and part of the C's (the rest of the top orange bar and part of the top yellow bar). Center C3 (bottom yellow) covers the rest of the C's, all the D's and part of the E's (the rest of the top yellow bar, the entire top green bar and part of the top blue bar), center C4 covers the rest of the E's and a bit of the F's, and finally center C5 covers the rest of the F's and all the G's. This is of course a toy example, there are more letters in the alphabet (and each of them has its subdivisions and each of those has its own sub-subdivisions) and there can be more centers in a zone (up to fifty or so), but that's the main idea: essentially, line up the counts of people (ordered by last name) and the centers (ordered by station number), and then it's possible to know which last names go to which center, more or less.

This won't of course be absolutely exact, because the source of the data for last names isn't the electoral rolls but the latest census, which is already a few years old and wouldn't perfectly match electoral data anyways, because it tracks people by primary place of residence and not by electoral domicile, and it also tracks every person, not just those of voting age. Nevertheless, it appears to be rather precise, since from some cursory testing it can place people in their correct centers with a precision of ± 1 center, across all the elections that are available, in the largest zone in the country (Tarqui), where any errors would be magnified because there's more centers than anywhere else.

### Visualization

The app that is the subject of this post includes the ability to search for the estimated location of a particular surname, in a particular zone, in a particular election. For example, for the Febres Cordero zone, one of the three largest in the country (by number of centers, number of stations and served voters), its details page is on <https://jrvs.jreyesr.com/zone/GUAYAS;GUAYAQUIL;FEBRES%20CORDERO;FEBRES%20CORDERO>. This page shows only that zone's centers as they've changed across elections.

Normally the page looks like this:

![a screenshot of a webpage showing the map of a particular zone's centers as blue circles. The circles are linked by arrows that indicate the numerical order of stations within the centers](./_resources/febrescordero.png)

At the top is the selector for the election to view. The map shows the centers that the zone under analysis had in that election. The centers are joined by a blue line with arrows, which indicates the order of centers and therefore the order in which voters are assigned (voters whose last names start with A go on the center that starts the chain of arrows, which for this zone is at the East, whereas those whose last names start with Z will go near the end of the chain, which for this zone is at the Southwest). Since we know which province this zone is on (Guayas), and we have naming data for each province, we know which last names are most popular in Guayas and we can thus derive which last names, more or less, would be handled by each center.

Now, if we want to know where Mr. Abad would be located (it's on the very first stations, since ABA is one of the first surnames to appear in alphabetical order), we can just write that on a text field that is on the map, and immediately see the centers where that surname would land, approximately:

{{< video "./_resources/febrescordero_names.webm" >}}

Note that, as the start of a surname is written, the app highlights the centers that would overlap with that name (e.g. if you write just A, then all centers that would handle surnames that start with an A, from AAA... to AZZ... are highlighted. If you write MOR, then it highlights the centers that would overlap only the much smaller range from MORA... to MORZ...). It also takes into account that there may be differences between men's and women's stations, as there isn't necessarily the same number of stations in the two sequences.

### Validating voter venue via very voluntary volunteers

Anecdotically, the location via last names works quite well for Guayas, placing me either in the correct center or one center away from the correct one, for all elections since 2017 for which the app has data, as long as I can remember where I voted in that election (which is apparently tough!). However, we should test on some more volunteers. Luckily, politicians (either in-office or candidates) either really like to publicize where they voted[^16], or at least the press really likes to report on them voting. On election day there's usually a set of newspapers articles saying "Candidate X exercises voting rights on Y location" (they really like to say that a candidate "exercised his right to vote on ..." rather than "voted on ..." for some reason, and you get better search results if you use that particular phrasing). These articles are quite useful because they usually mention the exact center in which the person voted, which is exactly what we want to verify if it matches what the app says for a person with that family name in that zone.

For instance, with a little bit of searching we can find articles for where our current president (Daniel Noboa) voted in the last four electoral processes:

* The 2023 presidential elections in which he was first elected: <https://elmercurio.com.ec/elecciones/2023/10/15/candidato-daniel-noboa-voto/>
* The 2024 referendum: <https://www.vistazo.com/politica/daniel-noboa-voto-en-olon-donde-mostro-su-papeleta-con-el-si-a-las-11-preguntas-de-la-consulta-popular-AA7200736>
* The 2025 presidential elections in which he was first _first this time for real_ elected (the previous one was an unusual election): <https://www.elcomercio.com/elecciones/daniel-noboa-voto-olon-acompanado-familia/>
* The 2025 referendum: <https://www.elcomercio.com/elecciones/daniel-noboa-voto-en-olon-en-la-jornada-del-referendo-y-consulta-popular-2025/>

All these articles report that he consistently votes in the school Dr. Antonio Moya Sánchez in the Olón zone of the Manglaralto parish of the Santa Elena canton of the Santa Elena province. However, this isn't helpful, since the Olón zone has exactly one voting center (see <https://jrvs.jreyesr.com/zone/SANTA%20ELENA;SANTA%20ELENA;MANGLARALTO;OLON>), so everyone who votes in the Olón zone will go there no matter their last name. At least we can confirm that Olón's single voting center is indeed called ESCUELA DE EDUCACION BASICA DR. ANTONIO MOYA SANCHEZ, which matches the news reports. Since our president doesn't want to collaborate with validations, we'll have to look for other volunteers.

Our second volunteer is Lavinia Valbonesi, current First Lady and wife of Daniel Noboa. She also gets her own news articles whenever she votes, and her locations are much more helpful because she votes in the Tarqui zone in the Tarqui parish in the Guayaquil canton in the Guayas province, which is the ideal zone to test locations on, since it's the country's largest zone and thus the one where differences are more easily seen:

* The 2023 presidential elections, in the Juan Montalvo high school: <https://www.larepublica.ec/blog/2023/10/15/noboa-vota-en-olon-es-tiempo-de-esperanza/elecciones-esposa-noboa-lavinia-valbonesi/>
* The 2024 referendum, in the 28 de Mayo high schol: <https://www.eluniverso.com/noticias/politica/lavinia-valbonesi-sufrago-en-el-colegio-28-de-mayo-de-guayaquil-acompanada-del-presidente-daniel-noboa-nota/>
* The 2025 presidential elections, in the Universidad del Río: <https://laprensa.com.ec/lavinia-valbonesi-voto-en-guayaquil-acompanada-de-daniel-noboa/>
* The 2025 referendum, in the Vicente Ramón Roca school: <https://www.facebook.com/CanalRTU/videos/consulta2025rtu-la-primera-dama-lavinia-valbonesi-ejerci%C3%B3-su-derecho-al-voto-en-/861507379751295>

We can test what the Tarqui zone <https://jrvs.jreyesr.com/zone/GUAYAS;GUAYAQUIL;TARQUI;TARQUI> says for the location of women whose last name starts with VA..., on each of those elections:

* 2023 presidential elections: the app says that VA... women could go on the Juan Montalvo high school or the two next centers in the chain
  ![a map showing the centers for the 2023 election and some centers highlighted, indicating the places where women whose last names start with VA may go to vote](./_resources/va_f_2023.png)
* 2024 referendum: the app says either the 28 de Mayo high school or the next center in the chain
  ![a map showing the centers for the 2024 election and some centers highlighted, indicating the places where women whose last names start with VA may go to vote](./_resources/va_f_2024.png)
* 2025 presidential elections: the app says either the Universidad del Río or the next center in the chain
  ![a map showing the centers for the 2025 presidential election and some centers highlighted, indicating the places where women whose last names start with VA may go to vote](./_resources/va_f_2025.png)
* 2025 referendum: the app says either the Vicente Ramón Roca school or the two next in the chain
  ![a map showing the centers for the 2025 referendum and some centers highlighted, indicating the places where women whose last names start with VA may go to vote](./_resources/va_f_2025_2.png)

As can be seen, the app's predicted locations for VA... always (in the last four elections) matches the actual location for a known woman whose last name starts with VAL... The app does miss a bit, you may have noticed that we're asking for the location of VA..., not of VAL... which would be more precise, because if we use the three-letter sequence VAL it is placed in the next center past the real one. This is probably due to the census distribution of names not exactly matching the electoral roll distribution of names, so some mismatches are bound to happen. Still, it's always reliably close, within one center of the correct one, which is the same thing that I see for my own last name.

Interestingly, notice how the news articles for both Daniel Noboa and Lavinia Valbonesi start on the 2023 presidential election. There's absolutely nothing on where they voted for the 2023 mayor elections, which were just a few months before. This is because Daniel Noboa was pretty much unknown as a political actor before the 2023 presidential elections (and indeed, there's a certain consensus that he only became a serious contender, at least in public perception, after the presidential debate that took place, I believe, a week before the election). So it makes perfect sense that no one was reporting on their movements a few months before that time, as both of them were more or less normal average citizens at that point.

For our final volunteer, we'll use Guayaquil's current[^17] mayor, Aquiles Álvarez. He has five elections in which there are reports of his voting, since he became a known person in the 2023 mayor election, one before the current president&co.

* The 2023 mayor elections <https://www.larepublica.ec/sufragio-2023-aquiles-alvarez/>
* The 2023 presidential elections <https://kchcomunicacion.com/2023/08/20/aquiles-alvarez-madrugo-para-sufragar-e-insto-a-la-ciudadania-a-ejercer-su-derecho-al-voto/>
* In the 2024 referendum, apparently he didn't vote <https://www.expreso.ec/guayaquil/alcalde-votara-consulta-popular-197582.html>
* The 2025 presidential elections <https://www.eluniverso.com/noticias/ecuador/el-alcalde-aquiles-alvarez-ejercio-su-derecho-al-voto-en-compania-de-partidarios-y-simpatizantes-en-plantel-del-norte-de-guayaquil-nota/>
* The 2025 referendum <https://www.facebook.com/photo/?fbid=719580603534657&set=pcb.719580650201319> (if you're lucky and don't get the Facebook login page!)

All of those (the ones in which he did vote, that is) happened in the Provincia de Bolívar high school, which is always the second or third center in the chain of the Tarqui zone. This makes perfect sense, since we'd expect people with the last name ALV... to vote very close to the start of the chain, with everyone else whose last name starts with an A. And, indeed, the app does say that men with last names ALV... vote in the Provincia de Bolívar high school, or maybe the next center over:

![a map showing the centers for the 2025 referendum and some centers highlighted, indicating the places where men whose last names start with ALV may go to vote](./_resources/alv_m_2025.png)

So, we now have seen two people, both of which vote on the Tarqui zone, and for both of which the app's inferred location (obtained by computing the approximate quantile of that person, from 0 to 1, when everyone is ordered by their family name using census information for the relevant province, and then reversing that quantile into the number of voters handled by each voting center in their appropriate order) matches the real location of where that person voted (according to public news information), with a margin of error of a center or two at most in the largest zone, where we'd expect to see the largest absolute errors.

This is essentially useless (there's no real-world purpose to being able to know the location of a particular last name in a particular zone in a particular election), but it does give support to the theory that people are assigned in alphabetical order to centers, which in turn gives support to the theory that there's no fancy optimization of voter's assignments, just lining them up and assigning in order. [If only someone had attempted to perform mathematically optimal assignment at some point...](/posts/election-locations-2/)

### The Q-Q (ish) plot of names

As a final visualization, let's look at a plot of last names vs. the accumulated frequency of each. This is similar to [a Q-Q plot](https://www.itl.nist.gov/div898/handbook/eda/section3/qqplot.htm) (AKA quantile-quantile), in which the X axis corresponds to the lexicographical ordering of names (roughly, A = 0 and ZZZZ... = the max possible value), and the Y axis is the relative cumulative frequency, which goes from 0 to 1 and indicates what fraction of all the people have family names from A to the current letter. If last names were uniformly distributed across all letters of the alphabet, we'd expect the plot to be a straight diagonal line with the value 0 at A and the value 1 at ZZZ... Since last names are _not_ in fact uniformly distributed across the alphabet, the points don't draw a perfect diagonal line. In general, names are more popular where the plot is steeper (= larger vertical steps) and less popular where the plot is flatter (= more horizontal).

Below are the Q-Q(ish) plots for the three largest provinces: Guayas, Pichincha and Manabí.

{{< gallery instant=true >}}
![a plot of the cumulative frequency of last names in Guayas, divided by letter](./_resources/qq_guayas.png)
![a plot of the cumulative frequency of last names in Pichincha, divided by letter](./_resources/qq_pichincha.png)
![a plot of the cumulative frequency of last names in Manabí, divided by letter](./_resources/qq_manabi.png)
{{< /gallery >}}

I don't know what to point out on these charts, they just... are. They can also be viewed as the graphical representation of the conversion from last names to a number (between 0 and 1), which can then be converted back into a voting center, because voting centers also have a similar numerical scale in which each center covers a part of the range between 0 and 1, depending on how many voters are on that center vs. the total number of voters for that zone (or, actually, each center covers two parts of two separate ranges between 0 and 1, one for men and one for women). So in essence the flow would be: take the desired last name -> convert to a number from 0 to 1 via the Q-Q plot for that province -> find which voting center has that number in its covered men's or women's range -> that's approximately the voting center where people with that last name would go.

## City traffic patterns on election day

TODO screenshots of GMaps traffic (take on Sunday before/after election)
GYE
Centro https://www.google.com/maps/@-2.1952846,-79.8898781,17z/data=!5m1!1e1
Norte https://www.google.com/maps/@-2.1333636,-79.9192001,15z/data=!5m1!1e1
Sur https://www.google.com/maps/@-2.2260999,-79.89965,17.06z/data=!5m1!1e1
Oeste https://www.google.com/maps/@-2.1783899,-79.9521621,15z/data=!5m1!1e1

## Conclusions

To conclude this not-at-all-long post, here's a shorter (by comparison, that is) version:

Ecuador's elections require every voter to go to a particular location in space, which may (even on large cities that have plenty of voting centers) result in people needing to travel multiple kilometers on what is easily the day with the most congested roads of the year (barring, I guess, weather-related conditions in which for example considerable portions of a city flood, or the entire traffic light network collapses, or other unpredictable events of the sort). This is due to the way in which people are assigned to voting centers: each center belongs to a zone, which belongs to a parish, which belongs to a canton, which belongs to a province. Every voter is also assigned to a zone (which belongs to a parish which belongs to a canton which belongs to a province), and voters are (we allege) exclusively assigned to centers that match that voter's zone (or, reciprocally, centers only receive people that match that center's zone). Especially on large zones whose centers span a large geographical area, the finest specimens of which are in Guayaquil, voters may be assigned anywhere inside the zone, which may be anywhere inside a considerable portion of a large and congested city. There is, as far as I know, no attempt made at minimizing the distance traveled _inside_ the voter's zone, e.g. by assigning each voter to a center that is nearby their place of residence, perhaps because such precise data isn't available to the CNE, or they don't want to do so, or they haven't even though about it. 

There _is_ an order to the centers that make up a zone, and people are assigned to centers by the alphabetical order of their family names, but the order of centers (and therefore voters) isn't reflected in the geographical location of centers, so the location in the city where a particular person will go is in practice random. Furthermore, since the particular center a person is assigned to depends both on which other centers make up the zone (which varies from election to election), the order of centers within the zone (which also varies from election to election) and which other people are registered to vote in that zone (which _also_ varies from election to election), the center that a person is assigned to won't necessarily be the same in the next election, except on the cases where a zone has a single center or very few of them. For people in large zones, though, it's common to have their voting center change every time the voting centers are reassigned, i.e. every two years or maybe even more frequently (surprise elections sometimes reuse data from previous election due to them being surprise elections, so those have a greater chance of centers not changing too much).

Luckily, there _is_ a web application in which voters can request a change of electoral domicile (which at the time of writing this is less than a year old). This app ultimately (either explicitly or by clicking around on a map) asks the user which zone they'd like to change their electoral domicile to. I still don't know what happens after a request is submitted because I haven't used it, so I don't know if the change is fully automatic (as it very well should be!) or if Someone has to Deem It Worthy And Approve It Manually.

Voters in large zones may also be interested in which zone is optimal for their home location, in the sense of minimizing the distance to the voting centers in the zone. This can be done by computing the distance from the user's location to all voting centers split by zone, and finding the zone which has the lowest average distance (weighted by the number of voters in each center to account for voting centers that may handle more or less people). Since some people may additionally be interested in stability or low variation across elections, this can also be measured for each zone as the standard deviation of distances to each voting center, which can be computed in addition to the average distance (zones with low standard deviation are more "consistent", in that the distance that a user would have to travel varies less over multiple elections, the extreme case of this is a zone with a single voting center, where all elections would have the same travel distance and so the standard deviation is zero). It may be the case that one zone has the lowest average distance but somewhat high standard deviation, whereas a different zone has the smallest standard deviation but poorer average (that is, the "optimal" zone when measuring them on two different quantities may not be a single one but a set of them that have tradeoffs between them), and this is captured by the concept of Pareto-optimal choices, which are those in which an increase in one of the measured quantities always causes a decrease in another, or in other words, no Pareto-optimal choice is better, in all measured regards, than another Pareto-optimal choice (there's always a tradeoff when choosing between Pareto-optimal choices). If that happens to the voter's location (that is, there are two or more zones that are Pareto-optimal choices with regards to average and standard deviation of distance), that can be displayed to the user as a set of choices for their perusal and selection. Ideally there's a single option (which means there's no decisions to be made), but there may be multiple choices with tradeoffs between them.

All of the above can be explored in <https://jrvs.jreyesr.com>.

That's it bye. Now excuse me, I have to finish preparing my supplies of dehydrated food and water for seven days, I need to start walking soon if I'm to arrive at my assigned center by election day.

## Credits

This post uses the following images:

* avatar by Alzam from [Noun Project](https://thenounproject.com/browse/icons/term/avatar/) (CC BY 3.0)
* Vote by Alzam from [Noun Project](https://thenounproject.com/browse/icons/term/vote/) (CC BY 3.0)

[^1]: Children in school learn of a fourth one, even higher-level than provinces, _regiones naturales_ (i.e. "natural regions"), of which there are four (the Coast, the Inter-Andean region AKA _Sierra_, the Amazonian region and the Galápagos). These aren't administrative boundaries though (there isn't a Governor of the Coast or indeed any such Authority of the Coast, for example, as cool a title as that'd be), they're more dictated by geography (Sierra is the Andes, the coast is to the left of that, the Amazon is to the right of that, and Galápagos is Galápagos) and they're ambiguous (the classical case is whether Santo Domingo de los Tsáchilas is Costa or Sierra)
[^2]: Assuming no parallelization can happen, of course
[^3]: Please note that the author doesn't necessarily agree with all/any of the the sociopolitical axioms expressed in this paragraph
[^4]: And this is only men's names from a single province (namely Manabí, which is somewhat renowned for its... _creative_ naming customs). There are many, many more. To be fair, it's unclear which part of it is the fault of whoever registered the child's name for the very first time in the national ID database, and I'd expect a portion of the Yordys and the Jeissons (with two S) and the Jeisons (with one S) and the Yeisons (with Y) and the Yoffres (with two Fs) and the Yimmys (with two Ms) and the Yimis (with one M) and the Jimys (with Y, not I) and the Bairons and the Josthyns and the Stivens aren't due to the parents' artistic vision, but due to whichever government official wrote the names without knowing how it is spelled
[^5]: We shall all agree to ignore [Gabriel Gregorio Fernando José María García Moreno y Morán de Butrón](https://en.wikipedia.org/wiki/Gabriel_Garc%C3%ADa_Moreno) and chalk it to him being rather old (born 1821) and additionally influenced by the then-current Spanish nobility naming customs
[^6]: Actually not quite, depending on the system's implementation. For example, standard lexicographic ordering uses the ASCII indices of the letters, but the Spanish alphabet has 27[^7] letters, not 26 as ASCII assumes (namely, the Spanish alphabet is ABCDEFGHIJKLMN**Ñ**OPQRSTUVWXYZ, with the letter Ñ between N and O), so it should have ASCII code 78.5 for the uppercase Ñ (between N=78 and O=79) and 110.5 for the lowercase ñ (32 positions later as is normal), but of course ASCII codes can't be decimals. In fact, Ñ isn't present at all in original (7-bit) ASCII, it does appear on Extended ASCII AKA ISO-8859-1 AKA Latin-1 but it's on code 209 (uppercase) and 241 (lowercase), which sorts it as ...UVWXYZÑ...uvwxyzñ, which causes names to be ordered like ... > Zurita > Zúñiga > Ñato. This does affect this post too, but Ñ isn't too common of a letter in any case so the inaccuracies that it introduces are small
[^7]: I believe some heretics say it actually has 28 letters, and they count either CH or LL too, but those _obviously_ aren't letters, they're digraphs (from the Greek _di-_ two and _-graph_ letter). Only a heretic would say such a thing
[^8]: Over here we're more Montesquieu-er than Montesquieu himself, you see. He could only envision _three_ separate branches of government, whereas we have five (to the usual Montesquieu triad we add the Electoral power and the Transparency & Social Control power). Now with 66% more Montesquieu!
[^9]: "if necessary" he says. We've had second-round elections every time since 2017 (namely, in the 2017, 2021, 2023 and 2025 presidential elections), and the only reason we don't have second rounds on mayor elections is because there are no second rounds there
[^10]: Which is insanely high, but honestly, let's all just do the Ceremonies of Democracy, no? And one of the Ceremonies of Democracy (which together with other Ceremonies creates no end of trouble for "online voting" or "e-voting" systems) is that no one (_not even the voter himself_) must be able to prove to anyone else how he voted (unless absolutely everyone in a station attends and casts a vote for exactly the same option, I guess? In that case you can absolutely know how everyone in that station voted). This is important in order to avoid both coercion schemes (in which, let's say, a criminal gang or an authoritarian government or some sort of deranged work boss or a family member or something to that effect demands you vote a certain way; if you were able to prove afterwards how you voted then, given enough leverage/coercive power/threat, the coercer could ask you to share the proof and thus know how you voted, the threat of which would make you more receptive to the idea of voting how the coercer wants you to in the first place, thus giving whoever can deploy said coercive power the ability to influence election results) and the mere _appearance_ and therefore accusations of coercion schemes (observe: even if there's no real criminal gang which actually has enough country-wide power to actually run a coercion scheme at a scale that could change an election's result, but there are criminal gangs running around that sound like they could attempt to run such a scheme, then a losing candidate (or some Agent of Chaos that just wants to see an election burn) could claim that such a coercion scheme was _in fact_ performed, and that the winner of the election did so by coercing a ton of people to vote for them. Since proving a negative (that coercion didn't in fact happen) is in the general case not possible, the cleanest way to remove such accusations is to structure the election itself so it isn't even possible to prove how you voted, thus giving everyone a non-refutable way to lie about how they voted and making coercion schemes much weaker, ideally pointless, so that if an accusation of coercion ever comes up it's possible to immediately refute it with "that would have been stupid and have no effect anyway, you can't prove how you voted so you can't be coerced to vote a certain way")
[^11]: This sentence may not in any way be construed as even the slightest hint of a suggestion that it makes economic sense to not pay your electoral fines until it's absolutely necessary, which could be a decade or two later, or to delay until some sort of database migration goes slightly wrong and leaves that fine behind, or that some populistic government tries to win favor ahead of a particularly difficult election by ~~demagogically~~ generously cancelling all outstanding electoral fines, or that the CNE gets ransomwared and the `outstanding_fines` database is tragically lost in the process, or any other scenarios with the same outcome happen. We must all perform our civic duties and vote always and on time, which will cause us to not have any fines to pay, and if by some strange turn of circumstances we find ourselves with a fine to pay, we must always pay it immediately and in full
[^12]: Asking around is a culturally accepted practice for this stage, and arguably one of the most socially important roles of police and military personnel that are assigned to voting centers. Mistakenly going to station 431M instead of 413M (and yes, this is a reference to the Sanzot charcuterie in Tintin's books) or mixing up 200F and 200M is also a culturally accepted practice, and sometimes station members even get to learn where to point confused people to, for particularly popular mix-ups
[^13]: Let us have a moment of silence for [the man that drowned trying to cross a stream that was, on average, only knee-deep](https://quoteinvestigator.com/2022/02/19/stream/). Averages don't capture everything about the distribution of data, in other words
[^14]: That's what happiness comes from, right? Optimality?
[^15]: Yes, at least [per Wiktionary](https://en.wiktionary.org/wiki/census), the plural of _census_ is _censuses_
[^16]: That particular practice seems to have died down. Since a couple of elections ago, taking a picture of a filled ballot gets you a fine of \\$10K to \\$33K[^10], ~~and it looks like politicians don't get a free pass either, so they appear to be respecting that regulation too~~ never mind that, I found video of politicians showing their filled ballots to the cameras in the most recent election, so either there's a carveout in the rule for them or no one in the station wanted to fine the First Lady of the country. We still get the articles announcing where politicians and candidates voted, though
[^17]: I _think_ he's still the current (end of 2026-11) mayor, at least? He's currently in jail pending multiple processes, but as far as I can remember he hasn't been removed as mayor, he's just out of office due to personal circumstances or something
