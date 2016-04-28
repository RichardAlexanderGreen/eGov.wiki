### Background
At the end of a term of service, peers serving on the same team rank their fellow peers.
The rank number is one to N-1, where N is the number of representatives on the team.
A representative does not include themselves in the ranking.
To avoid band-wagon effects, this is a secret ballot.
The "score" for each representative is the sum of the rankings.
Lower scores are "better" in that they indicate a higher level of approval by one`s peers.

It is assumed that representatives will avoid elevating representatives that they would not want to see serving at the next level. 

Representatives who have served at one level are eligible to be drafted to serve at the next level. The draft selection algorithm will prefer representatives who were ranked more highly by their peers when nominating draftees in the future. 

### User Interface
Each representative is shown a list of their peers (thumbnail photos and names).
They can move icons or thumbnails to indicate their preferences.
When they are finished, they "submit" the ranking.

### Security
This is a secret ballot.
Nevertheless, each representative must be authenticated by the user interface.
The transmittal of the ranking must be private.
The record of the ranking must be protected but not linked back to the voter.
The voter must be able to audit the record.
Note: These requirements are common to many eGov situations.

