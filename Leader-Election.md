> "A crew is an upside down pyramid where the leader is at the bottom, there to serve those above. If that leader is selfless, things go well. If that leader is selfish, then you have the US government."
> 
> --Raj

See [here](https://github.com/supragma/supragma/wiki/Leadership#requirements) for requirements on how a Good Person and Manager can become a Leader. This page explains how we do this at a finer grained level for a crew, tribe, and a quest.

## Requirements
- Elections shall be honest and voting shall be anonymous
- Elections shall allow non-crew members (Passengers) to vote if enabled
- Elections shall use homomorphic encryption
- Elections for a crew leader shall last a week from the election start time or until everyone has voted
- Elections for a tribe leader shall last two weeks from the election start time or until everyone has voted
- Elections for a quest leader shall least one month from the election start time or until everyone has voted
- Election results shall be available for all to see
- Election results shall be verifiable by all clients
- Election for leaders shall only be based solely on their reputation and good works
- Reporting verified voter fraud shall be rewarded
- Rewards shall be applied to a person's salary automatically the following annual raise cycle
- No one shall be able to find out someone had higher salary due to whistleblowing
- Upon report of verified voter fraud the system shall invalidate the election
- Voter fraud shall be provable computationally
- The primary vote counter server shall be chosen by clients
- Each server shall be responsible for knowing who is in a crew, tribe, or quest
- Each client shall call for an election at any of the three levels within rate limits
- Each user shall periodically poll to see if there are actions to be taken for an election
- Crew elections are rate limited at once per month if successful
- Tribe elections are rate limited at once per quarter if successful
- Question elections are rate limited at once per year if successful
- Clients shall disseminate information to new crew servers as collaborators
- A system shall have at most [144000](https://github.com/supragma/supragma/wiki/Crew-Formation#requirements) collaborators
- Each crew server shall pick three random users (also known as a "crowd")
- Each random user shall be given contact information for all other users
- Each random user shall email a link and a notification via SMS about the election
- Random users shall check to see if a user has already accepted or rejected the election before sending out an email or SMS message
- Random users shall send election links and notifications at a rate of 1 per 10 seconds
- The election acceptance deadline shall start when the first election notification has been sent
- All timestamps shall be sent signed by clients in Linux epoch time
- People shall be able to accept or decline an election
- A majority of people are required to accept the election for it to take place
- When accepting an election each user sends an encrypted number via homomorphic encryption
- Ratification and start of the election shall happen when a majority of people (n/2) - 1 have accepted
- Upon detection that (n/2) - 1 users have accepted the timestamp shall be noted and called the 'election start time'
- Collaborators shall share all acceptance and encrypted timestamps with servers they are associated with
- The set of servers shall be determined depending on the level of voting (crew, tribe, quest)
- The servers shall respond with all eligible leaders for a crew vote
- The servers shall respond with the current leader for a tribe vote and a quest vote 
- Collaborators shall share the responses of candidates in the tribe for a tribe vote with all known servers in the tribe
- Collaborators shall share the responses of candidates in the quest for a quest vote with all known servers in the quest
- Voters shall be presented candidates in an anonymous way which show each candidates good works and reputation
- Voters shall pick their candidate of their choosing which awards 3 points
- Voters shall pick a second candidate of their choosing which awards 1 point
- Votes shall be sent via homomorphic encryption and tallied at each server
- Collaborators shall send result between servers once they have verified the results themselves
- No vote shall be counted twice
- Collaborators shall poll on an hourly basis to calculate the tallies as they come in
- Once the deadline has come or all votes have been tallied a winner shall be declared
- All collaborators shall verify the final result and email and SMS notify the results
- Collaborators shall check to make sure the results have not already been accepted by a client before sending the results to prevent sending duplicated results
- A client shall be able to verify the results as well and automatically accept the results
- A client shall be able to declare fraud if the results do not match up
- If any collaborator can verify that the results are not valid then the election is null and void
- Upon leader selection the new leader shall take over immediately
- Second place shall serve as second in command to the leader
- If the leader deletes their account a new election is started automatically and the timestamp of the event is the start time of the election

![Hmm the corn is less orange than I'm used to...](https://i.imgur.com/eGON28f.jpg)