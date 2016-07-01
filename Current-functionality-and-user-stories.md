Current functionality and user stories
======================================

Contacts
--------
Currently:
* Searchable by name.
* Can create, edit, and view; however, the default fields available are very restrictive and only one email, for example, can be entered. Different profiles can be chosen for Individuals, Organisations, and Households. When editing, sometimes some of the displayed fields aren't editable for some contacts.
* Proximity search (optionally by postcode).

We want:
* Campaigners to be able to view a list of contacts to scroll through without having to initiate a search.
* Campaigners to be able to view phone numbers and open the numbers in their phone dialers, view emails and open them in their mail programmes, etc.
* Users to be able to fill in all contact fields when signing up and to edit all contact fields later.
* Users to be able to enter multiple emails, phone numbers, addresses, etc. (tagged by 'Home', say).
* Campaigners to be able to be search contacts by email, phone number, etc.

Events
------
Currently:
* Participants are searchable by name
* Participants can be 'checked in' (i.e. toggled between 'Registered and Pay Later' and 'Checked-in').

We want:
* Organisers to be able to view the descriptive fields of the event, such as location (on a map if possible), date and time, and contact details, on each event page.
* Organisers to be able to sign attendees up to events, in addition to 'checking' them in. They should be able to record payments made to this end (but payment processing is beyond the scope of this project).
* Organisers to be able to clearly distinguish between those attendees who have registered and already paid, and those who have registered to 'pay later' and who need to pay on the door.
* Organisers to be able to edit the descriptive fields of the event, such as location, to deal with last-minute changes.

Memberships
-----------
Currently there is no membership functionality.

We want:
* Organisations to be able to sign people up for memberships easily, all via CiviMobile.
* Organisations to be able to record payments as part of the sign-up process (again, payment processing is beyond the scope of the project).
* Organisations to be able to edit membership type (i.e. 'Student', 'Lifetime', etc.) and membership end date.

Donations
---------
Currently there is no donations functionality.

We want:
* Campaigners to be able to record contributions for existing donation pages, handled within CiviMobile.
* Campaigners to be able to collect contributions from existing contacts and match the records in Civi.
* Campaigners to be able to easily sign-up new contacts as part of the donation process.

Surveys
-------
Currently:
* Campaigners can search for surveys and collect responses.

We want:
* Campaigners to be able to view a list of surveys and not have to search for them.

Other comments
==============

Biggest challenges
------------------
* ~~Working out how to to integrate on-site payment processor workflows into CiviMobile. We could just try to make the core payments page mobile friendly but then that's not part of the extension. There is a Payment api and a Payment Processor api that we can look into.~~ (I have decided not to work with payment processors, and just record payment records.)
* Time management: the GSOC programme clashes heavily with my university exams.

Technology
----------
The current implementation uses JQuery and JQuery-Mobile.

Seeing as we'll be giving CiviMobile such a huge overhaul, and the current implementation is quite buggy and looks a little dated anyway, I think it is worth developing the new site with Angular. Apart from anything else, I'm also fairly familiar with Angular whereas I don't have much experience working with just JQuery. Out of the box Angular provides a very easy framework to work with the Civi api.