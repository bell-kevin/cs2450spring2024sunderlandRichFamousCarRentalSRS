# Rich n’ Famous Rental Car

Scenario for CS 2450 Homework 2-9

To keep up with the competition, Rich n’ Famous Rental Car (a small but growing Utah business with six
locations and annual profits totaling approximately $100,000) wants to automate their rental system.
The owner (and manager) of the main Salt Lake City branch is Rich Fry.
Rich would like to upgrade his current manually processed system to something “21st century”. He sees
his competition using mobile handheld laser scanners with a built in keypads, credit card swipes, LCD
Screens, and Thermal Printers. He believes these scanners utilize wireless technology to communicate
with a computer terminal/database, but is unsure of the details of how they work. It is Rich’s goal that
by having his rental clerks and maintenance personnel use something similar to these mobile scanners at
each rental location, they will be able to better track the status of each rental vehicle on the lot (or
out for a reservation/repairs/etc.). As an added bonus, storing data electronically will allow Rich (as the
owner) to track each vehicle from the moment he acquires it for use in his business and assigns it to one
of his lots as a rental item. He hopes to better track each vehicle’s revenue and expense history (how
many times was the vehicle rented, how much revenue did the rental make, and how much did it cost
him to maintain it?) Among other things, he would also like for his managers to know any accident
reports or insurance claims associated with the vehicle they are in charge of renting. Managers and
clerks should have access to all aspects of the current reservation information on each vehicle (with
varying permissions). Finally, since Rich only basically keeps his rentals for approximately 1 year or
20,000 miles, before disposing of them at auction (and buying new inventory), he would like to have a
report flagging when vehicles are reaching their “expiration” date.
Rich also feels that the Internet offers further exciting opportunities for increasing efficiency and
reducing costs. For example, rather than printing catalogs of available cars, he could make the catalog
available to every Internet surfer for browsing on-line. For privileged customers, he could provide extra
services, such as discounts, or advanced reservations of special vehicle types. Using the full power of e-
commerce, he aims to offer all our services via a Web browser, with delivery and pick up at the
customer’s home (bringing them back to our site to check out), thus achieving his ultimate goal of the
virtual rental company, with minimal running costs relative to walk-in stores. His target saving in this
area is a reduction of 15% in the cost of running each store, effective the first year the website is up.
Through market research, he also believes the Internet will eventually him achieve double his current
annual sales within the next 5 years.
Some General Business Rules follow on the next pages....(you’ll be able to gather more by asking the
client more specific questions in class):
Employees
We have one manager at each of our 6 locations in Utah. Rich is a manager at the main location in Salt
Lake City, and also the owner of the business.
We have several clerks at each location who work on-site 24 hours a day, 7 days a week. The clerks are
responsible for a variety of duties, including making reservations for a client who calls or walks in,
updating, and cancelling reservations from an on-site terminal (computer that needs upgrading). They
are also responsible for checking a vehicle in and out of the lot (or transferring to another lot) as well as
generating several reports (primarily daily reservation and missing vehicle / accident reports). They are
currently using a basic spreadsheet to do all this.
We also have several maintenance personnel who are responsible for (at a minimum) for washing and
vacuuming the vehicles when they are returned on-site. The maintenance people are also in charge of
performing periodic (oil changes, tire rotations, safety checks, general repairs) on vehicles, based on a
pre-determined maintenance schedule. This maintenance is an “expense” to the business and must be
better accounted for and managed. There needs to be some way for employees to generate
maintenance service reports on each vehicle, and to record the associated expenses involved with each
vehicle maintenance as they perform work. Currently, this is not in place.
Finally, we have legal personnel (at the main office only) who are responsible for filing and tracking
insurance claims with our private 3rd party insurance firm, for all vehicles on all lots that are not covered
by a renter’s policy. Currently this coordination is all done by phone calls between the lots and legal
staff. While legal is responsible for filing and monitoring missing vehicle reports and claims, it is the
clerk who spends the first 24 hours trying to personally contact the renter, before legal proceedings are
officially begun – when a vehicle is more than 24 hours overdue). See below. Legal needs tracking
reports to monitor claims. Currently they use a spreadsheet only.
Vehicles
 Car availability and status information (including active lot inventory, acquisition and disposal
history, rental reservation history, periodic vehicle maintenance, insurance claims, and vehicle
accident reports) is currently tracked individually at each location, but should be centralized.
 Each vehicle is typically assigned to one rental location only and is tracked by its unique VIN#.
All information about a vehicle is available to management (at their own sites – the owner, of
course has access to all information.
 When a new car is acquisitioned in inventory (purchased by the owner for use at each site), it is
delivered and received on-site.
 Records are made in a spreadsheet every time a vehicle arrives or departs the site. Same with
when a vehicle is checked in/out for maintenance, and by the legal department. None of the
systems “talk” to each other.
 Once a reservation is billed (completed), or cancelled, the car is placed back in available
inventory (unless it is damaged). Cancelled cars (not driven) are placed directly back in active
inventory. Driven (billed) cars need to always first go to maintenance for a car wash (and
perhaps other maintenance).
 When a car is returned, it is inspected, tire pressure checked, washed, and either returned to
inventory or remains in maintenance for periodic maintenance (see below).
 If a rental is more than 24 hours overdue, the clerk spends the next 24 hours trying to contact
the customer. If the customer does not respond, the clerk files a report with the legal
department, which begins a process of notifying the authorities, and 3rd party insurance that the
vehicle is missing.
 A wrecked (damaged) car or a car that breaks down will also require additional reports and
tracking with 3rd party insurance, and will be transferred to legal for tracking purposes using the
same process. Once resolved, the vehicle may be returned to the rental inventory.
 All cars must be returned to their original rental location (because of inventory purposes)...but
we want to be able to share inventory between lots.
 Periodic maintenance is done, in house, via a group of maintenance workers – including oil
changes every 3000 miles, and more, based on a pre-determined database table of scheduled
maintenance (which depends on the actual vehicle type).
 Here is an example of scheduled maintenance (not inclusive) which the technician is able to
add/delete/and update the master list.
Vehicle Type Maintenance Frequency Cost
All Car Wash and
Vacuum
Every time an undamaged
vehicle returns to the lot
$25
Standard Cars Oil Change Every 3000 miles $30
High Performance or
Specialty Cars
Synthetic Oil
Change
Every 7500 miles $60
Industrial Trucks Oil Change Every 4000 miles $50
All Tire Rotation Every 10,000 miles $50
All Repairs As Needed – based on notes
provided by the rental clerk
checking the vehicle in, or
notes made by the
maintenance personnel
once the vehicle is examined
in the shop.
$50 per hour plus
parts
 Vehicles more than one year old (or 20,000 miles) are sold by the owner to an auto auctioning
facility and removed from the inventory. Management notifies the owner when vehicles are
getting ready for auction.
 Vehicles are acquisitioned for Rich’s rental company through a 3rd party contract with Fleet
Rental Services. The owner performs this function.
 A printed catalog is currently the only way to for someone to see available vehicles, prices and
descriptions. We need a website.
 We hope to allow a member to sign up to be a preferred member and received advanced
notifications for special vehicles and rental discounts. Our ideas are below.
 Insurance options will affect the disposition of the vehicle, if it is wrecked or damaged.
Customers
 A Customer can rent a car in store (through a rental clerk) or by phone. However, all
reservations require a credit card, and have a 24 hour cancellation policy.
 A customer is offered our 3rd party insurance at the time of PICKING UP the reservation. If the
insurance is declined, a major credit card is required (no debit or cash) when the rental is
returned and finally billed. Upon return, if cash or debt is used (only applicable to customers
who purchased our insurance), the customer will need to go inside the office to settle the
payment. However, if the customer prefers to charge the final bill to the credit card, then this
should be able to be done from a mobile scanner with making the customer come inside.
 If a customer buys our insurance, it relieves them for all liability, except for a $500 deductible,
when the damage is NOT due to customer negligence (like drunk or wreck less driving). If
negligence is involved, then the car is turned over to legal for insurance processing.
 Insurance processing is a 3rd party service that goes after a driver’s personal insurance or credit
card insurance on our behalf. However, the legal department must still file the claim, and have
the ability to monitor and track its status.
 A Customer can sign up to be a preferred member to qualify for discounts and special offers.
 A Customer must provide a valid credit card, US driver’s license, and proof of address to become
a member. This information is used to contact the each of the 50 State’s DMVs for the driver’s
records. The DMV must return a “good” or better driving status in order for the customer to be
considered a preferred member for a particular rental.
 Preferred members automatically receive a 10% discount off all rentals and their 10th rental is
free (for up to 3 days). If the 10th rental happens to be more than three days, than the prorated
discount is applied.
 Before the 10% is offered, the DMV check will be made again when the car is PICKED UP (to
ensure the customer’s drive record is still “good” since they signed up as a preferred member).
 A preferred member’s DMV status is checked prior to each rental PICK UP by passing in the
Driver’s License number and State (any of the 50). The DMV returns a “Valid” license status and
a driving record status. If the DMV driving record status drops below “good” (on an Excellent,
Good, Fair, Poor scale) then the preferred status is revoked for THIS rental, and this particular
rental will not receive a discount or credit towards the 10th rental nor will he receive the 10%
discount (even if the reservation was previously made via the Internet). Consequently, people
without a United States driver’s license do not qualify for this preferred membership, as there is
no way to check DMV records internationally.
 If the DMV ever returns an “Invalid” license – then we do not rent the vehicle. No matter if a
customer is preferred or not, we always run a valid check (we only do an additional Status Check
for preferred members) with the DMV to determine if the driver’s license is still active.
Obviously, we do not have this feature for driver’s coming from out of country, and for the
meantime, this is a manual (visual) verification.
 Any reservation can be cancelled by phone, in person, (and hopefully) the Internet. But, a
customer is billed for one day’s rental if they have not cancelled the reservation within 24 hours
or the scheduled pickup, or fail to pick up the vehicle at all.
THERE ISN’T ANY “HIDDEN” INFORMATION IN THIS SCENARIO. THE CLIENT HAS GIVEN YOU AS
MUCH INFORMATION, IN WRITING, AS HE CAN. HOWEVER, AS YOU DO YOUR HOMEWORK
ASSIGNMENTS, YOU’ll PROBABLY COME UP WITH QUESTIONS.
IF YOU HAVE ANY SPECIFIC Q&A REGARDING THIS SCENARIO, YOU SHOULD ASK.
Annotations


## Tools for Creating UML Diagrams

There are many tools available to create UML diagrams:

 

As a student at WSU, you can get a full version of Microsoft Visio for free through DreamSpark

Links to an external site., aka Microsoft Azure. 

I clicked on the Software link in the inner navigation pane and searched for Visio. 

Visio on DreamSpark-2.PNG

 

 

Lucidchart is another UML diagramming tool. You can get free student access through your Weber Gmail account.  

    select Log in, then click the GOOGLE button.  Sign in using your weber.edu email account. 
    To create a new document, click +New,  select Lucidchart, -> Blank Document.  In the Shapes navigation pane, search for UML to view various UML diagram shapes
    (Note: with student access, you can only edit the three most recently created documents) 

 

draw.io is a free online diagram editor built around Google Drive that enables you to create flowcharts, entity relations, network diagrams, mockups, and more.  

 

Lucidchart and draw.io can be easily integrated into Google Drive.

    Open your Google Drive
    select NEW   ->   More   ->   + Connect more apps
    search for the desired app
    click +Connect

The apps should now be available in the NEW drop-down list

## Tools For Creating Digital Prototypes

There are many other tools available, including Lucidchart and draw.io which also create UML diagramsinternet link icon. three links of a chain in a gray box. to create digital prototypes, also called wireframes, mock-ups, or windows layout diagrams. I would not recommend using Visio or Word because they are very tedious with wireframes.

 

Moqupsinternet link icon. three links of a chain in a gray box. is a free, easy-to-use, online tool that allows you to create wireframes. Note: you cannot download/export the wireframe without a paid subscription, so take a screenshot of your masterful creation and submit the image file. 

        create account -> sign in with Google -> select your weber email
        click on the Pages icon under the Stencils icon on the top of the left side navigation bar.
        select New Page.
        then select the Stencils icon to access hundreds of predefined stencils and icons

    Example of using moqups.com to create a prototype 

    Links to an external site. video icon; right-facing arrow in a black box

    You can use the windows/snipping tool to capture a screenshot of your awesome prototype.

 

WireframePro

Links to an external site.internet link icon. three links of a chain in a gray box. is the leading tool for designing User Interface blueprints for websites and apps. It includes ready-made UI components for iOS, Android, Web, ect...You can also search and import thousands of wireframe templates from the integrated UI Mockup Store.

 

Lucidchartinternet link icon. three links of a chain in a gray box.  - To create a new mockup,

    select +New, Blank Document, in the Shapes navigation pane, search for UI mockups

 

Like Lucidchart and draw.io, Moqups and WireframePro can also be integrated into Google Drive.

    Open your Google Drive
    select NEW   ->   More   ->   + Connect more apps
    search for the desired app
    click +Connect

The apps should now be available in the NEW drop-down list

https://www.youtube.com/watch?v=AHSjpFUKQR4

== We're Using GitHub Under Protest ==

This project is currently hosted on GitHub.  This is not ideal; GitHub is a
proprietary, trade-secret system that is not Free and Open Souce Software
(FOSS).  We are deeply concerned about using a proprietary system like GitHub
to develop our FOSS project. I have a [website](https://bellKevin.me) where the
project contributors are actively discussing how we can move away from GitHub
in the long term.  We urge you to read about the [Give up GitHub](https://GiveUpGitHub.org) campaign 
from [the Software Freedom Conservancy](https://sfconservancy.org) to understand some of the reasons why GitHub is not 
a good place to host FOSS projects.

If you are a contributor who personally has already quit using GitHub, please
email me at **bellKevin@pm.me** for how to send us contributions without
using GitHub directly.

Any use of this project's code by GitHub Copilot, past or present, is done
without our permission.  We do not consent to GitHub's use of this project's
code in Copilot.

![Logo of the GiveUpGitHub campaign](https://sfconservancy.org/img/GiveUpGitHub.png)
