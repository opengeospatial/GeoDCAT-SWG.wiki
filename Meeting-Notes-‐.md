## OGC GeoDCAT SWG meeting held 20231102

General discussion:
@ Need to confirming the bi-weekly meetings for the rest of the year: Thursdays should be ok. Timing of the agenda is incorrect due to changes in Winter/Summer time >> This time seems to be ok
@send out another email invite to the list to see if this time is suitable. 
RA - It is not particularly good for the America's and this may be the group that should join. e.g., Image Matters - also US Fish & Wildlife who are using DCAT so they may also be interested.
@ Alternate timezones can be tricky but perhaps split the meeting time for America's - Rob A. may run those at another time if there is interest.
DV – Those registered may not wish to particpate directly but they did want to pay attention to updates. 
Type of information that needs to be collected from different parts of the world so that this paper can be updated to reflect what changes could be made to the current version of DCAT to improve the geospatial aspect
The collection of information for GeoDCAT-AP for a best practice document was started some time ago (2019) but it was decided at the time to make it a discussion paper in anticipation of becoming a OGC standard.
 

What is described in the paper is now old. Taken from existing European projects at the time.
The slide shows how the information was gathered in the paper.
This is a good place to begin but it will need to be adapted.
[See slide]
Title:
Best Practice Details:
	Place
	Organisations involved
	Status (test bed, production, etc)
	Contact person
	URL to the materials 
Focus area of 5.3
- input/ harvesting
- Publishing
- Publishing as RDF
- Information mapping
Other fields included 
- description of Best Practice
- approach: workflow or tooling
- results / issues encountered [a good example was given at the last OGC meeting, also described in testing]
- Conclusions were also documented
What may be missing:
•	Challenges to implementation or testing
•	Implementation examples from around the world
DV - where is the template going to live so that people can update with their information?
DV - should there be links on this site to any current tooling that have been used for implementation?
RA - we need to work with the current AP version and remove the European only requirements and THEN start with a basic Geo-DCAT of which Geo-DCATAP will be a profile of this.
https://github.com/opengeospatial/GeoDCAT-SWG/blob/main/definition/geodcat-ap-geosubset.ttl
DV - the thought at the time that the GeoDCAT-AP was the one that everyone was going to use. For best practice I agree that this should be a broader look at the standard
RA – I have set it up so that we can do regression tests to check that Geo-DCAT AP is a true profile of the generalised Geo-DCAT. This would be supported by OGC.
- Formally describing the profile which will include a movement towards the best practice that is tested along the way. Schema’s need to match the best practice. Binding of DCAT to OGC records to match the semantic models. This way OGC-APIs will work with Geo-DCAT.
BC – I like the idea of identifying existing Geo-DCAT from the AP but DCAT has progressed so how do we modernise the existing AP whilst still making Geo-DCAT aligned with the current version of D-CAT 2.0 and 3.0.
RA – OGC will not decide what the Geo-DCAT elements will look like but they will support the alignment of the schemas, documentation, testing and versions.
DV – previous harvesting examples included harvesting from portals that had INSPIRE profiles of 19115 and just vanilla 19115. But these examples may be needed to explain the issues 
RA - https://github.com/ogcincubator/geodcat-ogcapi-records/tree/master/_sources/geodcat/examples
PP – What do we drop into the directory for you?
Background implementation instances/examples to check that our version of GeoDCAT meet the profile –> documents, csv files with mappings, and other materials.
DV – I have the impression that we need to give guidance on what is delivered. I will find one example to start the conversation to provide a template for others to submit their examples and best practices. (so they see how to do it).
We need the description of what is going on to support the technical implementation.
RA – does not think there are current good examples. But perhaps collect information but then look at them and then decide if there is a best practice in there.
BC – I would like to start with a user story approach. Why they chose GeoDCAT and why it was implemented the way it was. Then the issues they encountered. And other business requirements.
RA - human readable profiles, any machine-readable version, one or more simple examples as standalone files would be great. Particularly which part they are using.
RA – Perhaps create a directory with your own README file so that you submit at the level of detail you can
DV – call it Examples of Implementation (not best practice), ask for documentation or mappings etc, ask for links to any implementations etc. Then we can select a few examples for testing.
Good to understand what is out there and for them to understand there are better ways to implement.
Also from the examples process, we could then determine a Best Practice at a later stage.
@ provide a template for acquiring examples on GitHub so that it is collected in a similar way
RA - https://project-open-data.cio.gov/v1.1/schema/ is a US Government example.
DV – will ask the European implementers for their documentation. Also there will be a conference for INSPIRE and those that present.
DV – Another example could come from OGC-Euorpean-DCAT consortium
MS – ask Nick for his example for Aus-GeoDCAT to include in this work
RA - https://resources.data.gov/schemas/dcat-us/v1.1/schema/catalog.jsonld is an example of how US Gov is mapping to GeoDCAT
@RA will determine what maps to DCAT and what Geo types don’t map well which will then become GeoDCAT.
PP – talked about the sharing the UK experience for the DCAT and then the Geo extensions that they thought were important. At the moment it is just the basic core (data quality measures) and not the spatial yet.
RA – there are some sub-profiles that could be looked at. Eg statistical datacube, provenance, observations. There could be a lightweight CORE Geo-DCAT and then their domain profiles.
DV - Before next meeting can we collect some examples so that we can discuss what the template will look like to ask further questions.

ACTIONS
1.	Send out meeting invite to confirm the time and dates for the ongoing meetings.
2.	Seek information from the mailing list about any members that are unable to attend due to the time of day/night and ask if they wish to be part of the meeting if it was held at another time (this relates to Rob A.’s offer to run an alternative time at some point – clear with Rob first)
3.	GeoDCAT-* examples to be collected from the SWG and to be placed in https://github.com/ogcincubator/geodcat-ogcapi-records/tree/master/_sources/geodcat. They will comprise:
a.	Existing business cases and/or requirements for implementation 
b.	Documentation for users of implementation with any issues that arose with GeoDCAT-*
c.	*.csv mappings of metadata
d.	Implementation schemas
e.	?
4.	Group will create a lock-step template for people outside the SWG to submit examples based on what the SWG comes up with in 3.
In general, the scope of the SWG work will be to:
-	create a core OGC GeoDCAT standard/profile of DCAT v2 and 3 
-	demonstrate programmatically how the core supports the existing profile GeoDCAT-AP
-	seek to document a core OGC GeoDCAT and how profiles can be tested via OGC processes
-	documentation of Best Practice
-	


## Meeting notes: GeoDCATSWG 2023-Dec-14

+++++++++++
Request from Gobe (Hobona) OGC for a code-sprint:
- need a lead person from the SWG to attend the second half of 2024 a (virtual) code sprint event on metadata
- potentially Byron will lead if we can get the timing close to the ISO TC211 meeting in Sydney
- want to propose a face-to-face either side of the 11-15 Dec ISO meeting. This could be in the form of "regional" codesprints joining virtually as well. e.g., USA/Canada, NZ/Aus, Europe, etc
~~~~~~~~~~~~~~~~
- FOSS4G SotM Oceania is being held on Friday 12th November (https://osgeo-oceania.org/foss4g-sotm-oceania-conference/hobart-hub/)
From Alex Leith - organiser of the Hobart FOSS4G Oceania event -"Hey OSGeo Oceania Folks
I'm writing on behalf of a small team here in Hobart to flag our intention to hold next year's FOSS4G SotM Oceania Conference here in Tasmania, probably in November.
We are talking to venues now, and will put a full proposal and budget together in due course, but wanted to be open about our early plans.
If you'd like to be part of the committee to help organise the event, please let me know and I'll loop you in on our planning. You obviously don't need to be in Hobart to help out!
I'm really looking forward to hosting everyone in my home town and I think we're going to have a lot of fun!
Kind regards,
Alex"
~~~~~~~~~~~~~~~~
- Danny Vandenbroucke (KU Leuven) proposing a March workshop in Delft to connect the catalogue based standards code sprint
- Ivana Ivanova discussion about profiles for GNSS may be of interest
Name of meadata contact from Denmark - "Jan Hjelmager from Denmark, who works for the Danish gov Agency for Data Supply requested the slides as a support for his proposed improvements in their gov strategy. BTW, he is the author of ISO 19115-1:2014.." from Ivana Ivanova
- INSPIRE conference last week - GeoCat joined and they discussed catalogue and metadata issues. However there were no decisions made.
~~~~~~~~~~~~~~~~
Rob has been working on a big project to re-use artifacts - have been setting up various semantic annotations for GeoDCAT mappings
Pyload being extended to handle ontologies/vocabs etc
https://github.com/ogcincubator/bblocks-stac
https://ogcincubator.github.io/iliad-apis-features/build/generateddocs/slate-build/hosted/iliad/api/features/coverage_information_model/
> DSTL running a semantic workshop that may provide a focus on the GeoDCAT and the NATO community. Potentially a thread on GeoDCAT will be funded.
============
Next steps:
Begin the conversation with the people involved and see if there are others that may want to join the code sprint.
@Byron will begin the conversation by sharing our thoughts on how to proceed with the code sprint.
============
@Marie and Danny to have a meeting about the work she is undertaking around DCAT etc
@Byron to upload the recordings to the OGC hub
@Byron will leave the dates as is and a poll will be set to determine if the times need to be changed.
11Jan->11Feb Margie is out
11 & 25 Jan Danny is out
@Rob has asked for examples of (Geo)DCAT to be made available to the OGC-incubator (?)
~~~~~~~~~~~~~~~~

=====Meeting ended 6:45pmAEDT(0745UTC)============

## OGC GeoDCAT SWG January 11, 2024 . 7:59 PM . ID: 791037533

+++++++++++
Transcript

00:00 - 00:03
[speaker unknown]
This conference will now be recorded.


00:04 
Byron Cochrane (OpenWork)
Ok, so now, that gives us some notes, as well as the recording that I can capture together gets. 
I'll share my screen. 
So, at least we can looking at agenda.
What is? 
I'm the right one.
There we go.
I always have too many windows up and it's hard to find.
Bear with me.
Sorry, that I'm not seeing it or is it?
Strange.
Maybe I just need to share my screen then.
Oh, there it is, Right there.
The one that was highlighted?
I'm here.
All right, so, yeah, I've started to do some things, as it's just in the GitHub repository for change, some titles, and ever running Agenda section, and doing answer.
I guess we've kind of, done are our check in, just, I'm just saying, are all updated.
That's just kind of to shift gears.
I always like to add that, in that.
But, anyway, the first thing I have is I had this, there's been some contact with them on their work that through, you're Danny and bark.
I don't know these people, Bart, and Newfoundland, and Elaine, that Frank car, find their names, right?
Have been working on this to a certain extent.
They've been mostly focusing on ...
AP aligning it with the latest p-cap, three, point zero, And that's just for the high value data sets.
But this is triggering them to look at the GOD cat AAP as well, and what to do with that, They really haven't started work on it, but there's, they're looking at it.
So there is a piece of work that's work that's launching very much along our line, and they're very excited to become part of dark.
There is a little bit of technical issue around O D, C, and their membership and such.
Scott's already been in contact with them, and it looks like they're if.
They need it.
They can add that because they may not, as sensor, kind of aligned with inspiring.
Such it might be able to jump right in, but they don't know, it might take longer to do that and set up their own MOUs.
So there looks like they end up an MOU with, with ..., and likely with join us in February.
I'm hoping by this time in February, they're coming in, and joining us.
So, that's the first item on the agenda.
That's kind of just about what's going on.
Danny's, looking at the, not on the agenda, but Danny is busy on some stuff trying to pulled together, earned art and such.
And that's as part of that.
So, um, various other things going on.
The first ones: other outreach, So if you want to start, you're talking about this Taylor Campbell and he had a.

03:39 
Peter Parslow
Trailer Campbell works in the Creative Commons organization.
Company, anyway, is photoresist e-mails, talked about Creative Commons, He got in touch with me via the ISO TC 2 11.
I'm sorry, secretariat's maps an e-mail to match us through this, does metadata choices they make.
So, he is looking at, um, metadata values related to search ability.
So, particularly Creative Commons point of view.
What do you put in your metadata to say, your data should be attributed?
Someone re-use it and then find debilitate the various things and usability licensing.
So, I.


04:28 - 04:29
Byron Cochrane (OpenWork)
You fade it out.
Can't hear you.


All right.


04:39 - 04:39
Peter Parslow
Ok.


04:41 - 04:41
Byron Cochrane (OpenWork)
Sounding better.


04:43 - 04:44
Byron Cochrane (OpenWork)
I think.


04:46 - 04:47
Peter Parslow
Switch microphones again.


04:48 - 04:49
Byron Cochrane (OpenWork)
Ok, that's better.


05:05 - 05:14
Peter Parslow
So, this, Tyler Campbell is searching, particularly, not geospatial aspects, but he did get in touch with ISO TC two licenses and interested in what we're doing, the geospatial world.
So he's looking at search ability fogged ability and usability, particularly things like licensing, and how, how, how will you say to the metadata, how your data should be attributed to its were used creative?
Commons interested in that kind of thing.
So I said to him that I say, well, no more than five metadata.
So that is why to use It's actually got some weaknesses in these areas.
It's, it's not used consistently for licensing, because it wasn't designed in that way.
It's recommended, actually, looking at the cat.
Because it's great that many of us are moving towards, take out anyway, and because actually, in some of these things, it expresses, stop, you can express yourself well, clearly.
Ants said I had some contracts where, in the European Commission antidote to see where we're working in the DC.
Area that I'd only ever with the actual decaf, just what?
Use what's online.
That led me to then look at who the ...
Bosses, where, and notice.
I knew two of them personally, but I've never spoken so ....
So I gave it all those names.
And then he asked if I could put them in touch with.
Does the OGC work?
So I picked up on via an e-mail about that, and with that the European Commission work, where I Right, I have forgotten the name of the person I put them in touch with andrius.
Um, he said He does it with a Jeep.
So, I e-mail but it's Tyrone and Andreas yesterday at Pirates put that on the agenda here.
So.
I guess it's the reason why you put the next thing on the agenda two, because they're the two, the J-th Teakettle, also.
So I went to the idea that, perhaps because the closer to our community to say certainly Simon is obviously the Balloonist whose names I didn't even recognize.
That's on the public p-cap spec, saying, these authors.


07:15 
Byron Cochrane (OpenWork)
Yeah, and I think we'll probably get more involvement with Simon going forward.
He he saw a man to Singapore though GC meeting there, chatted with him a little bit.
And of course, Rob's works with him quite a lot.
Rob Atkinson.
Like this group as well.
So they were chatting on this topic, and I was chatting with a moment's topic quite quite a bit.
So, I'm hoping Simon does get more involved.
It's certainly an important source for payment because I do these alignments that way.
That's that seems, like really good, kind of a glue, to a certain extent between Rob's work that I see as kind of narrow in the weeds a little bit on the vocabulary words and everything that we need.
Making sure those are there.
Danny's work that's kind of best practices, bridge those sorts of things that might be really nightstand and adult.
So the other thing I put down here was I don't know this person that's what's I believe rates at the last meeting by Obama.
I have another about the young.


08:29 - 08:29
Peter Parslow
My.
Guess.


08:31 - 08:31
Byron Cochrane (OpenWork)
Yeah. 
I get.
That.
He's the he's interested in getting involved and and he's also deeply involved in the TC to 1111, 5 dash 1 or so.


08:44 - 08:44
Peter Parslow
Yeah. 
So there hasn't been anything happened since 20 14.
I forgot about. 
It.
Yeah, leading.
That. 


08:54 
Byron Cochrane (OpenWork)
Have, we have, the last one was adding in the dynamic data and stuff.
And previous to that, added.
Some things on, one of the biggest things was on being able to have like Arc at the links.
To them to.
Such in there.
So there's been some work there, but not a lot.
And currently the other aspect that's going on now with 1 1 5 is the JSON encoding.


09:25 
Peter Parslow
Yeah, that, which, I'm not saying anything about that, but just yeah.
That's great.


09:33 - 09:34
Byron Cochrane (OpenWork)
That, isn't it?
Yeah.
Yeah, that's something that one wanted to stay aligned with.
I'm I'm on that group for TC 211.
Just, you know, not a super active participant but keeping track of it.

So, that was just kind of a rundown of some of the recent stuff that I've that I've heard about.
I'm not too sure what, what else is out there and it's been more on the lead on making sure we're getting on touch on that.
I'm trying to, the way where we're kinda explain this up, as I'm going to try to keep much more active on organization.
The meetings and the and the resources and everything is going be more on the boots on the ground.
Getting the nice things together.
So that's the kind of, yeah, someone that's.
That's kind of where we're at on that.
So without him here, I'm not too sure where to go with, that.
That's, that's most putting new, about this slow time of year.
What's going on?
So the next thing, and then, unless anyone has anyone else that they think is worth talking about on who we should be bringing in, and if any more contents, for any thing popped up over the meantime.
Oh, I did have one question on the Creative Commons stuff.
Can't real practical work, I've been doing the metadata lately with catalogs and metadata.
One of them, in particular, this bit on attribution, was really.
And I can see, that seems like with the Creative Commons stuff, that's going to be really key with their works.

11:25 
Peter Parslow
That's That's the thing he put trust in, his lists of things to know about because he knows that if someone cites a Creative Commons license and they probably want to put in, you know, exactly what it is, C, C B Y, then they want to put in, What should you say about the attribution?
Because that's the bits of areas from Publisher to publish it.
So, yeah, if you're happy for me to share your e-mail address with him, then.


11:48 
Byron Cochrane (OpenWork)
Sure.


11:50 - 11:51
Peter Parslow
Basically, just checking that.
People are comfortable with, having their e-mail address is given strangest and then they get on with it to a great extent to look interested to know what goes on.
Because in the UK, as a Bachelors in Europe, as the high value datasets, we've got a sort of parallel segue into the UK.
Claim, to turn that back on, the EU is always interested about the Dick.
So I tried to define how best to use ...
Acid, and sharing data, and the geospatial aspect of vectors.
The geospatial community is engaged in that via leap.
If the.
Other classes come up.
With the answer on attribution that, and I'd be happy to promote that into the UK.
So I didn't show that the summit can people on the Island and Christine, into the your side.


12:39 
Byron Cochrane (OpenWork)
Because what we were doing is we're trying to extract that out of the ISO 1911 5 metadata.
And it was really kind of difficult.


12:47 
Peter Parslow
Yes.
Wasn't something we thought about 10 years back.
I think.
At.


12:52 
Byron Cochrane (OpenWork)
Standardized ways, we came really close to what he needed.
And output is basically a schema dot org JSON.
All these type format that exports out from the catalog, that it's that it's extracting it from the ISO metadata.
But that was the reason they needed to have those standardized attribution statements.
So I think that other thing to capture in our, you know, make sure we capture this and Decamped, you know?
Yeah.
All right, so code sprint plans.
One of the things that's been going on, I think, maybe kind of an organizing aspect of the year ahead, is to advance, it sounds like now.
Danny was already planning to have a metadata summit of sorts that would be centered around this GOD cat work as part of the the O G C T C.
Meeting in Delft.
I haven't heard where that Scott tonight and He had some funding with for it.
Unfortunately, because the schedule is so fall for the ...
Conference already, could only seem to get the thing events any time available, is going to have to be on Friday.
And that kind of worked for a lot of people.
Unfortunately, it doesn't sound like it works for you, Peter.
But I'll see where that goes.
I haven't heard any updates on that.
And the funding is, where it sounds really good to me, because the only way I could possibly get there is if there's some funding available.
So, that would be really good.
Forget people there who need to be there.
Me and others.
But.
Yeah, so that's the first bit.
So we see that it's kind of.
Stomach B, What, what do we want this to do, or the various different metadata?
It's their strengths, and weaknesses, and how do they all fit together?
At least from my point of view, that's how I would sum up what we are, what we're really wanting on that.
So it allows us to focus on what we need to do for, well, for us, what the import most important things are to focus on and the GLD cap.
Um, you know, so that's that's what that's about just kind of pulling together.
Certainly, the OGC standard, uh, API records be part of this as what stack.
And wherever else that we feel is really keen on this, I'd like to get some data site and schema dot org.
Sort of the aspects on it, too, since those seem to be pretty keen for most people to support.
So that's what that is.
The second one is something that goby had reached out to the chairs of the Metadata and Catalog records groups, too.
Uh, they are proposing to have a metadata code sprint.
At the last half.
The proposal was from ...
Ever metadata sprint in the last half, 2024.
And then, asking if there was a interests, they don't really have any funding, they find out on further discussion.
And didn't really know.
I know more now than I did that when we last talked about this, and I'll fill in a few gaps.
So the funding really weak, but we did, at the last means say that this would be really good to at least have a hybrid thing.
And with, with people like Robin and Simony, being in Australia and such, and very convenient for myself, aligning with that, So GC, or the ..., it's, it's, ISO, got my notes from that ISO 211 is lining up their December meeting to happen in Sydney.
It's not finalised.

Have.


17:01 - 17:01
Peter Parslow
Really.


17:01 - 17:12
Byron Cochrane (OpenWork)
Strong, like it's going to be there as far as I know still, and there's also a FOSS4G, and that might be kind of important to have both of them, that's not actually in Sydney.
It's in Hobart.
If we have new, the ISO TC 211 doesn't necessarily gather people who might have the coding skills, as much as others.
So having the FOSS4G happening similar time might be really good.
There are several topics that would be really nice to pull into this, as well, that are really hot.
And that's part of the world.
One would be, like, Indigenous data issues, something that I'm starting on him.
And then, looking at how that might align, sort of, what can you share, what can you not, and how do you manage that, in that space.
That might, That would be a really good spot to be looking at that, because a whole lot of work that's been happening there.
And we're kicking off quite a bit, and using tools, just, for instance, of some of the stuff we might mixing to code Sprint that button.
I'm having the right people there.
The way I see this happening is that the reason that was, as I said, that it was, uh, proposes an online event and OGC didn't see having any funding for.
So, setting up a spot to meet and such wasn't that good.
But the other aspect of having it in, and Sydney is that I believe I can line up some funding through the ICS, Sam, Uh, inter-governmental committee surveying and mapping, who have a metadata working group that's kicking off.


18:41 - 18:42
Peter Parslow
This would.
Be a really good thing.


18:44 
Byron Cochrane (OpenWork)
Or, them to be back in and supporting, and it's got all the major players across Australia and New Zealand, dairy, and ....
So, it could be a really good way.
It's starting some of their work as well, So, I'm hoping to get some, some support from them, at least, and providing the venue, such in Sydney at the time, that that should be very possible.
That's where that's at.
Again, it's been January, and that's part of the world.
It's nothing concrete to state more than mad about it.
Right now.
You can't get anyone to commit to anything at this time of year, so.
But hopefully by the end of the month or early next month, we start getting a little bit of at least signaling on who we have available to participate in such.
We have metadata working group meeting the end of this month, and then I'm going to bring that up there and, uh, give a bit of a talk on it and see if I can drum up some.
Some support that.
And I don't think it would be too hard.
So that's what the code sprint stuff, and sort of more working session aspects of it look like at this time.
Um.
Otherwise, it's going to be all done at this point.
We see most of work being done in that through these meetings, and yeah, the lid off lying in between where it needed that that's where we're at on that.


20:26 
Christin Henzen (TU Dresden)
What do we have to prepare for the code sprint proposal?
Is it that we have to have to collect topics, concrete implementation topics, or is it more open?
So, I've never been to a code sprint before.

20:46 
Byron Cochrane (OpenWork)
Yeah, let's see.
I'm going to try to find e-mail.
I had a barebones e-mail, I sent to go away on this topic.
Now, let's see what I said.
It was awfully vague at this point.
I have been to one before.
I went to one a year ago last September that was in London.
And it was, essentially, it was largely around ODBC API records, but at all that it was a Metadata Codes grant.
And, yeah, quite a quite interesting.
And it, we did have a few focus things there, but mostly, it won't develop I, the people who showed up, a fair amount of flexibility to it.
So, I'd like to see that a little more focus than that.
And, like, if we have a good idea of what specific issues we're facing, and what we should by then, so you should add this, the the framework for the DOD pretty much there, I would think, by then.
So, I would guess that what we'd be proposing is, uh.
More on the implementation side, actually would probably be lower.
Um, don't know if we'd have any.
Unlike from Geo cap there, in person, but certainly online and being able to implement it in platforms like that or are bringing in some of the aspects from Pi CSW and such that might be some implementation aspects.
And on the side here and in our shop are trying to create some metadata creation and translation tools.
Our agenda for the year, so some perfect prototype implementation tools that actually support it, as what I would see, from my point of view, that I'd like to include those sorts of things.
Translators would be a big one, too.
Between the standards, how do we take a TC 211, ISO, 19115, and express it in and GeoDCAT, or, datacite, or one of the schema dot org?
How do you do that?
So that that would be something that I think we would probably be kind of more on the implementation side at this point, that feels like, but, at the time, it would be best suited to, and very suited to code sprints are, tend to be more on the implementation issues?


23:27 - 23:28
Christin Henzen (TU Dresden)
Yeah.
I think that is equal to suggest.


23:35 
Byron Cochrane (OpenWork)
So, yeah, let's see.
It's gonna see what I had written in.
So I said that because of last main, I suggested that I could serve as event organized events, so willing to do that.
Considering all the other things, going on, and sharing and co-chair of this group and such.
It's things like that.
Um, of good fit for me at present, so I propose that and that we would do a highbred.
Yeah, I don't know if I've said too much more.
And the alignment with the metadata catalog summit at the OGC.
So do you see meeting?
So yeah what I basically told them it's one of the outputs of that meeting in Delft would be Agenda for this Code sprint.
That's how we talked about it last.
Week.
So that's where it satisfies.


24:56 - 24:57
Peter Parslow
Certainly.
Second, code sprint switch, where the sponsors of this week, gifts the code sprint things to focus on.
That.
More likely, particularly, I think, with metadata, because that's a lot of bits of it, People don't tend to spend their lives focusing on it.
And therefore, they haven't done to arrive with a We need to crack this particular site, where So it's like an API tiles for something they say.
I've got to make sure that my data works, So.
Yeah.
Some prep for that wasn't in the metadata one in London, would have been in other code sprints, So sort of focused on data focus cards.
And it was surprising to me, how much useful stuff gets done.
It focused ones with it.
If we want it to be useful.
In a particular direction.
We have to tell it what direction we wanted to do so.

Yes that's.


25:47 
Byron Cochrane (OpenWork)
Sometimes like in the last 1 1 of the things I've had this, there's some bhargava, PyCSW that I've been wind effects essentially Buggies or a better Niggling sort of issue there that it doesn't output it doesn't handle the 1151 standard it's only the old 2 or 3 step and also the one.
It's like kind of a real problem as part of the world where we've really got.


26:19 
Peter Parslow
European. 
Like it's.
Also, code sprint can give the opportunity for some focus time.


26:25 - 26:27
Byron Cochrane (OpenWork)
Yeah, And it really did.
I got together with the angelos well, he wasn't there.
But on line and the along with Tom and and, uh, got something framed up to do that and says, it ended up spilling over back down to this part of the world.
And we have a one that I haven't seen the, the inside workings of it, but got a solution worked out based on stuff so it all started there.
And so the alignment with their work and made it much more possible.
So that was an example of something that just bubbled up at the time because the right people were there.


27:03 
Peter Parslow
Yeah.
Think Chris Stream other code sprints, too.
So those are two sprung problems I give the software cites the chance to update.
Some implementations are totally new.
Area puts those, often, Then, when several people are doing that together, they agree.
That actually is.
A standard could be better worded in this area, or this, but it's fundamentally broken shouldn't be implemented.
And that is obviously what this week gets back from it.
To say, OK, we will rewrite that's a bit uncertain.
We now understand why the implementations are turning out different inter operating occasionally.
That that's what comes out of it.
So, if it isn't that, then it's a ..., which, like, you can, then, get the chance to say, in the OGC process, its, we've now got three implementations or something, rather.
The church helps me.
So.
Kinda experts that really use away with something to see, 2, 11, doesn't do we.
We sort of like sticking on oil.
Would you see generous enough to let TC 2 11 stick that enabled?
Some of the Code Sprints, but we don't have money, so that is sponsoring the traditional sense.
Oversee a number of us, I work for mapping agency, so geospatial data agencies and so on.
So, sometimes that, we can get sponsorship, if we can persuade our, given budget holders, say that, that's a useful area, that needs a bit of focused on it.
So, it went as the coach forgets to find.
There's often a bit more chance to someone like Ordinance survey, or Natural Resources Canada, or whatever to say.
Yeah, we recognize I probably want to fix.
And was a ...
Cat because of its out for stroke alignment, with use in high value datasets and so on.
As it says, that ...
Link and other links in Europe should be, There should be quite a bit of interest, and.
Supporting natural life overseas at the European deadline is the summer, but I'm sure will come.
The students, everybody.
I'm sure they'll still be people wanting to have the implementation is actually fixed later in the year.
So it doesn't mean everything is going to get done by June.
I don't know how that feels in Europe, at present.
We're well aware that this is very aggressive deadline to get the metadata for high value datasets out there.

29:27 
Byron Cochrane (OpenWork)
Yeah, that's interesting.
That can be a good, because, yes, all you're going to have by June will be probably something that not well tested and the solution, most likely.
So, Dave and I won't have implementations, So, certainly, things are scared of fallout of that, that we could address this.
There's one other resource, too.
I just thought of a person, that's the end.
In Australia that will be really key and aligning it with the TC 2 11 meeting Will be really good, and that's at Evert Bleys.
Yes.
Old school, working with XML all very heavily in the, in the TC 211.
But he is knowledge of that.
It's just.


30:15 - 30:16
Peter Parslow
It's very deep.


30:17 - 30:18
Byron Cochrane (OpenWork)
Yeah, yeah.


30:19 - 30:24
Peter Parslow
Yes, I'd expect it to be there have been if it gets to TC two olefins pretty well wherever they are in the world.
So I'm sure he'll be able to get to one.


30:26 - 30:36
Peter Parslow
I'm waiting for, my city is, this, is, Chris Body to confirm that it's gonna be, it's, I think, it's just some other wrinkles drying out before we're able to.
So it's still Sydney, TBC, Yeah.
Tongue in cheek with Evert Use a slightly jokingly said, oh, he's looking forward to the metadata being expressed adjacent because they can retire.
I think you'll find there'll be a lot of it around XML for a long time yet.
But.
It.
Doesn't intend to lead JSON, but he could say it's the next thing.
That's the right thing to.
Do, because a lot of work for retired.
Hey, does he have somebody is actually reside.
Yeah.
Anyway.
All right.


31:14 
Byron Cochrane (OpenWork)
So, that's all of, you know, kinda the stuff that I had on lined up for this meeting today, but there was just one other topic.
And I've been promising to send out a poll and figure out what the best times to be, to have meetings, that looking into one of those.
One of the limitation factors on that is that since it's got to work for the two co-chairs, one being in New Zealand, one being in an animal, Belgium makes it really limits the options for us.
And yes, totally.
Almost 12 hours difference.
It is 12 hours times badass.
So.
I don't know.
And then we're coming up to the time changes.
So, we're just looking at forward.
It feels like we really probably won't have.
Um, your next meeting should be pretty well attended a pulping.
Maybe even not by Australian people, so, you know, we probably won't really get into it till February and hopefully we have liked the people from ...
Such too.
So, that's just a couple of months before time change happens.
So my proposal now is let's issue of poll for.
Or Mar four after the March time changes and see what, what people want to do.
That sound sensible to you to that.
It's what I call about an e-mail from this.
Because changing time to this want to avoid as much as possible, even if it's bad times, at least when you know, it's less likely to have people drop out and disappear.
Ok, hearing no objections on that.
I'll just go ahead and put that into, post about this meeting, and say, that's, that's what we'll do, and, And ask about.
Just if people want to say.
On the last day, I'd really like to be part of this, but the time it's just awful, I could do, sometimes, I'll just as permanent, propose some times that would work for them.
If that's the case, and that it.
Rather than put out a poll right now, just kinda feel it out and put out a poll for April.
Anyone have anything else?
Ok, so, um, yeah, I guess we'll keep this main a little short, and Happy New Year to everyone.
Hopefully, 2024 isn’t as scary as what I have here, it might be.







