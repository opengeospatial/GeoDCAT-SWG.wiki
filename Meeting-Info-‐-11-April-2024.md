OGC GeoDCAT SWG

April 11, 2024 . 9:47 PM . ID: 791037533

Transcript

00:00 - 00:02
Rob Atkinson
This will now be recorded.


00:03 - 00:11
Rob Atkinson
I started building a register for testing and GOD catch, in the context of the the IGC API records.


00:13 - 00:25
Rob Atkinson
And the this is sort of part of January Testing, mapping various metadata schemas to ..., or to decaf, and identifying what the missing parts are that could go into ....


00:25 - 00:29
Rob Atkinson
So I've been focusing a little bit on the IGC Canon.


00:30 - 00:48
Rob Atkinson
So starting with IPI records and looking at stack, which is I declares itself as a profile of GDPR records and have a whole series of sub profiles so, for example, electro optical extension of that.


00:49 - 01:05
Rob Atkinson
So what that would look like if we, if we were to build it, would be we'd have the GOP Recap Profile for stacker electro optical will be a profile of the Stack electro Optical Extension of Stack, so sort of based on idea if I recall it.


01:05 - 01:09
Rob Atkinson
So that's what the specification is, already tell us, give us as those phases.


01:12 - 01:13
Rob Atkinson
It has both collections and items.


01:15 - 01:19
Rob Atkinson
And then it would also be a profile of GOD cap profile of stack.


01:20 - 01:29
Rob Atkinson
Um, in this case, all right, item is just a bit of work and which is via a profile of GOD cat, which would be a profile for decaf.


01:29 - 01:39
Rob Atkinson
So, the, Margaret, I have a placeholder fatigue had simply so, I can add it in as a building block, even though it's just a reference to the ontology online?


01:40 - 01:41
Rob Atkinson
Underneath the hood.


01:41 - 01:46
Rob Atkinson
So, basically, it's the dependency chain as being is what we're doing.


01:46 - 02:00
Rob Atkinson
And then, for each one of these things, what we would do is we take the examples from the, the various specifications, sort of like that, the canonical examples, plus any others we want to add in.


02:00 - 02:02
Rob Atkinson
We can have as many examples as we like.


02:02 - 02:10
Rob Atkinson
And then, we check to make sure that they, they match the schema they claim to, um, in this case, the stack extensions.


02:10 - 02:12
Rob Atkinson
And it claims to be.


02:14 - 02:16
Rob Atkinson
Compatible with records.


02:16 - 02:21
Rob Atkinson
And so, it potentially pulled up the DOD kept records schema there.


02:22 - 02:28
Rob Atkinson
And then the JSON LD context is the bit that maps each of those to the various ontologies and vocabularies, OK?


02:28 - 02:33
Rob Atkinson
And that's kind of where there's very little geo decal part of this, because we're building Jody Cat up.


02:34 - 02:46
Rob Atkinson
But if you like, this starts off with identifying all the parts, which, of the examples, which can be mapped up to existing vocabularies.


02:46 - 02:51
Rob Atkinson
And if you'd like, the bits, which are missing candidates for putting up into DOD cap.


02:51 - 02:54
Rob Atkinson
So those building blocks are already there and building.


02:54 - 02:57
Rob Atkinson
Well, we can sort of stuff working through.


02:58 - 03:08
Rob Atkinson
That's a the idea is we can we can look at **** all these various other metadata standards like, for example, this specialized profile of STEC.


03:09 - 03:11
Rob Atkinson
What would it look like as a geo decal profile?


03:12 - 03:22
Rob Atkinson
So that's just yeah, probably all we need to cover just to let you know I've started that process of we're building some test harnesses for this.


03:23 - 03:34
Rob Atkinson
So if I just go back to the top level, you see basically this pulls in three sets of building blocks, the OTC main the ones which are defined in the ADC.


03:35 - 03:39
Rob Atkinson
Specifications that have been published GDC API records.


03:39 - 03:39
Rob Atkinson
This.


03:39 - 03:41
Rob Atkinson
Now, this hasn't been published fully yet.


03:41 - 03:44
Rob Atkinson
So, you've got to separate records.


03:44 - 03:58
Rob Atkinson
And then, we've got them a stack, set up a set of building blocks, which allow us to look at the stack specification independently of the mapping to geo decaf.


03:58 - 04:07
Rob Atkinson
So, there's a bunch of moving parts to sort of just been building it up, and sort of testing that the examples present for each one.


04:07 - 04:16
Rob Atkinson
So we can do compatibility testing as we go, Fight it off bit by bit, rather than try to create one very, very large specification and then try to test to see if it works.


04:19 - 04:20
Rob Atkinson
That makes sense.


04:22 - 04:23
Rob Atkinson
That was all I was going to show you.


04:23 - 04:26
Rob Atkinson
And the links there, in the chat at all.


04:27 - 04:27
Rob Atkinson
Open source.


04:28 - 04:28
Rob Atkinson
Accessible.


04:29 - 04:30
Rob Atkinson
Cool.


04:31 - 04:38
Danny Vandenbroucke
I think it certainly makes sense, and it will come back your, well, the approach, the building block approach.


04:38 - 04:54
Danny Vandenbroucke
And then would profiles, in our proposal to do a more elaborated workshop Because we heard already during the meetings in Delve, that people are interested in that, but maybe they are not yet enough aware how it really works.


04:54 - 04:57
Danny Vandenbroucke
So, I think now, you explain to you five minutes.


04:57 - 05:12
Danny Vandenbroucke
But, I think it would be good to have a real dedicated session to which some illustrations that people can ask questions and so on, But that will come back in the proposal for a summit slash workshop for the next, or you see me.


05:12 - 05:13
Danny Vandenbroucke
Think that is on the agenda.


05:14 - 05:15
Danny Vandenbroucke
But I think.


05:15 - 05:19
Rob Atkinson
We absolutely documentation on how it all works as well, it.


05:19 - 05:19
Danny Vandenbroucke
Just.


05:19 - 05:20
Rob Atkinson
....


05:20 - 05:26
Danny Vandenbroucke
Yeah, plus, I play with the idea, because also in European project, it's coming up and people are asking on.


05:26 - 05:30
Danny Vandenbroucke
It's also on other related topics, by the way.


05:30 - 05:48
Danny Vandenbroucke
And one of the ideas is to develop a kind of training module, that people really understand how it works with some examples illustrations and maybe even some between brackets exercises or examples that can be further elaborated.


05:49 - 05:52
Danny Vandenbroucke
So I also in Delft, I heard a lot of interest.


05:52 - 06:00
Danny Vandenbroucke
And there was a lot of discussion on it, OK I will share or are there any questions for the already?


06:05 - 06:06
Rob Atkinson
Enter?


06:10 - 06:11
Danny Vandenbroucke
Someone raising.


06:11 - 06:11
Rob Atkinson
Hopes.


06:12 - 06:12
Byron Cochrane (OpenWork)
And.


06:13 - 06:26
Antje Kügeler - con terra GmbH
That was me actually a bit off topic, I think, but I was thinking at first when you started talking that he was an observation instead of electro optical Extension.


06:26 - 06:37
Antje Kügeler - con terra GmbH
And I was wondering, is there any kind of, I don't know, policy lookup list or whatever, that these kind of abbreviations are being used.


06:39 - 06:41
Rob Atkinson
Look, that's a really, really good point.


06:41 - 06:53
Rob Atkinson
And in fact, one of our ambitions is to get this methodology accepted, and write appropriate policies and procedures for specification development.


06:53 - 06:54
Rob Atkinson
And naming is one of them.


06:54 - 06:57
Rob Atkinson
And requirements for testing examples is another one.


06:58 - 07:01
Rob Atkinson
So, yes, it's certainly in our ambition that.


07:01 - 07:02
Antje Kügeler - con terra GmbH
We start.


07:02 - 07:03
Rob Atkinson
Creating some improve.


07:04 - 07:08
Rob Atkinson
But the moment we've got A I just thought, I'd say, every standards body have.


07:09 - 07:09
Peter Parslow
Has a.


07:09 - 07:16
Rob Atkinson
Standard development methodology, which is kind of, now, a whole bunch of point solutions.


07:17 - 07:21
Rob Atkinson
And copy and paste the bits of spec to say, oh, this is compatible, that to copy and paste.


07:21 - 07:22
Rob Atkinson
Now.


07:22 - 07:22
Antje Kügeler - con terra GmbH
There isn't.


07:22 - 07:28
Rob Atkinson
Really a lot of sort of governance and testing and looking at the thing as a coherent whole.


07:28 - 07:36
Rob Atkinson
One of the things that we do with the building blocks, which I haven't bothered showing here, is that we actually build a Knowledge Graph out of all the moving parts.


07:37 - 07:44
Rob Atkinson
So, no death, which is part of what we call the IGC Rainbow, which are sort of now approach to linked either.


07:44 - 07:44
Peter Parslow
Introverted.


07:44 - 07:44
Rob Atkinson
Looking.


07:45 - 07:46
Rob Atkinson
But, um, yeah.


07:46 - 07:56
Rob Atkinson
It's that, it's a really, really good point, and we have, we haven't yet been a position where people are willing to commit to procedures and policies and procedures.


07:57 - 07:58
Antje Kügeler - con terra GmbH
We have to.


07:58 - 08:02
Rob Atkinson
Have a lot of ad hoc fast efforts as the way Standards are done.


08:04 - 08:05
Antje Kügeler - con terra GmbH
Ok, great, thanks.


08:07 - 08:10
Danny Vandenbroucke
Any other question for up or comments?


08:14 - 08:27
Rob Atkinson
By the way, I also thought AI has got to be with observation, and when I started looking at the examples that, I actually start seeing the details, which is a classic example of the fair principles not really being well supported in the current form.


08:29 - 08:32
Danny Vandenbroucke
No, certainly, irrelevant points.


08:33 - 08:43
Danny Vandenbroucke
Ok if there are no other comments or questions related to what Rob introduced, I would like to discuss the the idea of.


08:43 - 08:50
Danny Vandenbroucke
Well we had the idea to have kind of we called it first summit and or slash workshop.


08:51 - 08:53
Danny Vandenbroucke
For Delve that since the Delft meetings.


08:53 - 08:58
Danny Vandenbroucke
So full GC were only on four days not five days because of various reasons.


08:58 - 09:04
Danny Vandenbroucke
Some being Friday, a special day for many European countries and organizations not.


09:04 - 09:06
Danny Vandenbroucke
Well if staff is not what's not working.


09:06 - 09:18
Danny Vandenbroucke
So everything was a four day so it was impossible to have in Dallas the Real dedicated, expand that workshop on the made about that topic, not necessarily only GOD cats.


09:20 - 09:22
Danny Vandenbroucke
So we gave up that ID for the left meeting.


09:22 - 09:23
Danny Vandenbroucke
So we had good meetings.


09:23 - 09:31
Danny Vandenbroucke
I think, I think into a room where, I don't know, around 20 people and then maybe 5 or 8 people online.


09:31 - 09:35
Danny Vandenbroucke
So that was, still Interests tend to wear some good contributions.


09:35 - 09:39
Danny Vandenbroucke
But it was very packed and everything had to be discussed.


09:39 - 09:43
Danny Vandenbroucke
Very well short.


09:43 - 09:54
Danny Vandenbroucke
So we have not really the time to go in details and were a lot of issues, raised or put on the table without us being able to really go in depth.


09:55 - 10:00
Danny Vandenbroucke
So that's why, me and Byron, we were discussing earlier this week a little bit.


10:01 - 10:04
Danny Vandenbroucke
To do this now in the next meeting.


10:04 - 10:08
Danny Vandenbroucke
Of course this is not in Europe but in Canada, Mario.


10:10 - 10:21
Danny Vandenbroucke
But as we know, it's always difficult to find a good time slot, so we need to, I guess, upfront because the coal is usually quite late and then you have to be very, very fast.


10:21 - 10:25
Danny Vandenbroucke
I had only 2 or 3 times slots are remaining.


10:26 - 10:30
Danny Vandenbroucke
When I booked the time slots for the Delft Meeting.


10:30 - 10:31
Danny Vandenbroucke
So we were a little bit late.


10:31 - 10:41
Danny Vandenbroucke
Fortunately it was early in the morning so it was OK, but now we need Maybe and maybe Rob might explain whether this is possible.


10:41 - 10:53
Danny Vandenbroucke
I think we need to agree upfront, maybe with Scott to half or a dedicated slot, or summit, or workshop on the Friday, when, usually, the planning committees or to have.


10:53 - 10:56
Danny Vandenbroucke
It's like, most summit.


10:56 - 10:59
Danny Vandenbroucke
I'm not wrong, which are open jury different meetings.


10:59 - 11:12
Danny Vandenbroucke
So, in parallel sessions, but I don't know if we can decide or provide our preferences ourselves, and all this works.


11:13 - 11:17
Danny Vandenbroucke
So, maybe first, we need to discuss what we think is the best way to do it.


11:17 - 11:31
Danny Vandenbroucke
So one is, if we want to do a workshop that is not only discussing ..., that I have also on the next slide, a few other sessions, I remind them, we have to make it a good agenda.


11:31 - 11:38
Danny Vandenbroucke
Of course, I think we would need half day or full half day, at least, if we need more, eventually.


11:38 - 11:39
Danny Vandenbroucke
But, OK.


11:39 - 11:41
Danny Vandenbroucke
If it's on the Friday, that's possible.


11:41 - 11:46
Danny Vandenbroucke
Usually, Summit A, several It's also more than one slot.


11:46 - 11:57
Danny Vandenbroucke
So it's several slots, but then in parallel, so, and then we have to decide, or to give our reference, I guess, or have an idea of if It's better to do it on Friday.


11:57 - 12:00
Danny Vandenbroucke
But then the risks, of course, that some people already left.


12:02 - 12:10
Danny Vandenbroucke
Or do we go for a real session during, during the regular sessions?


12:10 - 12:25
Danny Vandenbroucke
And that would be, I guess, better a morning session, because that's OK to be seen to be confirmed by different members from, whoa, Europe, and australia slash new Zealand.


12:25 - 12:40
Danny Vandenbroucke
So I don't know if there are some IDs there or better insights, because I understood from Scott before that it's possible to to ask for kind of ID for a summit.


12:40 - 12:44
Danny Vandenbroucke
But I guess also maybe the local organizers want to organize a summit.


12:44 - 12:47
Danny Vandenbroucke
So I'm not sure on this how this could work.


12:51 - 12:52
Rob Atkinson
So Rob, do.


12:52 - 12:52
Danny Vandenbroucke
You have an idea?


12:53 - 13:02
Rob Atkinson
I've got a couple of thoughts, one is that if it's during the session, it will be crashing and there will be people with competing interests being pulled to different things.


13:02 - 13:04
Rob Atkinson
And metadata is a big cost cutting.


13:05 - 13:10
Rob Atkinson
To reach a wider audience, irrelevant people, it's probably better, too.


13:11 - 13:17
Rob Atkinson
Not try to compete with the main sessions, which are bad enough, anyway, in terms of overlap.


13:18 - 13:29
Rob Atkinson
The second thing is that the people who are going to do useful work, to progress things, now, with all due respect, they're not the people in the executive planning committee, et cetera.


13:30 - 13:34
Rob Atkinson
So, I think we will get the people we need, largely.


13:34 - 13:39
Rob Atkinson
I mean, possibly, Peter, the exception here, you are you in the planning committee?


13:42 - 13:44
Peter Parslow
I don't know how much I'm contributing here.


13:44 - 13:44
Peter Parslow
But just such.


13:46 - 13:46
Peter Parslow
Yes.


13:47 - 13:48
Rob Atkinson
The.


13:48 - 13:51
Peter Parslow
Planning committee is not about doing the work, It's about trying to see.


13:53 - 13:54
Danny Vandenbroucke
What others have to do.


13:55 - 14:04
Rob Atkinson
Yeah, I guess the third thing, it was a point you made, which before, which is often the people who are sponsoring kind of have the say in terms of what the these events are.


14:05 - 14:15
Rob Atkinson
Um, and, yeah, it would be great if the sponsors, if we can find a thread with one of the key meetings sponsors, where we can align some of the workshop activities.


14:15 - 14:17
Rob Atkinson
Maybe, around some of their interests might be useful.


14:18 - 14:19
Danny Vandenbroucke
There's an.


14:19 - 14:19
Rob Atkinson
Awful lot of software.


14:19 - 14:28
Rob Atkinson
Maybe we can't bite it all off, but I would suggest reaching out to the key sponsors for this meeting and seeing whether we can align around their interests.


14:31 - 14:43
Danny Vandenbroucke
I'm, I'm sure the sponsors are, it's called Keel Connections Snow and then was it not as Canada and so on.


14:43 - 14:46
Danny Vandenbroucke
I don't remember exactly this positive, but OK, we will find out.


14:47 - 14:48
Byron Cochrane (OpenWork)
Um.


14:48 - 14:49
Danny Vandenbroucke
But I agree.


14:49 - 15:00
Danny Vandenbroucke
We feel that the risk, if if we do it some inter-connected sessions during the regular sessions, then you usually end up with the same people.


15:00 - 15:13
Danny Vandenbroucke
But at the same time, now there was a clear the mountain, also NGA asked me to be sure also to connect well enough to stack development and other developments.


15:13 - 15:21
Danny Vandenbroucke
So, they, there is also from, well, they will be not a sponsor for the Canada meeting, but at least they are quite an important member.


15:22 - 15:29
Danny Vandenbroucke
That's made clear that they really want to have ongoing work on GOD CAD, but connected to other developments as well.


15:29 - 15:34
Danny Vandenbroucke
So, I imagine they would be interested to, to push this forward as well.


15:34 - 15:34
Danny Vandenbroucke
So.


15:35 - 15:37
Rob Atkinson
Luckily, I've started working on this already.


15:37 - 15:38
Rob Atkinson
Then, the stacks up.


15:38 - 15:38
Danny Vandenbroucke
To the.


15:39 - 15:42
Rob Atkinson
Interesting, because they have this repository of extensions.


15:42 - 15:46
Rob Atkinson
So, I have this extensible mechanism, which is actually not a bad practice.


15:47 - 15:49
Rob Atkinson
The original stack approach was a monolithic approach.


15:49 - 16:05
Rob Atkinson
But what I've evolved into, I think there actually is a very useful, no, um, no set of practices about that building, allowing your community to act, to extend things.


16:06 - 16:15
Rob Atkinson
If you can do that without it becoming coherent, which I think some of the automated testing couldn't support, then I think we can get the best of both worlds.


16:15 - 16:18
Rob Atkinson
So, yeah, I think actually having some sort of focus around stack.


16:19 - 16:26
Rob Atkinson
There was also Jacqueline Carr from the N N GIS thinkers like the us.


16:26 - 16:28
Rob Atkinson
It was said, the US.


16:32 - 16:36
Rob Atkinson
I guess it's the and one of the military or intelligence, Um.


16:39 - 16:48
Rob Atkinson
She basically presented at Huntsville basically saying that I spent five years looking at metadata and decided I need to move to an ontology based solution.


16:49 - 16:49
Byron Cochrane (OpenWork)
I'd have.


16:49 - 16:51
Rob Atkinson
To raise the fact ...


16:51 - 16:52
Rob Atkinson
Suite was being kicked off of that very meeting.


16:53 - 16:55
Rob Atkinson
We've heard nothing from them whatsoever in terms of interest.


16:56 - 17:01
Rob Atkinson
So again, it would be really good if we could try to reach out and try to get some flyers.


17:02 - 17:09
Rob Atkinson
No, involved in that, because now they claim to put a massive investment into working out what needs to be done.


17:09 - 17:12
Rob Atkinson
And yet, know, if we're here will either work on it.


17:14 - 17:20
Rob Atkinson
It'd be great if there were no, putting some resources, even if it's people, know, where they are.


17:21 - 17:22
Rob Atkinson
Now, where they say they are.


17:23 - 17:24
Danny Vandenbroucke
Mm.


17:24 - 17:32
Byron Cochrane (OpenWork)
One thing that I really get out of, this would be two, get some clarity for people.


17:32 - 17:36
Byron Cochrane (OpenWork)
Some document that gives some clarity about the best.


17:36 - 17:50
Byron Cochrane (OpenWork)
The use cases around which each of these approaches to documenting and sharing and cataloging data, and when you went and how they might work together, and how you might, why you might choose one over another.


17:51 - 17:57
Byron Cochrane (OpenWork)
Think there's a lot of confusion there that people have, and that's It's getting worse instead of better.


17:57 - 18:10
Byron Cochrane (OpenWork)
So, that would be a big one out of, for me, and I think would really help with future codes prints on Search, if we had some sort of guidance of that type.


18:11 - 18:20
Rob Atkinson
Yeah, well, it could just drop, if you wanted to do something, to drop its, try it in his Markdown, into this repository, which is where we would be building the Knowledge Graph.


18:20 - 18:23
Rob Atkinson
From, So, effectively, all that material would be.


18:23 - 18:31
Rob Atkinson
Yeah, we can make sure it's press up because this is the thing which is joining, demonstrating how all the pieces join together.


18:32 - 18:33
Danny Vandenbroucke
Ok, I.


18:33 - 18:35
Rob Atkinson
Think it's a big place to do that.


18:35 - 18:35
Rob Atkinson
I think it's a great idea.


18:37 - 18:44
Rob Atkinson
I know I don't have the time or the expertise to do necessary for this or the right skillset to write that material necessarily.


18:45 - 18:45
Rob Atkinson
Matzah.


18:46 - 18:46
Rob Atkinson
I'm.


18:46 - 18:47
Danny Vandenbroucke
Happy to.


18:47 - 18:52
Rob Atkinson
Try to prioritize getting the technical components working to demonstrate how it actually joins together.


18:54 - 18:54
Byron Cochrane (OpenWork)
Yep.


18:54 - 19:07
Byron Cochrane (OpenWork)
And that's really more a job for the Medicare the way guys think, but there is aspects of it that since the cat Being able to express any of these and D CAD is definitely on our wish list.


19:07 - 19:10
Byron Cochrane (OpenWork)
That's, uh, that's a crossover for it.


19:11 - 19:12
Byron Cochrane (OpenWork)
That's the way I look at it.


19:14 - 19:27
Danny Vandenbroucke
Yeah, Regarding mobilizing people that organization that we know are working on it or have an interest we were also not very good for developed meeting to have an open goal beforehand.


19:27 - 19:33
Danny Vandenbroucke
Also because we did not three the summit and and workshops So it was to regular sessions.


19:33 - 19:40
Danny Vandenbroucke
But, and we have enough contributions already, So we did not redo this effort that I think now we need.


19:41 - 19:49
Danny Vandenbroucke
If we decide to go for it, to start, having to go out and say, OK, it will be saved a date on.


19:49 - 19:52
Danny Vandenbroucke
Contribute online or in person, Mario.


19:54 - 19:55
Danny Vandenbroucke
And that's the idea we have.


19:55 - 19:57
Danny Vandenbroucke
But also there might be good ideas of contributions.


19:57 - 20:01
Danny Vandenbroucke
So we did not really open goals over the past month.


20:01 - 20:16
Danny Vandenbroucke
So, but I think maybe if we have more time than we can also, and for work being done on the ones that are bulleted here, and that also, examples of implementations, we know a lot of things are going.


20:16 - 20:19
Danny Vandenbroucke
But we still need to motivate people to put it on GitHub.


20:20 - 20:26
Danny Vandenbroucke
As examples, so that we can refer to it or do some tests with it with other materials and so on.


20:26 - 20:27
Danny Vandenbroucke
Which coats?


20:27 - 20:39
Danny Vandenbroucke
That is being put there and Yeah, we need to push the community and to make more visible what this dome, that we know that is done in different places of the world.


20:39 - 20:43
Danny Vandenbroucke
By the way, not only neuropathy UIC in Australia and so on.


20:43 - 20:44
Danny Vandenbroucke
And so a lot of things are happening.


20:44 - 20:55
Danny Vandenbroucke
So, and that's why I will first show the other slide, because there is other topics or sessions that might be part of this kind of workshop slash summit, OK.


20:59 - 21:21
Danny Vandenbroucke
Seems, so what was explained by Rob earlier, but very, very quick, So I think we need really enough time to go more in depth and take the time to go on the different steps with examples and so on.


21:21 - 21:30
Danny Vandenbroucke
As you are being doing that, I have the feeling, and I got some feedback of some older members that it's still not very clear entirely clear for them yet.


21:30 - 21:35
Danny Vandenbroucke
Then they might need more, some more time to be able to ask questions.


21:35 - 21:44
Danny Vandenbroucke
And, and that you can do the same thing, but they take the time necessary to really explain it well, We're very.


21:44 - 21:45
Rob Atkinson
Very happy today to.


21:45 - 21:45
Danny Vandenbroucke
Prepare A workshop.


21:46 - 21:47
Danny Vandenbroucke
Yeah, I had a.


21:47 - 21:48
Rob Atkinson
Workshop for.


21:48 - 21:49
Danny Vandenbroucke
Pocket.


21:49 - 21:49
Danny Vandenbroucke
Yeah.


21:50 - 21:54
Danny Vandenbroucke
So I see this little different from the ID of the code sprints.


21:54 - 22:01
Danny Vandenbroucke
We will discuss that a little bit later, and then other elements that I hear, a lot of interest on that.


22:01 - 22:06
Danny Vandenbroucke
And I know what you see is also working on it in the context of these building block approach, and so on.


22:06 - 22:08
Danny Vandenbroucke
These are licensing, and it brought us.


22:08 - 22:13
Danny Vandenbroucke
I think, uh, I don't see exactly who is there now.


22:14 - 22:19
Danny Vandenbroucke
I think there is someone who you go to another person from OTC, working on this online, though.


22:21 - 22:22
Danny Vandenbroucke
Or did I see wrongly?


22:24 - 22:26
Rob Atkinson
Sorry, on provenance, oh.


22:26 - 22:27
Danny Vandenbroucke
Yeah, yeah.


22:27 - 22:30
Danny Vandenbroucke
Licensing improvident, well, one of the project I'm involved in their Alejandro.


22:32 - 22:39
Alejandro Villar (OGC)
Yeah, I'm not, Yeah, I don't have the best of connection.


22:39 - 22:41
Alejandro Villar (OGC)
So I missed a couple of keywords.


22:41 - 22:43
Alejandro Villar (OGC)
It's, It's me, Daddy, I.


22:44 - 22:44
Danny Vandenbroucke
Politics.


22:44 - 22:52
Danny Vandenbroucke
I thought I saw a glimpse of you entering the room, but I was not sure because I have the slides in front of me.


22:52 - 22:59
Danny Vandenbroucke
But I think we started discussions in, other, in also European projects on how to deal with that, the more standardized way.


22:59 - 23:05
Danny Vandenbroucke
And so on and it's part for me of the discussion we had also in Delft in some sessions.


23:05 - 23:12
Danny Vandenbroucke
But There is a more well there's more and more interest in these aspects and for me.


23:12 - 23:21
Danny Vandenbroucke
That could be also part of this workshop to have a session or discussion at least a good discussion on this topic.


23:21 - 23:24
Danny Vandenbroucke
But OK it's just topics that popped up in my mind.


23:24 - 23:27
Danny Vandenbroucke
But it's open for discussion and we still have some time.


23:28 - 23:39
Danny Vandenbroucke
That as we know, if we want to do this workshop slash summit then we need to fix the date as soon as possible and to have confirmation that we can do it.


23:39 - 23:45
Danny Vandenbroucke
And then start the open cold in the weekend this week but maybe a little bit broader even.


23:46 - 23:54
Danny Vandenbroucke
So, Yeah, that's And then start to pan out and to shape the agenda.


23:54 - 23:56
Danny Vandenbroucke
That will attract quite some.


23:56 - 23:57
Danny Vandenbroucke
Some people, I think.


23:58 - 23:58
Danny Vandenbroucke
But, OK.


23:59 - 24:08
Danny Vandenbroucke
We can still make final decisions, but maybe there are some questions or suggestions What is already set so far?


24:08 - 24:09
Danny Vandenbroucke
So I will go back to this one.


24:11 - 24:12
Danny Vandenbroucke
Yeah.


24:16 - 24:22
Danny Vandenbroucke
Anyone wants to comment on this or other suggestions on the timing and so on?


24:23 - 24:34
Rob Atkinson
Um, just throw a couple of threads pulled together, one is that we already have a provenance schema JSON schema based on the bound to the proper vocabulary.


24:34 - 24:47
Rob Atkinson
So it's actually trivial I can basically link in that as a decal prov profile, which Geo Decaf could could then specialize it to use a day gio prov.


24:47 - 24:57
Rob Atkinson
So I have been thinking about what would go in a geospatial profile of provenance as in the types of activities that happen in facial processing.


24:58 - 25:07
Rob Atkinson
So we are doing some work with the persistent open science, persistent demonstrator work and a couple of other connections and Alejandro has been working with the thing.


25:07 - 25:10
Rob Atkinson
It's called the Common Work for a Language, which has a mapping to provenance.


25:10 - 25:19
Rob Atkinson
So we're definitely really, really interested in, in this spatial temporal profiling of, of provenance in terms of what sorts of things happen.


25:20 - 25:29
Rob Atkinson
So, yeah, we can we can definitely get mock something up whenever, you know if people are ready for that already.


25:29 - 25:33
Rob Atkinson
There's already enough detail that I didn't want to keep adding more stuff and scaring the horses, but I.


25:34 - 25:34
Danny Vandenbroucke
Don't know exactly.


25:35 - 25:37
Danny Vandenbroucke
The other.


25:37 - 25:57
Rob Atkinson
Thing I did speak to cities from Missouri, who seemed quite interesting, and you say I'm very interested in in Singapore, where we were discussing DCH GOD catch about potentially, particularly the introduction of provenance into is the estuary metadata delivering So would be very.


25:57 - 25:59
Rob Atkinson
Very good to see if we could.


26:01 - 26:03
Rob Atkinson
I get the free on board to look at.


26:03 - 26:09
Rob Atkinson
For example, I would use the API records supporting our provenance trace and the ...


26:10 - 26:14
Rob Atkinson
Mapping, because effectively, they could potentially get that for free.


26:15 - 26:19
Rob Atkinson
With JSON LD layer, mm.


26:20 - 26:23
Byron Cochrane (OpenWork)
Grants might have some excellent answer.


26:23 - 26:33
Byron Cochrane (OpenWork)
Canada's sponsored, perhaps headquarters answering might have some influence over, or that too, sponsoring the event might be a Darian.


26:34 - 26:35
Byron Cochrane (OpenWork)
Getting support for this.


26:38 - 26:44
Danny Vandenbroucke
And, Alejandro, because you are online, your presentation into ...


26:44 - 26:46
Danny Vandenbroucke
Meeting was very useful.


26:46 - 26:59
Danny Vandenbroucke
But, at the end of the discussion, we, we realized we have all the partners that we need to better understand and to have also some time to discuss this in more detail, because it was a short presentation on the provenance and the licensing.


26:59 - 27:11
Danny Vandenbroucke
And that is, of course, also some work done in the form of a report that, I heard also, from other, similar projects, European projects, that they want to look into these topics.


27:11 - 27:27
Danny Vandenbroucke
So, it could also attract, because the summit slash workshop is not a suite, where there is really the technical work itself, but rather also explaining with examples, and some demos, and so on to what we speak about.


27:27 - 27:28
Danny Vandenbroucke
And that.


27:28 - 27:37
Danny Vandenbroucke
Also, people not very in the building block approach, yet, but also in these topics that they can really understand.


27:37 - 27:43
Danny Vandenbroucke
Because some people could not really follow the in-depth discussion that we had in the ...


27:43 - 27:49
Danny Vandenbroucke
Meeting, but it's, they are, well, they are asking for, for such an initiative.


27:49 - 27:52
Danny Vandenbroucke
So it would be good to be able to offer that.


27:53 - 27:56
Danny Vandenbroucke
For some of them, Of course, online, but that would be great.


27:57 - 28:02
Danny Vandenbroucke
Two, but because the summit slash workshop would be open up, that's, that's clear.


28:02 - 28:09
Danny Vandenbroucke
It's an open initiative for any member, but you can also invite other.


28:09 - 28:10
Byron Cochrane (OpenWork)
Interested.


28:10 - 28:10
Danny Vandenbroucke
Parties.


28:10 - 28:12
Danny Vandenbroucke
So that's how I understand that, OK.


28:13 - 28:15
Byron Cochrane (OpenWork)
Yeah, that can be really useful for a couple of aspects.


28:15 - 28:20
Byron Cochrane (OpenWork)
Like the 1 on 5 dash for work at the one That brings.


28:22 - 28:26
Byron Cochrane (OpenWork)
Isn't a that, that's a Canadian, is doing most of the grant work on that.


28:27 - 28:38
Byron Cochrane (OpenWork)
I would also be interesting to bring in, like, some of the Indigenous data sovereignty stuff, but just pretty big, And in Canada, local context.


28:38 - 28:39
Danny Vandenbroucke
Time-stamps.


28:40 - 28:43
Byron Cochrane (OpenWork)
That ties very much into provenance and licensing.


28:43 - 28:46
Byron Cochrane (OpenWork)
It's a little different view on that.


28:47 - 28:50
Byron Cochrane (OpenWork)
Yeah, that can really pull it together, nicely.


28:53 - 28:57
Danny Vandenbroucke
Ok, yes, was to some.


28:57 - 28:59
Rob Atkinson
Myths such as William.


28:59 - 29:01
Peter Parslow
Yeah.


29:01 - 29:02
Danny Vandenbroucke
Ok, sorry, I can't.


29:02 - 29:02
Peter Parslow
See.


29:03 - 29:04
Danny Vandenbroucke
What I.


29:04 - 29:04
Peter Parslow
Thought was.


29:06 - 29:12
Peter Parslow
There's a lot of ideas, and some of them are quite technical, and perhaps we can.


29:14 - 29:23
Peter Parslow
And Montreal is showcase some of the ideas that could be further investigated maturing the coach sprint, which is a translator.


29:24 - 29:24
Byron Cochrane (OpenWork)
I'm.


29:24 - 29:36
Peter Parslow
Sorry, July, the fiscal bits in London, because there's some type, Or you won't get very far into any one of these during a half day workshop.


29:36 - 29:39
Peter Parslow
Because it sounds like it's a collection of presentations, about pieces of work, Yeah.


29:42 - 29:44
Peter Parslow
Relates to the, correct, yeah.


29:44 - 29:49
Peter Parslow
So, if we're looking at trying to help people understand the complex picture of metadata.


29:49 - 29:52
Peter Parslow
At the moment, I think we're going to achieve that.


29:52 - 29:57
Peter Parslow
Would just be so complex as lots of moving parts, and we don't really know what the way forward is at this stage.


29:58 - 30:00
Peter Parslow
Some of those variety of use.


30:01 - 30:14
Peter Parslow
But with the census, this workshop is a bit of a I will talk about your program of work, but a collection of events over the course of the year, which, hopefully will shape what we know what agency thinks the future.


30:15 - 30:26
Peter Parslow
Metadata is, like, So, that follows on reserve accounts from central line numbers thing in November or December, the guidance for talking about the workshop or something.


30:27 - 30:31
Peter Parslow
Maybe between the three, that's sort of what story, Arc of events.


30:31 - 30:32
Peter Parslow
Right?


30:33 - 30:37
Peter Parslow
We can get to that point by the end of the year, where we've got a much clearer picture of what.


30:38 - 30:38
Peter Parslow
Yeah.


30:38 - 30:39
Danny Vandenbroucke
What.


30:39 - 30:41
Peter Parslow
Would you see six the future might be?


30:41 - 30:45
Peter Parslow
Yeah, We very well come out saying we think it will the ...


30:45 - 30:50
Peter Parslow
Building, block based JSON encoded thing.


30:51 - 30:56
Peter Parslow
What we probably were possibly, right, but there was this point, we're saying there's a lot of moving parts.


30:56 - 31:00
Peter Parslow
Some of them will have to fool the side, and the other one, so definitely make it through.


31:00 - 31:03
Peter Parslow
But we probably don't know non trivial, which ones are which yet.


31:06 - 31:06
Danny Vandenbroucke
Millimeter, yeah.


31:07 - 31:07
Danny Vandenbroucke
No.


31:08 - 31:11
Danny Vandenbroucke
I agree with you, with your comment one.


31:11 - 31:17
Danny Vandenbroucke
It's maybe, too, too many topics that we have now on the list, so we should maybe be more restrictive.


31:18 - 31:32
Danny Vandenbroucke
But, then, especially in my eyes, as you say, it's more to explain to the broader community that is interested, the metadata, but not necessarily the colder slits a, or those that really do implementations.


31:32 - 31:37
Danny Vandenbroucke
Or can help to work on a new version of ..., etcetera, etcetera.


31:39 - 31:40
Danny Vandenbroucke
For other people, there is.


31:40 - 31:53
Danny Vandenbroucke
There is this huge demand, but there is also, the de facto the situation that some people are indeed the sole survivor, and set a little bit lost, and it's more to give to the overall picture.


31:53 - 32:03
Danny Vandenbroucke
And to make the connections, that's already showcase or demonstrate certain things, and how do it, the whole process or the approach is working.


32:03 - 32:09
Danny Vandenbroucke
If that's, if we can achieve that with this summit slash workshop, that would be great.


32:09 - 32:16
Danny Vandenbroucke
It's also more people, I think, and also, I see it more Rod Rather as a, as this knowledge.


32:17 - 32:25
Danny Vandenbroucke
And Skills Transfer Event, then, really solving shorts and issues, or doing hands-on.


32:25 - 32:27
Danny Vandenbroucke
And for that is more to code sprint.


32:27 - 32:27
Byron Cochrane (OpenWork)
Where we.


32:27 - 32:41
Danny Vandenbroucke
Expect the technical people from the members to do something, and to focus more on a particular issue, or challenge, or problem, or a few of them during a few days.


32:41 - 32:43
Danny Vandenbroucke
Because there you have more time into play around?


32:44 - 32:44
Danny Vandenbroucke
Yup.


32:45 - 32:57
Byron Cochrane (OpenWork)
I see it as critical before the Sprint, too, because it kind of concept some framework and, and guidance around what's the most part, and thanks to work on, and the Codes grant.


32:57 - 33:02
Byron Cochrane (OpenWork)
What are the problems to really be solved instead of starting from too much from scratch.


33:02 - 33:03
Peter Parslow
And.


33:04 - 33:07
Byron Cochrane (OpenWork)
Creating another competing, standard or solution?


33:08 - 33:13
Rob Atkinson
If we are going to do it on a Friday, then probably a summit is the wrong way to describe it, because the people.


33:13 - 33:13
Danny Vandenbroucke
Who want to take the.


33:13 - 33:17
Rob Atkinson
Business direction, or the people who will be in the planning our, a lot of those people.


33:17 - 33:30
Rob Atkinson
Whereas I think what we do need to do is we do need to establish the technical side of play to people so people realize what a code sprint, what problems it might need to solve, and they can help designing the codes fringe.


33:31 - 33:40
Rob Atkinson
So I think potentially it so we could treated more as a technical side of play I didn't know to try and people around what's happening in the IGC An ISO spice.


33:42 - 33:51
Rob Atkinson
And then, proposing a series of activities, which we then go through into, We're co designing the codes for it.


33:53 - 33:55
Rob Atkinson
But we'll inform you what the state of play is, first.


33:56 - 33:56
Danny Vandenbroucke
Mm.


33:56 - 33:57
Danny Vandenbroucke
So.


33:57 - 34:01
Rob Atkinson
The second thing is it that I mentioned we could run a workshop on how to on the underlying building block mechanisms?


34:02 - 34:06
Rob Atkinson
If we don't do the codes for what we need to do is offer that as a workshop.


34:06 - 34:06
Rob Atkinson
Upfront.


34:06 - 34:10
Rob Atkinson
For people who wish to use that in the code sprint.


34:10 - 34:21
Rob Atkinson
You can preload the code sprint with a workshop on, on the, I'm the, the testing and validation, though, the test driven, approach, specification development.


34:23 - 34:25
Rob Atkinson
Building blocks represents more than anything else.


34:27 - 34:31
Rob Atkinson
So, yeah, we could definitely defer that and run that at the side of the code sprint.


34:31 - 34:32
Danny Vandenbroucke
Hmm, hmm, hmm, OK.


34:32 - 34:33
Danny Vandenbroucke
If we put.


34:33 - 34:36
Byron Cochrane (OpenWork)
On the Friday as a workshop, that feels to me.


34:36 - 34:42
Byron Cochrane (OpenWork)
Like, we still wanted to have, like the regular meeting to Medicare de cat.


34:42 - 34:46
Byron Cochrane (OpenWork)
And hopefully records, or whatever, as well as kind of the.


34:48 - 34:58
Byron Cochrane (OpenWork)
To build up for more, more of a workshop type format, would be the way I wouldn't do it entirely and step up.


34:58 - 35:02
Byron Cochrane (OpenWork)
And the way it works out at a lot of conferences I've been to in the past, not so much.


35:04 - 35:06
Byron Cochrane (OpenWork)
Having workshops like this.


35:08 - 35:16
Byron Cochrane (OpenWork)
Scale, certainly, lab presentations on somebody's topics on a Friday, they get the other end, try that out some of the issues.


35:16 - 35:18
Byron Cochrane (OpenWork)
And that's how I could say that's really working.


35:20 - 35:24
Rob Atkinson
So we need to have an advert for it or the agenda of each of those things you mentioned during the way.


35:25 - 35:26
Byron Cochrane (OpenWork)
Yeah.


35:26 - 35:26
Byron Cochrane (OpenWork)
All right.


35:30 - 35:39
Danny Vandenbroucke
Ok, I think on the principle, we agree on the principle of having something during L'Oreal, and so on them.


35:39 - 35:46
Danny Vandenbroucke
The format with the naming, we still have to check, and the exact timing is it's half days it a little bit more.


35:46 - 35:56
Danny Vandenbroucke
Depending on availability and other elements, we need us to cross-check wave probably via Scott, I guess, with the sponsors.


35:56 - 35:59
Danny Vandenbroucke
So they will support or not what's possible there.


36:00 - 36:09
Danny Vandenbroucke
And then I think we once we have agreed on the principle and we fix something on this Friday, that's the best way to go then.


36:09 - 36:25
Danny Vandenbroucke
Of course, we still have a little bit more time on the on the agenda and the exec shaping whether it's really more talks and presentations but in my opinion, also maybe some demonstrations example it's on, would be great.


36:25 - 36:32
Danny Vandenbroucke
But the target public would be, for me, still not coats type of people or the programmers.


36:32 - 36:35
Danny Vandenbroucke
But rather, people that are dealing with meta data.


36:35 - 36:44
Danny Vandenbroucke
But want to know exact stats as of affairs and clarify things, how it could work and so on and how the different dots are linked, that we can clarify the better.


36:44 - 36:53
Danny Vandenbroucke
We still have some time to do it, so we can also partially start communicating offline with the whole ...


36:53 - 37:01
Danny Vandenbroucke
And also involve for this one, the Duke Community, it's not one on ones, overlapping, of course, but not one-on-one.


37:03 - 37:08
Danny Vandenbroucke
Is that the kind of conclusion of this discussion for the time being?


37:08 - 37:11
Danny Vandenbroucke
Because then I would rather go, because we still have.


37:12 - 37:12
Byron Cochrane (OpenWork)
15.


37:12 - 37:17
Danny Vandenbroucke
Minutes left to the next topic, which would not take too much time, but still the.


37:17 - 37:17
Byron Cochrane (OpenWork)
Rest.


37:19 - 37:20
Byron Cochrane (OpenWork)
I'll just add one thing to that.


37:20 - 37:29
Byron Cochrane (OpenWork)
I think I don't want to go with as a placeholder name, at least, Peter suggestion, the future of metadata Yep, and put a label on it.


37:29 - 37:30
Danny Vandenbroucke
Ok.


37:30 - 37:32
Danny Vandenbroucke
No, that's, that's great.


37:32 - 37:34
Danny Vandenbroucke
Sounds sounds very attractive.


37:35 - 37:35
Byron Cochrane (OpenWork)
Thank you.


37:37 - 37:39
Danny Vandenbroucke
Everything will be solved.


37:41 - 37:44
Danny Vandenbroucke
Yeah, yeah, OK, no, that's great.


37:45 - 37:49
Danny Vandenbroucke
By the way, because I forgot to put you on the agenda, because it's not, we are in this week here.


37:49 - 37:57
Danny Vandenbroucke
But there is also a call for confirmation or new co-chairs for the Duke.


37:57 - 37:59
Danny Vandenbroucke
The myth That catalog, we.


38:00 - 38:00
Byron Cochrane (OpenWork)
Said.


38:00 - 38:04
Danny Vandenbroucke
Ok, we will pick this up the offline, not in this meeting.


38:05 - 38:07
Danny Vandenbroucke
Ok, this is yeah.


38:07 - 38:12
Danny Vandenbroucke
And then we heard about the Cold sprinting July also, Peter referred to it.


38:13 - 38:19
Danny Vandenbroucke
So we found out, was a little bit strange because we were discussing the idea of code sprint in autumn.


38:19 - 38:19
Danny Vandenbroucke
Anyway.


38:19 - 38:26
Danny Vandenbroucke
But then there is a more January called sprint in which the risks apart on metadata, that's what we understood.


38:29 - 38:31
Danny Vandenbroucke
Ok, we need to be clear on that.


38:31 - 38:38
Danny Vandenbroucke
Unfortunately, I will not be able to go to London, although it's very close, but I've other commitments at that time, I'm somewhere else, I think.


38:39 - 38:46
Danny Vandenbroucke
So I want to know, I think, Byron, you, because I didn't find the mail from GABA.


38:47 - 38:48
Byron Cochrane (OpenWork)
I tried to know.


38:48 - 38:49
Danny Vandenbroucke
Something.


38:50 - 38:56
Byron Cochrane (OpenWork)
He contacted him directly to see if he had any more information about it, and they didn't have a whole lot of data.


38:57 - 38:58
Byron Cochrane (OpenWork)
It's not certain yet.


38:58 - 39:01
Byron Cochrane (OpenWork)
They're still working with the potential sponsors.


39:01 - 39:07
Byron Cochrane (OpenWork)
Have something happen, and it's not really directly about metadata, from what it says, that they're there.


39:07 - 39:17
Byron Cochrane (OpenWork)
But the potential sponsors are very interested in data quality, and metadata issues related to that.


39:17 - 39:27
Byron Cochrane (OpenWork)
So, I'm kind of in the 1, 5, 7 area, encoding it in, yes, sir, actually dumped on bears.


39:29 - 39:29
Byron Cochrane (OpenWork)
That's kind of.


39:29 - 39:37
Danny Vandenbroucke
What was someone in 10 that are intended to go there, or from the people around the table.


39:39 - 39:43
Byron Cochrane (OpenWork)
Well, looking at getting surface, I'd have to be a sponsor to travel.


39:43 - 39:46
Byron Cochrane (OpenWork)
Although you hinted that there may be if they can get in.


39:46 - 39:47
Byron Cochrane (OpenWork)
But no promises.


39:49 - 39:50
[speaker unknown]
Yeah.


39:52 - 39:55
Danny Vandenbroucke
Clash with another other event so I can't go there.


39:56 - 39:56
Danny Vandenbroucke
But, OK.


39:56 - 40:07
Danny Vandenbroucke
Let's inform each other so that we and then try to find out more on the details, what will be relevant things be done, their own meta data that would be interesting to know.


40:07 - 40:15
Danny Vandenbroucke
And also, I guess, discourage sprint will be communicate to the whole odissi community anyway.


40:15 - 40:20
Danny Vandenbroucke
So I guess oldest weekend week members will be formed about it.


40:20 - 40:27
Danny Vandenbroucke
So that at least the members of the weekend to switch know that something on metadata will happen also in this in this code sprint.


40:29 - 40:30
Danny Vandenbroucke
I think that's most important.


40:30 - 40:37
Danny Vandenbroucke
I think for the time being, we can't do much more unless there are ideas or questions on this.


40:40 - 40:40
Danny Vandenbroucke
No.


40:42 - 40:45
Danny Vandenbroucke
Ok, then the Cold Sprint in Autumn.


40:46 - 40:50
Danny Vandenbroucke
Not too much changed as compared to the previous discussion sweethearts.


40:50 - 40:53
Danny Vandenbroucke
But we in the meantime, of course have the confirmation on.


40:53 - 40:58
Danny Vandenbroucke
One will be the ultimate OTC meeting and then it is.


40:58 - 41:04
Danny Vandenbroucke
Yeah, it's a little bit more complicated now because the O P C meeting in ...


41:04 - 41:06
Danny Vandenbroucke
Is the first week of November.


41:07 - 41:10
Danny Vandenbroucke
Does that change but it wasn't arnstein ...


41:10 - 41:11
Danny Vandenbroucke
Will not change anymore.


41:12 - 41:16
Danny Vandenbroucke
And then we know the ISO TC 2 11 meeting is the week after Sydney.


41:18 - 41:24
Danny Vandenbroucke
So we set the idea of the cold spring would be to do it before or after showed, before he is already excluded because then we can actually do.


41:24 - 41:25
Danny Vandenbroucke
You see meetings?


41:25 - 41:27
Danny Vandenbroucke
That's not the idea.


41:27 - 41:28
Danny Vandenbroucke
Of course.


41:28 - 41:32
Danny Vandenbroucke
And unless we change the place, Of course.


41:32 - 41:35
Danny Vandenbroucke
And to do it, ensure that that will be full week as well.


41:35 - 41:42
Danny Vandenbroucke
So that's impossible like, I guess, so the only way that is left is the week after ISO TC 2 11.


41:43 - 41:45
Danny Vandenbroucke
So, we have to confirm.


41:45 - 41:46
Danny Vandenbroucke
I think the idea was good.


41:46 - 41:51
Danny Vandenbroucke
We did not fill in any of the next bullets.


41:51 - 41:53
Danny Vandenbroucke
We had some ideas, but we don't know.


41:53 - 41:53
Danny Vandenbroucke
Yet.


41:53 - 42:06
Danny Vandenbroucke
Then, indeed, usually in a cold sprint, if I understood very well, I did not attend the cold spring gets so is that you, indeed define at the beginning of the gold sprint exactly the type of tests and things you want to do, but it's not bad that already.


42:06 - 42:19
Danny Vandenbroucke
In Montreal, we have more clear ID on what things we want really to focus on in 2 to 3 days, if I understood why these 2 to 3 days of the Cold Sprint in autumn.


42:21 - 42:26
Danny Vandenbroucke
Yeah, and then again, is the discussion on how remote involvement could work or not work?


42:27 - 42:29
Danny Vandenbroucke
And what our experience from other Cold Springs?


42:29 - 42:32
Danny Vandenbroucke
I personally did not discuss with anyone that organized one.


42:32 - 42:40
Danny Vandenbroucke
So Yeah, that's not sure if there are some ideas on the timing.


42:41 - 42:47
Danny Vandenbroucke
If you want to confirm because then it's, I think it's better to start discussions with Gabi and Scott than others.


42:49 - 42:55
Danny Vandenbroucke
That need to know about and look, while looking for sponsors is also a job.


42:55 - 43:01
Danny Vandenbroucke
I guess if I'm not wrong, every code sprint is sponsored by XYZ.


43:02 - 43:06
Rob Atkinson
Candidate here would be or an Australian urban resource information network.


43:06 - 43:15
Rob Atkinson
They have ambitions to develop re-usable analytics tools in the cloud, and in the digital twin environment.


43:15 - 43:16
Rob Atkinson
And there's.


43:16 - 43:16
Danny Vandenbroucke
No way you can.


43:16 - 43:21
Rob Atkinson
Do that without describing aspects of the datasets that those models will work with.


43:22 - 43:30
Rob Atkinson
Um, so, I think there's a very good, strong chance that there are definitely interest in semantic interoperability.


43:31 - 43:41
Rob Atkinson
So, I think there's a very good, strong chance we might be able to get orange or provide resources and, and, test case, or use cases.


43:41 - 43:41
Rob Atkinson
Or.


43:41 - 43:43
Danny Vandenbroucke
Yep, OK.


43:44 - 43:45
Danny Vandenbroucke
That sounds great.


43:47 - 43:47
Danny Vandenbroucke
Ah!


43:47 - 43:50
Danny Vandenbroucke
So, I didn't know what others are saying.


43:50 - 43:53
Danny Vandenbroucke
Of course, For some people, it will be difficult to go.


43:53 - 43:53
Danny Vandenbroucke
There.


43:53 - 44:06
Danny Vandenbroucke
Some people that are in ISO we'll be there like, I think, bowl Yeltsin I don't I don't know, Peter, is he usually attending ISO meetings I'm not sure.


44:07 - 44:13
Peter Parslow
The most regular attenders would hope the tree and open right for him to be gentle.


44:14 - 44:16
Danny Vandenbroucke
I guess you will also be there in the ISO.


44:17 - 44:19
Peter Parslow
I'd put my flights in the expectation.


44:19 - 44:20
Peter Parslow
I'm starting on a bit longer.


44:21 - 44:21
Peter Parslow
Exactly.


44:21 - 44:23
Peter Parslow
Those following weeks.


44:23 - 44:25
Danny Vandenbroucke
Are.


44:25 - 44:30
Peter Parslow
Happier, fits in weeks, and then I'll discuss, resource.


44:30 - 44:44
Danny Vandenbroucke
I don't know the IG community enough but I think some of the ISO community might attend, and of course, the Australian OTC members, New Zealand is, well, it's not easy, but it's closer for them.


44:45 - 44:45
Byron Cochrane (OpenWork)
Yeah.


44:46 - 44:46
Danny Vandenbroucke
That's.


44:46 - 44:56
Byron Cochrane (OpenWork)
Something pretty balt members and necessary, and an Australian, particularly Australia, like, ever, Place.


44:56 - 45:04
Byron Cochrane (OpenWork)
And and Ivanna has been doing, leading data quality stuff and Nick Carr.


45:06 - 45:10
Byron Cochrane (OpenWork)
That's all very deeply involved in the ISO TC 2 11.


45:12 - 45:17
Danny Vandenbroucke
So, is the conclusion then that we, in any case, want to do something there?


45:17 - 45:30
Danny Vandenbroucke
Because I think it's really there, then you need confirmation for people that want to travel, OK, then we can still find out how remote involvement can work or can't work.


45:30 - 45:30
Danny Vandenbroucke
I don't know.


45:31 - 45:32
Byron Cochrane (OpenWork)
Yeah, but.


45:32 - 45:48
Danny Vandenbroucke
Then we have something, and then we have a date and, and then people know and I will try also to maybe go there because, in principle, I'm also or mirror, well, the chair of the Mirror committee of ISO TC 2 11 Belgium.


45:48 - 45:50
Danny Vandenbroucke
But it's a long time ago.


45:50 - 45:59
Danny Vandenbroucke
I went to the meeting so that I might also take one colleague there, so that it's more technical person, that can contribute to some coding.


46:01 - 46:01
Danny Vandenbroucke
Yeah.


46:01 - 46:10
Danny Vandenbroucke
Also, because if I understood, well, there is some other events in the same periods, but that was the first week of November, no.


46:11 - 46:15
Byron Cochrane (OpenWork)
For the same time, as I won't be and soul for the J say that.


46:15 - 46:15
Byron Cochrane (OpenWork)
Or even.


46:15 - 46:16
Danny Vandenbroucke
Ok.


46:16 - 46:23
Byron Cochrane (OpenWork)
Only because it's the same way because that is the same week as the O S J Oceana.


46:23 - 46:24
Byron Cochrane (OpenWork)
And Hobart House.


46:25 - 46:26
Danny Vandenbroucke
Ok?


46:26 - 46:27
Danny Vandenbroucke
That's original.


46:27 - 46:28
Byron Cochrane (OpenWork)
Find out.


46:28 - 46:30
Danny Vandenbroucke
Internationally, it's not the Internet.


46:31 - 46:34
Danny Vandenbroucke
Ok, OK, OK, OK, Yeah.


46:34 - 46:35
Danny Vandenbroucke
Yeah.


46:35 - 46:35
Danny Vandenbroucke
Ok.


46:35 - 46:53
Danny Vandenbroucke
We Have to cross check is that the I don't see any reactions, or hands or other things, but if some people want to react on this, because otherwise I would not wait too long because the more we ate than well, agenda gets filled.


46:53 - 47:01
Danny Vandenbroucke
And people won't be able to are ready to book for ISO or four or GC Meeting because probably I will go to ...


47:01 - 47:05
Danny Vandenbroucke
Meeting first and then go from sold to Sydney, instead of going over.


47:05 - 47:06
Danny Vandenbroucke
And for it, I don't know yet.


47:07 - 47:11
Danny Vandenbroucke
And I don't know, maybe older people have some similar ideas.


47:11 - 47:11
Danny Vandenbroucke
I don't know.


47:11 - 47:12
Danny Vandenbroucke
I'm not sure.


47:13 - 47:13
Byron Cochrane (OpenWork)
Yeah.


47:15 - 47:24
Byron Cochrane (OpenWork)
Gobi offered to support the online version, initially set this up, just being online code sprint, with a juice, A support ticket support that.


47:24 - 47:29
Byron Cochrane (OpenWork)
They didn't burn, promising to support any in person type stuff.


47:29 - 47:37
Byron Cochrane (OpenWork)
But if we get there in person stuff, through other means, and that's, and they're happy to support that, Batman, they weren't.


47:37 - 47:38
Danny Vandenbroucke
Properly.


47:40 - 47:45
Danny Vandenbroucke
Ok, I thought someone wanted to say something.


47:46 - 47:49
Peter Parslow
Peter, guy knows the curve, so yeah, sorry.


47:50 - 47:51
Peter Parslow
Keep that, we do this.


47:51 - 47:58
Peter Parslow
Some point during the week, beginning the i-tunes, I guess there's going to be have a physical component, so that's going to depend on having somewhere to have fun.


47:58 - 48:00
Byron Cochrane (OpenWork)
Ok, yeah.


48:00 - 48:05
Peter Parslow
I'm not too far away because I am sent into the weekend to get inside of Australia aren't.


48:07 - 48:08
Rob Atkinson
Involved.


48:08 - 48:13
Rob Atkinson
We could certainly get you need New South Wales to provide facilities.


48:14 - 48:25
Peter Parslow
Central the date reasonably soon, because because we've got a stupid traveling ..., I'm, sorry, if we let this is happening like an extra few days in Australia.


48:25 - 48:26
Peter Parslow
You.


48:26 - 48:27
Danny Vandenbroucke
Know, looking back.


48:29 - 48:33
Peter Parslow
Prior to that.


48:33 - 48:34
Danny Vandenbroucke
But.


48:34 - 48:35
Peter Parslow
Those are those periods.


48:37 - 48:42
Rob Atkinson
Were the chairs like to send me a form of requests that I can then pass on to Lauren for consideration.


48:43 - 48:43
Byron Cochrane (OpenWork)
Sure.


48:44 - 48:48
Rob Atkinson
Just say, Look, we're we're, we're planning to run a coach trigger and metadata.


48:48 - 48:52
Rob Atkinson
Can talk to the ISO, or we're looking for the engagement.


48:55 - 48:58
Rob Atkinson
With the, the local community.


48:58 - 49:03
Rob Atkinson
Well, and yeah, have your Fries App and that I can pass that on to Pascale ...


49:03 - 49:05
Rob Atkinson
Who's the Director, Oren.


49:06 - 49:09
Rob Atkinson
And uh I'd ask if he's willing to support it.


49:10 - 49:12
Byron Cochrane (OpenWork)
Yep, yep, Allison can use.


49:13 - 49:18
Byron Cochrane (OpenWork)
Can you, do you have a knowledge of some hot button issues that we might include in that to kind of say.


49:19 - 49:21
Byron Cochrane (OpenWork)
And we're looking at covering these topics?


49:23 - 49:24
Rob Atkinson
Well, I think, I think, certainly, you can look at.


49:27 - 49:35
Rob Atkinson
Aspects of semantic interoperability, no, ..., obviously, is, is focused on semantic interoperability because we know that's a hot button.


49:35 - 49:38
Rob Atkinson
I can touch faith.


49:38 - 49:44
Rob Atkinson
I can add, add, a discussion around the open science persistent demonstrated in the fact that we're using Gmail.


49:44 - 49:48
Rob Atkinson
We're planning to use GOD Captain, a number of activities related.


49:49 - 49:58
Rob Atkinson
But I think it would be perfectly fine to, to canvas hot topics that you have, that you would like us to focus on.


49:58 - 49:58
Rob Atkinson
I think that's a.


49:59 - 49:59
Danny Vandenbroucke
Mm.


49:59 - 50:10
Rob Atkinson
I think it would be good to, just to know that you're willing, so rather than having a third hand through me, you specifically go there and ask for the support and requirements.


50:12 - 50:12
Byron Cochrane (OpenWork)
Ok.


50:14 - 50:15
Danny Vandenbroucke
Ok, I'll.


50:15 - 50:18
Byron Cochrane (OpenWork)
Network on that a little too, Souchong.


50:19 - 50:19
Danny Vandenbroucke
Great.


50:20 - 50:27
Danny Vandenbroucke
Um, that being said because it's almost 12 and I also have to leave soon.


50:28 - 50:34
Danny Vandenbroucke
Is just maybe more as information you hurt or those that followed.


50:35 - 50:46
Danny Vandenbroucke
The weekend this week during Delft Online or in Person heard the story about the people working on adjudicate the P and ...


50:46 - 50:50
Danny Vandenbroucke
A P so it's more a European profile for portal.


50:50 - 50:52
Danny Vandenbroucke
So that was already good.


50:52 - 51:08
Danny Vandenbroucke
Of course, there is a lot of things ongoing related, also, to more legal initiatives at the European level, including high value datasets and stuff, that, OK, they are doing things.


51:08 - 51:17
Danny Vandenbroucke
So the idea is to have more dedicated, full up meeting, to be closer, and know what they are doing, and also how they can contribute in this week.


51:18 - 51:23
Danny Vandenbroucke
Because they are doing things, and we'll have ready certain things up before our meeting him, Oreo.


51:24 - 51:29
Danny Vandenbroucke
They are currently running different public events that were already to Ally workshops.


51:29 - 51:32
Danny Vandenbroucke
Maybe some of you have heard about that and followed it.


51:32 - 51:37
Danny Vandenbroucke
But there is a direct workshop, the 23rd of April.


51:37 - 51:39
Danny Vandenbroucke
It's the link is here.


51:40 - 51:52
Danny Vandenbroucke
But, maybe you received directly to the link show, it might be interesting for you, and currently, we will do a meeting in Europe with myself.


51:52 - 52:00
Danny Vandenbroucke
And my colleague, and then we will have Digital Flanders, one of the members of G C that is heavily involved in these developments.


52:00 - 52:02
Danny Vandenbroucke
Or this activity.


52:02 - 52:20
Danny Vandenbroucke
So we want to be sure, And maybe also, they might be interested to join the Coach sprint, or to do some of their work, and see how it maps, and, well, links to what, what we plan to do in the, in the cold sprint to be seen that, this ongoing activities.


52:20 - 52:26
Danny Vandenbroucke
And, of course, they have their own agenda and old program and budgets, and things like that.


52:26 - 52:31
Danny Vandenbroucke
So you can see that PWC's involved, but also other public authorities.


52:31 - 52:38
Danny Vandenbroucke
I think, also, if I'm not wrong to you know from that, I'm not sure about that, to be to be seen or to be confirmed.


52:38 - 52:40
Danny Vandenbroucke
But I will know more after that.


52:43 - 52:50
Danny Vandenbroucke
Ok I think then there is, yeah, oh, a link to the discussion we had in Delft.


52:50 - 52:56
Danny Vandenbroucke
I think you asked do we need to revision of the Charter of our Suite?


52:56 - 52:59
Danny Vandenbroucke
To be honest, I don't have an answer on that.


52:59 - 53:05
Danny Vandenbroucke
Maybe that's something we want to look into, it first to go back to the Charter in the Work Plan.


53:05 - 53:06
Danny Vandenbroucke
The topics we defined there.


53:06 - 53:11
Danny Vandenbroucke
But I'm not sure we need to update a lot.


53:11 - 53:18
Danny Vandenbroucke
I'm not sure about that, so, I don't have an answer, but maybe it should be brought on the table, and we should have look at it.


53:18 - 53:20
Danny Vandenbroucke
Because I don't know how it works.


53:20 - 53:33
Danny Vandenbroucke
If there are new developments somewhere, like, in this case, from the civic activities, do we need the changes we make in the work from the program to be that it is reflected in the charter or not?


53:33 - 53:35
Danny Vandenbroucke
I'm not sure about this, OK?


53:38 - 53:39
Byron Cochrane (OpenWork)
Yeah, we'll do that for next time.


53:40 - 53:42
Danny Vandenbroucke
Yeah, maybe do it for the next time.


53:44 - 53:47
Danny Vandenbroucke
Ok, so I will stop sharing my screen.


53:49 - 53:49
Danny Vandenbroucke
No.


53:51 - 53:56
Danny Vandenbroucke
Some people left already, any other business or urgent matters?


53:57 - 54:08
Danny Vandenbroucke
I think yes, Maybe the, in two weeks time, on the same, more at the same time slots, the same Thursday is normally the next meeting.


54:08 - 54:13
Danny Vandenbroucke
But we're not sure that everyone is really receiving well the invitation for the meeting.


54:14 - 54:19
Danny Vandenbroucke
Can you confirm you got this invitation from Byron some time ago.


54:19 - 54:20
Danny Vandenbroucke
I guess yes.


54:20 - 54:25
Danny Vandenbroucke
Or you'll go on the website of food you see and then try to connect or I don't know how you do it.


54:26 - 54:29
Byron Cochrane (OpenWork)
Yeah, I've got, I finally got that up on the calendar there.


54:29 - 54:30
Byron Cochrane (OpenWork)
Supplement.


54:30 - 54:32
Danny Vandenbroucke
Now, we've seen the calendar for the next meeting.


54:33 - 54:34
Byron Cochrane (OpenWork)
Publish stuff.


54:35 - 54:35
Danny Vandenbroucke
Ok!


54:38 - 54:43
Danny Vandenbroucke
But, if it's not a problem, then we just confirm that it's a new time slot that is so so.


54:44 - 54:49
Danny Vandenbroucke
Well, not good for everyone, but at least for eastern US.


54:50 - 54:52
Danny Vandenbroucke
Six o'clock in the morning for Europe, it's OK.


54:53 - 54:56
Danny Vandenbroucke
And it's late evening for Australia, New Zealand.


54:56 - 54:59
Danny Vandenbroucke
Nope, that should be OK.


54:59 - 55:02
Danny Vandenbroucke
But I don't know if we traditional alternative.


55:02 - 55:08
Danny Vandenbroucke
I think it's fine for everyone and we keep it at this: time.


55:08 - 55:10
Danny Vandenbroucke
Slot of 12 o'clock European CST.


55:13 - 55:15
Danny Vandenbroucke
No comments on that?


55:15 - 55:17
Danny Vandenbroucke
Or impossibilities?


55:18 - 55:18
Danny Vandenbroucke
Yeah.


55:18 - 55:20
Danny Vandenbroucke
It's always difficult to find.


55:20 - 55:20
Danny Vandenbroucke
Yeah.


55:21 - 55:21
Danny Vandenbroucke
Ok.


55:22 - 55:27
Danny Vandenbroucke
Then I would propose to close the meeting, and I want to thank everyone to attend.


55:28 - 55:35
Danny Vandenbroucke
We were already a little bit more people, but still, we want to expand because it is more people working on ...


55:35 - 55:36
Danny Vandenbroucke
Than there are in the meetings.


55:37 - 55:38
Byron Cochrane (OpenWork)
But I.


55:38 - 55:38
Danny Vandenbroucke
Guess that's normal.


55:40 - 55:51
Danny Vandenbroucke
People like more to work on the things, then talk about it, Anyway, OK, yeah, OK, nothing urgence.


55:52 - 56:05
Rob Atkinson
Just to sell to the last reminder, if you have things like James mentioned, at a post profile of decaf IP, if you have things particularly, you would like to throw into the mix for testing, or to add requirements, the ...


56:05 - 56:07
Rob Atkinson
Plays added to the repository.


56:07 - 56:13
Rob Atkinson
So we've got something, we can refer to and test against, in some forms.


56:14 - 56:26
Rob Atkinson
If, if you, what it's like, but just don't, just drop in a tech, follow back down to a pull request with a directory, with some, some material in any form.


56:26 - 56:32
Rob Atkinson
I can then factored into a building block, because a test harness for it, if.


56:36 - 56:36
Byron Cochrane (OpenWork)
Cool.


56:37 - 56:39
Danny Vandenbroucke
It reminds me, we also have to re contact.


56:42 - 56:43
Danny Vandenbroucke
W M O.


56:43 - 56:52
Danny Vandenbroucke
The mature organize world, make your organization that we're also interested but we did not do that yet, but something in the pipeline as well.


56:55 - 57:01
Danny Vandenbroucke
Ok, with that, I want to thank you again, and we'll see each other next time.


57:01 - 57:06
Danny Vandenbroucke
Byron, next meeting, I have to discuss with you because probably I am in Moldova, so.


57:07 - 57:07
Byron Cochrane (OpenWork)
Sure, I.


57:07 - 57:08
Danny Vandenbroucke
Can attend.


57:09 - 57:11
Danny Vandenbroucke
We communicate with huge latterly, OK.


57:12 - 57:14
Rob Atkinson
I was pulled from the line.
