TABS was initially created at Random Hacks Of Kindness (RHOK2012), a 48 hour hackathon which teams coding talent with meaningful projects from the community. 

In 2012 TPSI proposed a project aimed at tackling some of the technical obstacles which can prevent citizens from finding information regarding, or receiving useful updates about happenings at Toronto City Council meetings. 

The Problem:
The data we were seeking is already posted weekly to the city's website, however through  many conversations with colleagues in the local Social Innovation scene, it had became obvious that toronto.ca/whms is less forthcoming with information than it could be.

Specifically, the problem lay in the lack of a discreet and reliable service for receiving timely information about the meetings being held at Council. In other words, people want to hear about discussions on important issues, before it is too late do anything about them.  They want to muster adequate presence at deputations, share meaningful background materials or generally better inform themselves and anyone else who wants to participate in civic governance.

The City is obligated to post agendas 7 days priorty to any meeting, as well as post minutes of that meeting after the fact. So, "Surely, it must be easy to access that information in the manner we choose, instead of relying on the combersome methods currently available via the city's system?" is the question representatives of TPSI Jayme Turney and William Cowen posted to the probrammers, web copy editors, graphic designers and general Tech nerds of all types present at RHOK that year. The result of that 48 hour hack is what makes up this current release of TABS.

Specs: Using a Django Framework, the simple input form at tabsontoronto.ca takes one or more user defined keywords then searches the Council's meeting archives, using the city's own wmmhis system available at toronto.ca/meetings. Parameters for the user's search are limited by those offered through the city's whmms system, but are replicated by TABS in a way that can be saved to the TABSs email registration system, which can send a message to any user who registers with a valid email. Verification is required by registered emails to prevent people form signing up individuals other than themselves. Anyone receiving email registrations unintentionally are invited to contact TPSI staff, or to unsubscribe via a link available in every email that TABS delivers.


TABS
Conceived of as an easier way to search City records and developed at the 2012 hackathon, the following code queries the City of Toronto's website and sends email notifications based on a user registrations.

github Repo contains 

a) City_Scraper.py (Beautiful Soup) - scrapes data from toronto.ca 
b) Search.py - searches through the results and returns queries results
c) notifyer.py
d) dictionary.js to read the municipal terms dictionary. 


Code by Christian Muise and the others (Framework: Django 3.1 ).  

TABS code is published here as it was written at that hackathong. It has not been altered since Dec 2012.  

TABS Liscencing : GVPLv3
Scripts in our TOpublicspaces repository are released under a GVPL liscence.  The code which supports TABS can be found there and used to support your own endeavours, as long as they are not enable commercial use.
Uses including advocacy and political campaigning are allowed with a nod TPSI public data projects.

Coming soon:
TABS src files behind the new tabs.apk
