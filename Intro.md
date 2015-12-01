TABS was initially created at a Random Hacks Of Kindness (RHOK) hackathon in 2012.  The event teams coding talent with projects drawn from the local community.  That year, The Toronto Public Space Initiative (TPSI) proposed a project intended to tackle a very specific technical obstacle which hinders local citizens from finding information regarding, or receiving useful updates about, happenings at Toronto City Council meetings. 

The Problem:
Luckily, the data we were looking for is already posted weekly to the city's website. However, the problem lay in the lack of a discreet and reliable service for receiving timely information about the meetings that where coming up. In other words, people want to hear about discussions on important issues, before it is too late do anything about them.  They want to muster adequate presence at deputations, share meaningful background materials or generally better inform themselves, and anyone else who wants to participate in civic governance.

The City is obligated to post agendas 7 days prior to any meeting, as well as post minutes of that meeting after the fact. So, we said to ourselves "Surely, it must be easy to access that information as soon as it gets posted." Instead the city only provides a comber some method which emails a whole weeks worth of postings at time, making every sift through the dense listings to hopefully find something of interest. How can we do this better? is the question representatives of TPSI Jayme Turney and William Cowen posted to the probrammers, web copy editors, graphic designers and general Tech nerds of all types present at RHOK that year. 

Tentatively named the TORONTO ACCESS BULLETINS SYSTEM, TABS was put together by a team of 10 who focused on creating a two proonged solution: 
1) create easier way to search City records, 
and 
2) recieve email notifications based on a user registrations.  It Won First Place at RHOK2012.  

The result of that 48 hour hack is still what makes up this current release of TABS. 

Specs: Using a Django Framework, the simple input form at tabsontoronto.ca takes one or more user defined keywords, then searches the city's own "wmmhis" archiving system, available at toronto.ca/meetings . 

By this method, the parameters TABS accepts are limited to only those offered through the city's system, yet TABS' query responses are saved by in a way that enables an email registration option.  

Any user who registers with a valid email will from then on, have any mention of their keywords mailed to them as soon as it is posted in the city site. 

Verification is required at registration to prevent people form signing up individuals other than themselves. Anyone receiving email registrations unintentionally are invited to contact TPSI staff, or to unsubscribe via a link available in every email that TABS delivers.



github Repo contains 

a) City_Scraper.py (Beautiful Soup) - scrapes data from toronto.ca 
b) Search.py - searches through the results and returns queries results
c) notifyer.py
d) dictionary.js to read the municipal terms dictionary. 


Code by Christian Muise and the others... (Framework: Django 3.1 ).  

TABS code is published here as it was written at that hackathon. It has not been altered since Dec 2012.  

TABS Liscencing : GVPLv3
Scripts in our TOpublicspaces repository are released under a GVPL liscence.  The code which supports TABS can be found there and used to support your own endeavours, as long as they are not enable commercial use.
Uses including advocacy and political campaigning are allowed with a nod TPSI public data projects.

Coming soon:
TABS src files behind the new tabs.apk
