Welcome to the TABS wiki!

TABS was initially created at RHOK2012, a 48 hour hackathon at the Mozilla building. Random Hacks Of Kindness is held annually as a means of teaming coding talent with meaningful projects from the community seeking to tackle obsticles of a technical nature.

In 2012 TPSI proposed a project which focused on developing an easier method for citizens to find, and or receive useful updates about, happenings at Toronto City Council meetings. The data we were seeking is posted weekly to the city's website, however it had become obvious from many conversations with our colleagues in the local Social Innovation scene that the city's website toronot.ca/whms was less than forthcoming in the way of timely information, that it could be.

Specifically, the problem lay in the lack of a discreet and reliable service of receiving timely information about meetings being held at Council meetings. In other words, we want to hear about topics that matter to members of TPSI, before it is too late to muster an adequately prepared presence at meetings, and share meaningful background materials to better inform our members as to what is being discussed before the meetings happen, not after.

The City is obligated to post agendas 7 days priorty to any meeting, as well as post minutes of that meeting after the fact. So, "Surely, it must be easy to access that information in the manner we choose, instead of relying on the combersome methods currently available via the city's system?" is the question representatives of TPSI Jayme Turney and William Cowen posted to the probrammers, web copy editors, graphic designers and general Tech nerds of all types present at RHOK that year. The result of that 48 hour hack is what makes up this current release of TABS.

Specs: Using a Django Framework, the simple input form at tabsontoronto.ca takes one or more user defined keywords then searches the Council's meeting archives, using the city's own wmmhis system available at toronto.ca/meetings. Parameters for the user's search are limited by those offered through the city's whmms system, but are replicated by TABS in a way that can be saved to the TABSs email registration system, which can send a message to any user who registers with a valid email. Verification is required by registered emails to prevent people form signing up individuals other than themselves. Anyone receiving email registrations unintentionally are invited to contact TPSI staff, or to unsubscribe via a link available in every email that TABS delivers.

Both the scraper and the registration are available through this TOpublicspaces/TABS git repo.

Framework: Django 3.1 

Scraper: Python (Beautiful Soup)
