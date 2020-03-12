Here is our Backlog, you can find our task description below.

Stroy point uses Fibonacci numbers to count, and the risks are divided into three levels: high, medium, and low.

* You can follow our progress here: 
[Progress tracking](https://github.com/CMPUT301W20T14/RebuNU/wiki/UML-Class-Diagram)

## Overview

* ### Requests

[US 01.01.01](#Requests1)

[US 01.02.01](#Requests1)

[US 01.03.01](#Requests1)

[US 01.04.01](#Requests2)

[US 01.05.01](#Requests2)

[US 01.06.01](#Requests2)

[US 01.07.01](#Requests2)

[US 01.08.01](#Requests3)

[US 1.10.01](#Requests3)

[US 1.11.01](#Requests3)

* Status
[US 02.01.01]
[US 03.01.01]
[US 03.02.01]
[US 03.03.01]
[US 04.01.01]
* Accepting
[US 05.01.01]
[US 05.02.01]
[US 05.03.01]
* Offline behavior
[US 06.01.01]
[US 06.02.01]
* Location
[US 07.01.01]
[US 07.02.01]
* Payment
[US 08.01.01]
[US 08.02.01]
## <span id = "Requests1">Requests</span>

<table class="table table-striped table-bordered">
<thead>
<tr>
<th>ID</th>
<th>User Needs</th>
<th>Rationale</th>
<th>Story Points</th>
<th>Risk Level</th>
<th>Status</th>
</tr>
</thead>
<tbody>
<tr>
<td>US 01.01.01</td>
<td>As a rider, I want to request rides between two locations.</td>
<td>Riders can post a ride request on the main interface, and origin and destination are required in the pop-up window.</td>
<td>5</td>
<td>Low</td>
<td>Unfinished</td>
</tr>
<tr>
<td>US 01.02.01</td>
<td>As a rider, I want to see current request I have open.</td>
<td>After the ride request is successfully posted, the rider can see the current request in the order interface. If the current order exists, the current order is already open. At the same time, in the main interface, the rider can also see a icon on current position.</td>
<td>3</td>
<td>Low</td>
<td>Unfinished</td>
</tr>
<tr>
<td>US 01.03.01</td>
<td>As a rider, I want to be notified if my request is accepted.</td>
<td>After an order is successfully accepted by driver, the status of the order will change, and the rider will receive a notification of the order acceptance in the notification bar.</td>
<td>5</td>
<td>Medium</td>
<td>Unfinished</td>
</tr>
<tr>
<td><span id = "Requests2">US 01.04.01</span></td>
<td>As a rider, I want to cancel requests.</td>
<td>Riders can click current request in the order interface to see the order information, and ride can cancel this request in the order information window.</td>
<td>3</td>
<td>Low</td>
<td>Unfinished</td>
</tr>
<tr>
<td>US 01.05.01</td>
<td>As a rider, I want to be able to phone or email the driver who accepted a request.</td>
<td>After the driver accepts the order, the driver's email and phone number will appear in the order information. Riders can contact by mail or phone by clicking the corresponding information.</td>
<td>8</td>
<td>High</td>
<td>Unfinished</td>
</tr>
<tr>
<td>US 01.06.01</td>
<td>As a rider, I want an estimate of a fair fare to offer to drivers and I should be able to offer more.</td>
<td>After the rider fills in the origin / destination in the requests window, the system will automatically calculate the distance between the two locations and provide a fair fare price.</td>
<td>5</td>
<td>Medium</td>
<td>Unfinished</td>
</tr>
<tr>
<td><span id = "Requests2">US 01.07.01</span></td>
<td>As a rider, I want to confirm the completion of a request and enable payment.</td>
<td>After an order is completed, the status of the order will change to completed. Riders can click the payment button after confirming the order completion in the order interface.</td>
<td>5</td>
<td>Medium</td>
<td>Unfinished</td>
</tr>
<tr>
<td>US 01.08.01</td>
<td>As a rider, I want to cancel a ride before the rider picks me up.</td>
<td>Rider can click current request in the order interface to see the order information, and rides can cancel this request in the order information window.</td>
<td>3</td>
<td>Low</td>
<td>Unfinished</td>
</tr>
<tr>
<td>US 1.10.01</td>
<td>As a rider, I want to see the driver's profile and ratings.</td>
<td>In the order information window, rider can get the driver's profile by clicking the driver's avatar, and the driver's rating will be recorded in the profile.</td>
<td>8</td>
<td>High</td>
<td>Unfinished</td>
</tr>
<tr>
<td>US 1.11.01</td>
<td>As a rider, I want to rate a driver for his/her service thumbs up or thumbs down.</td>
<td>After completing the order payment, an evaluation window will pop up, and riders can thumbs up or thumbs down this service in the evaluation window.</td>
<td>8</td>
<td>Medium</td>
<td>Unfinished</td>
</tr>
</tbody>
</table>

## Status

<table class="table table-striped table-bordered">
<thead>
<tr>
<th>ID</th>
<th>User Needs</th>
<th>Rationale</th>
<th>Story Points</th>
<th>Risk Level</th>
<th>Status</th>
</tr>
</thead>
<tbody>
<tr>
<td>US 02.01.01</td>
<td>As a rider or driver, I want to see the status of a request that I am involved in.</td>
<td>After the ride request is successfully posted, the rider can see the current request in the order interface. Therefore, the rider can know the status of the current order.</td>
<td>5</td>
<td>Medium</td>
<td>Unfinished</td>
</tr>
</tbody>
</table>

## User profile

<table class="table table-striped table-bordered">
<thead>
<tr>
<th>ID</th>
<th>User Needs</th>
<th>Rationale</th>
<th>Story Points</th>
<th>Risk Level</th>
<th>Status</th>
</tr>
</thead>
<tbody>
<tr>
<td>US 03.01.01</td>
<td>As a user, I want a profile with a unique username and my contact information.</td>
<td>When the user edits the profile, the system will check whether the currently entered username and phone number already exist in the database. If it already exists, the user will be advised to use another username and phone number.</td>
<td>3</td>
<td>Medium</td>
<td>Unfinished</td>
</tr>
<tr>
<td>US 03.02.01</td>
<td>As a user, I want to edit the contact information in my profile.</td>
<td>Users can click on their avatar to enter the user profile. In the profile interface, the user can edit and change the user information.</td>
<td>3</td>
<td>Low</td>
<td>Unfinished</td>
</tr>
<tr>
<td>US 03.03.01</td>
<td>As a user, I want to, when a username is presented for a thing, retrieve and show its contact information</td>
<td>When a user posts something, the user's personal information will be called from the database. Users can view this information in the corresponding interface.</td>
<td>5</td>
<td>High</td>
<td>Unfinished</td>
</tr>
</tbody>
</table>

## Searching

<table class="table table-striped table-bordered">
<thead>
<tr>
<th>ID</th>
<th>User Needs</th>
<th>Rationale</th>
<th>Story Points</th>
<th>Risk Level</th>
<th>Status</th>
</tr>
</thead>
<tbody>
<tr>
<td>US 04.01.01</td>
<td>As a driver, I want to browse and search for open requests by geo-location.</td>
<td>When searching for the currently opened requests, the driver will perform a circular range search with the driver's position as the center.</td>
<td>8</td>
<td>High</td>
<td>Unfinished</td>
</tr>
</tbody>
</table>

## Accepting

<table class="table table-striped table-bordered">
<thead>
<tr>
<th>ID</th>
<th>User Needs</th>
<th>Rationale</th>
<th>Story Points</th>
<th>Risk Level</th>
<th>Status</th>
</tr>
</thead>
<tbody>
<tr>
<td>US 05.01.01</td>
<td>As a driver,  I want to accept a request I agree with and accept that offered payment upon completion.</td>
<td>Drivers can accept requests by clicking the rider icon in the main interface. After sending the passenger to the destination, the driver needs to click to complete the order, and the money will be automatically received after the user pays.</td>
<td>5</td>
<td>Medium</td>
<td>Unfinished</td>
</tr>
<tr>
<td>US 05.02.01</td>
<td>As a driver, I want to view the current active request.</td>
<td>The driver can click the refresh icon on the main interface to get the current active requests.</td>
<td>3</td>
<td>Low</td>
<td>Unfinished</td>
</tr>
<tr>
<td>US 05.03.01</td>
<td>As a driver, I want to be notified if my ride offer was accepted.</td>
<td>After an order is successfully accepted by driver, the status of the order will change, and the driver will receive a notification of the order acceptance in the notification bar.</td>
<td>5</td>
<td>Medium</td>
<td>Unfinished</td>
</tr>
</tbody>
</table>

## Offline behavior

<table class="table table-striped table-bordered">
<thead>
<tr>
<th>ID</th>
<th>User Needs</th>
<th>Rationale</th>
<th>Story Points</th>
<th>Risk Level</th>
<th>Status</th>
</tr>
</thead>
<tbody>
<tr>
<td>US 06.01.01</td>
<td>As an driver, I want to see requests that I already accepted while offline.</td>
<td>After the order is accepted, the order status will change. This change will be stored in the database. Therefore, when offline, the driver can still view the currently accepted orders in the order interface.</td>
<td>5</td>
<td>Medium</td>
<td>Unfinished</td>
</tr>
<tr>
<td>US 06.02.01</td>
<td>As a rider, I want to see the current request, even if I am offline.</td>
<td>After the user posts a request, this information will be stored in the database. When the driver is offline, the current request in the main interface will be called in the database.</td>
<td>8</td>
<td>High</td>
<td>Unfinished</td>
</tr>
</tbody>
</table>

## Location

<table class="table table-striped table-bordered">
<thead>
<tr>
<th>ID</th>
<th>User Needs</th>
<th>Rationale</th>
<th>Story Points</th>
<th>Risk Level</th>
<th>Status</th>
</tr>
</thead>
<tbody>
<tr>
<td>US 07.01.01</td>
<td>As a rider, I want to specify a start and end geo locations on a map for a request.</td>
<td>When posting a ride request, the rider will be able to select the starting point and destination in the map on the main interface. The starting point and destination will be kept on the map until the order is completed.</td>
<td>5</td>
<td>Medium</td>
<td>Unfinished</td>
</tr>
<tr>
<td>US 07.02.01</td>
<td>As a driver, I want to view start and end geo locations on a map for a request.</td>
<td>After the driver accepts an order, the location of the start and destination of the rider and the route will be displayed on the map. The driver can check it on the main interface.</td>
<td>5</td>
<td>Medium</td>
<td>Unfinished</td>
</tr>
</tbody>
</table>

## Payment

<table class="table table-striped table-bordered">
<thead>
<tr>
<th>ID</th>
<th>User Needs</th>
<th>Rationale</th>
<th>Story Points</th>
<th>Risk Level</th>
<th>Status</th>
</tr>
</thead>
<tbody>
<tr>
<td>US 08.01.01</td>
<td>As a rider I wish to generate a QR-Bucks QR Code for my driver to scan to pay them.</td>
<td>After arriving at the destination, the driver can generate a QR code for the rider to scan according to the amount needed to be paid.</td>
<td>8</td>
<td>High</td>
<td>Unfinished</td>
</tr>
<tr>
<td>US US 08.02.01</td>
<td>As a driver I want to scan my rider's QR-Bucks to get paid!</td>
<td>Rider pays by scanning the QR code on the driver's mobile phone after arriving destination.</td>
<td>5</td>
<td>Medium</td>
<td>Unfinished</td>
</tr>
</tbody>
</table>