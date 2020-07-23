> "Trust your crew"
> 
> --Raj
> Something I read on the side of a cargo truck.

One person by themselves can accomplish a lot. Imagine if you had more than one person! The minimum requirement to get going is three people. This document walks through how to get a system going from boot strap to maximum occupancy ([150 people](https://marenschmidt.com/2015/06/the-rule-of-150/)). Once the crew is too large you may consider branching out to form another crew and then [linking the two](./Clustering).

## Requirements
- The crew shall consist of Good People
- The crew shall have one leader at a time
- New crew members shall be able to apply solely by invite
- New crew members shall have to pass Good Person training to trigger the interview process
- A crowd of members (3 crew members) shall be required to interview an applying member
- If there is less than a crowd's worth of people in the system than the interview process shall not be required
- If a new member is being interviewed they shall at any moment chose to reject membership
- The crowd shall have to unanimously accept the new member for them to join
- If an interview fails to accept a member in 24 hours than the interviewee is rejected and can reapply in a weeks time
- The system shall keep track of all interviews and interviewers shall fill out a survey about the interviewee and the interview process
- The interviewee, accepted or rejected, shall be offered all the notes from the surveys
- The interviewee, accepted or rejected, shall be granted the ability to give feedback about the process and each interviewer
- Upon getting feedback from the interviewee, each interviewer shall get feedback which will be shared with their manager and themselves
- A crew shall take the formation of a [B-tree](https://en.wikipedia.org/wiki/B-tree) with a maximum of 8 leaves
- The crew shall primarily grow from the bottom up and shall only promote from within
- The crew can vote to insert new members into management positions given they pass Good Person and Management training as well as do the required three month trial period
- A user shall not be able to join different crews as a member
- A user shall be able to join other crews as a collaborator
- Collaborators shall be how different crews are joined
- The crew shall have a maximum of 150 people
- The crew shall be able to cluster with other crews
- A collection of 80 crews shall be called a 'tribe'
- A collection of 12 tribes shall be called a 'quest'
- A user shall not be able to join across another quest as a collaborator

Get enough crews together and you got a [Tribe called Quest](https://www.youtube.com/watch?v=WHRnvjCkTsw).

## Default Numbers
Why does a tribe have 80 crews? Why is a quest 12 tribes? Sometimes you pick default numbers out of thin air. 80 is the default number is selected based on the port HTTP is run on (port 80), however we use port 143. We do not use HTTPS, but rather homomorphic encryption instead with public and private keys. This prevents people from using out the box exploits on TLS. When this was heard, script kiddies around the world anguished and gnawed their teeth. 12 Tribes is chosen because of the movie "12 Monkeys" with Bruce Willis. I like sci-fi. Please don't sue me.

## Interviewer and Interviewee Surveys
### Questions for the Interviewee
- How would you rate your experience interviewing? (1 to 5 stars)
- Would you recommend this crew to a friend? (1 to 5 stars)
- What could be improved about the process? (1024 character response)
- What do you remember about each interviewer? (1024 character response)
- What should we keep doing? (1024 character response)

### Questions for the Interviewers
- What are the strengths of the candidate? (1024 character response)
- What are the weaknesses of the candidate? (1024 character response)
- What position makes sense for this candidate? (1024 character response)

![My name is Raj and I like to party!](https://i.imgur.com/jfilWvl.png)