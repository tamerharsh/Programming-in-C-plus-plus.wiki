============================
Connecting local authorities
================================
An online tool to establish seamless  communication/approval process  from local authorities.

A lot of events that happens on road or road side get unnoticed , unapproved and done illegal due to time consuming process. Example  
1. Marriages/events/protest/festival pandals.
2. Dumping of construction material on road /roadside /tarffic jams/ poor qualilty of roads/ damaged roads.
3.Violation traffic signals/ rash driving /high sound horns/filter less silencer bikes making noise/smoky vehicles etc.
 All the above reasons causes lot of  trouble in the road  and to common public , also it  gets unnoticed to local officials as well .
To address the above challenge we have modelled the portal into 3 parts :-
1.Procession/Road Events Approval Application : In this process the  organizer can fill details like organizer's name , procession path selection (with the help of google map api), date, expected number of persons etc and can get  approved by relevant authorities(like DM,Police Authorities, Fire department etc).
2. Festival-Pandal Approval Application:  In this process organizer can fill in basic details and get their application approved online by various authorities(like Electricity department,Police,Fire etc ).
3. Complaints Redressal  Application : In this portal any person or group of person in a team can  file an online complaint along with appropriate proofs example audio/video/photos etc. and  will be forwarded to appropriate local  and central authorities.
4. Voting based complaint: If any complaint is registered by user gives consent 

[Tech Stack for Prototype]
Fully open source tools are used .
1.Django based web application.
2.Python as programming  language.
3.Any database like MySqL.
4. Deploying to a server.
5. Log in using social media apis/OAuth like  facebook , instagram , twitter etc .

[Tool price estimation]  Almost free , as opensource tool is used for the prototyping.

[Impact]: 
This tool will help to fasten the approvals and  redressal of complaints by local authorities which in turn helps locals to have serialized, commo

=========================================================================
 SMART ANALYZER
====================================

Analysing various aspects from video feeds and create analytics for fast  decision making by authorities.


Video feeds helps a lot in extracting important features and generate appropriate analytics for faster and smatter decision.

Following can be extracted and monitored:
1. Speed of vehicle can be predicted using computer vision algorithm and if predicted speed is more than permitted one then appropriate actions can be taken.
2.Seat belt detection using AI/ML algorithms.
3.Number plate detection using AI and ML algorithms and fetch age related information from database of vehicle.
4.Helmet detection etc.

In short , Pipeline is 
Various feature detection-> declare it as violation or not->final action by relevant authorities.

[Tool]
An online web based tool is used to show violated vehicles or persons name and can appropriate actions can be taken by authorities.

[Tech Stack]
1. OpenCV lib 
2. AI and ML Algorithms 
3. Django based web portal
4. Cloud Server : AWS
All are open source tools.

[Price for the Prototype]
Server , GPU processing cost ~ 5000Rs.


============================
Crash Investigation 
======================
Weightage based crash investigation tool. 

Analysing accident can be very helpful in addressing the severity , cause and insurance claims.
A scorecard can be created related to various events out of 10 with its severity level:
1. Breaking of windshield - 4 points. Event Severity Level-Low
2. Overturn of car- 7 points. Event Severity Level-Medium
3. Casualties in accidents-10 points. Event Severity Level -Severe
4. No Car insurance-9 Points. Event Severity Level -Low
5. Harm to other vehicles.-9 Points. etc. Event Severity Level -Severe

Now calculate the weighted average.
Weightage : Low Severity -> 1 , Medium Severity ->50  , High Severity->100 

score =  sum of(events *level of severity )/total number  of events.

based on score crash investigation can be classified low , medium and severe accident.

[Tool]
A django based online tool can be created.

[Infrastructure cost  for prototype ]
Almost Zero .As all opensource tools are used.