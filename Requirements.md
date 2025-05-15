# Requirements

## Domain Model
The domain model outlines the key entities and relationships within the system.

<img width="2066" alt="ER-Diagram_Sys2_Copy" src="https://github.com/user-attachments/assets/db9b4c48-2c4d-48b1-b133-a1331d1ad0c9" />

## user
Represents a registered user of the system. A user can belong to a household, send and receive membership requests, and receive notifications.

## household
A group that contains users and storage. It can also include unregistered household members.

## storage
Each household has one storage that contains multiple items.

## item
Represents physical items stored within a household's storage.

## membership_request
A request sent from one user to another to join a household.

## notification
Sent to users to inform them about relevant events or actions.

## incident
Linked to scenarios, incidents are actual events the system tracks or reacts to.

## scenario
Represents predefined scenarios that can have multiple related incidents.

## unregistered_household_member
Individuals linked to a household who don’t have an account.

## news
Contains news articles related to crisis preparedness. Stores title, content, and metadata like source and date.

## map_icon
Represents visual markers on the map. Contains geographical coordinates, type, and optional contact/info fields.


## User Stories Overview

### User Story 1
<img width="534" alt="Screenshot 2025-05-15 at 13 13 24" src="https://github.com/user-attachments/assets/0f9ce6e2-7e90-4790-abcd-f0b3f9b9f38f" />

<img width="528" alt="Screenshot 2025-05-15 at 13 13 41" src="https://github.com/user-attachments/assets/236e322c-e9e1-4eb7-81da-641598f36041" />

### User Story 2
<img width="534" alt="Screenshot 2025-05-15 at 13 13 24" src="https://github.com/user-attachments/assets/0f9ce6e2-7e90-4790-abcd-f0b3f9b9f38f" />
<img width="534" alt="Screenshot 2025-05-15 at 13 15 01" src="https://github.com/user-attachments/assets/041a4181-faa4-4834-a8f0-b55054f0f5d9" />

### User Story 3
<img width="534" alt="Screenshot 2025-05-15 at 13 13 24" src="https://github.com/user-attachments/assets/0f9ce6e2-7e90-4790-abcd-f0b3f9b9f38f" />
<img width="534" alt="Screenshot 2025-05-15 at 13 15 24" src="https://github.com/user-attachments/assets/9dcd37a9-e4ef-48a0-a904-2b4af1d4b4f9" />

### User Story 4
<img width="534" alt="Screenshot 2025-05-15 at 13 13 24" src="https://github.com/user-attachments/assets/0f9ce6e2-7e90-4790-abcd-f0b3f9b9f38f" />


<img width="532" alt="Screenshot 2025-05-15 at 13 16 56" src="https://github.com/user-attachments/assets/7a648c5a-ff0c-4837-a963-b9a3100461a3" />
<img width="531" alt="Screenshot 2025-05-15 at 13 17 17" src="https://github.com/user-attachments/assets/3db7a410-ed1e-4cbb-be6d-a491e1cc8e55" />

### User Story 5 
<img width="534" alt="Screenshot 2025-05-15 at 13 13 24" src="https://github.com/user-attachments/assets/0f9ce6e2-7e90-4790-abcd-f0b3f9b9f38f" />
<img width="531" alt="Screenshot 2025-05-15 at 13 18 23" src="https://github.com/user-attachments/assets/8b543df6-ea50-45ac-98b4-d2413dab2b21" />

### User Story 6
<img width="534" alt="Screenshot 2025-05-15 at 13 13 24" src="https://github.com/user-attachments/assets/0f9ce6e2-7e90-4790-abcd-f0b3f9b9f38f" />
<img width="534" alt="Screenshot 2025-05-15 at 13 18 55" src="https://github.com/user-attachments/assets/6a010de0-536d-4251-aa83-aef66d8cbe72" />

### User Story 7 
<img width="534" alt="Screenshot 2025-05-15 at 13 13 24" src="https://github.com/user-attachments/assets/0f9ce6e2-7e90-4790-abcd-f0b3f9b9f38f" />
<img width="535" alt="Screenshot 2025-05-15 at 13 22 22" src="https://github.com/user-attachments/assets/f65ba06f-ae1a-466a-9ef0-db8074bb4677" />

### User Story 8
<img width="534" alt="Screenshot 2025-05-15 at 13 13 24" src="https://github.com/user-attachments/assets/0f9ce6e2-7e90-4790-abcd-f0b3f9b9f38f" />

<img width="533" alt="Screenshot 2025-05-15 at 13 23 39" src="https://github.com/user-attachments/assets/83ba3724-b15d-4923-b4ab-d4bb0a7b2ca7" />


<img width="532" alt="Screenshot 2025-05-15 at 13 24 07" src="https://github.com/user-attachments/assets/e49d2c83-786c-4bbf-b8f8-38b944b6eb34" />

### User Story 9
<img width="534" alt="Screenshot 2025-05-15 at 13 13 24" src="https://github.com/user-attachments/assets/0f9ce6e2-7e90-4790-abcd-f0b3f9b9f38f" />
<img width="534" alt="Screenshot 2025-05-15 at 14 17 31" src="https://github.com/user-attachments/assets/12b552a4-21f6-4674-8f3a-8e3a01341dd3" />



### User Story 10
<img width="534" alt="Screenshot 2025-05-15 at 13 13 24" src="https://github.com/user-attachments/assets/0f9ce6e2-7e90-4790-abcd-f0b3f9b9f38f" />
<img width="533" alt="Screenshot 2025-05-15 at 13 25 08" src="https://github.com/user-attachments/assets/54a59012-5c63-4c47-b9b6-a4f762a12e3b" />

### User Story 11
<img width="534" alt="Screenshot 2025-05-15 at 13 13 24" src="https://github.com/user-attachments/assets/0f9ce6e2-7e90-4790-abcd-f0b3f9b9f38f" />

<img width="534" alt="Screenshot 2025-05-15 at 13 25 39" src="https://github.com/user-attachments/assets/5088f7b0-fcba-4ec1-a531-086df07ce087" />


### User Story 12

<img width="534" alt="Screenshot 2025-05-15 at 13 13 24" src="https://github.com/user-attachments/assets/0f9ce6e2-7e90-4790-abcd-f0b3f9b9f38f" />

<img width="533" alt="Screenshot 2025-05-15 at 13 26 28" src="https://github.com/user-attachments/assets/a4bf8e67-ef00-481b-a524-71e91b57e9e3" />
<img width="531" alt="Screenshot 2025-05-15 at 13 26 33" src="https://github.com/user-attachments/assets/7ad34105-61cd-48bc-963f-ff3602feb9d4" />

### User Story 13
<img width="534" alt="Screenshot 2025-05-15 at 13 13 24" src="https://github.com/user-attachments/assets/0f9ce6e2-7e90-4790-abcd-f0b3f9b9f38f" />
<img width="532" alt="Screenshot 2025-05-15 at 13 28 23" src="https://github.com/user-attachments/assets/c3de6712-cabd-4ac7-bd7a-2f3cb668b208" />


### User Story 14
<img width="534" alt="Screenshot 2025-05-15 at 13 13 24" src="https://github.com/user-attachments/assets/0f9ce6e2-7e90-4790-abcd-f0b3f9b9f38f" />
<img width="534" alt="Screenshot 2025-05-15 at 13 29 22" src="https://github.com/user-attachments/assets/44f2c8ad-fb37-4fbf-b7f8-3c1da2dcf1bf" />

### User Story 15

<img width="534" alt="Screenshot 2025-05-15 at 13 13 24" src="https://github.com/user-attachments/assets/0f9ce6e2-7e90-4790-abcd-f0b3f9b9f38f" />
<img width="531" alt="Screenshot 2025-05-15 at 13 30 01" src="https://github.com/user-attachments/assets/8b9e1cd6-f86e-4ce6-aaa0-77683480c496" />

### User Story 16
<img width="534" alt="Screenshot 2025-05-15 at 13 13 24" src="https://github.com/user-attachments/assets/0f9ce6e2-7e90-4790-abcd-f0b3f9b9f38f" />
<img width="533" alt="Screenshot 2025-05-15 at 13 30 31" src="https://github.com/user-attachments/assets/ff076dad-78ae-46ed-925b-1d9a31909a14" />

<img width="533" alt="Screenshot 2025-05-15 at 13 30 37" src="https://github.com/user-attachments/assets/ce52ea32-043e-43a7-a503-aa444804a381" />



### User Story 17

<img width="534" alt="Screenshot 2025-05-15 at 13 13 24" src="https://github.com/user-attachments/assets/0f9ce6e2-7e90-4790-abcd-f0b3f9b9f38f" />

<img width="533" alt="Screenshot 2025-05-15 at 14 00 09" src="https://github.com/user-attachments/assets/c29c18c7-4eee-4db9-862b-74d4298653a7" />


### User Story 18
<img width="534" alt="Screenshot 2025-05-15 at 13 13 24" src="https://github.com/user-attachments/assets/0f9ce6e2-7e90-4790-abcd-f0b3f9b9f38f" />

<img width="533" alt="Screenshot 2025-05-15 at 14 01 06" src="https://github.com/user-attachments/assets/faba2cbc-4913-40ec-8796-df3ddd7ed925" />


### User Story 19
<img width="534" alt="Screenshot 2025-05-15 at 13 13 24" src="https://github.com/user-attachments/assets/0f9ce6e2-7e90-4790-abcd-f0b3f9b9f38f" />
<img width="533" alt="Screenshot 2025-05-15 at 14 02 47" src="https://github.com/user-attachments/assets/83973b31-5a89-4441-9fc8-7494ce65e1c3" />


### User Story 20
<img width="534" alt="Screenshot 2025-05-15 at 13 13 24" src="https://github.com/user-attachments/assets/0f9ce6e2-7e90-4790-abcd-f0b3f9b9f38f" />

<img width="532" alt="Screenshot 2025-05-15 at 14 04 23" src="https://github.com/user-attachments/assets/03547a14-c9bd-463a-af68-4fd422a1cee6" />


### User Story 21
<img width="534" alt="Screenshot 2025-05-15 at 13 13 24" src="https://github.com/user-attachments/assets/0f9ce6e2-7e90-4790-abcd-f0b3f9b9f38f" />

<img width="533" alt="Screenshot 2025-05-15 at 14 06 47" src="https://github.com/user-attachments/assets/55fab2cc-04b3-4a6e-8c15-40e69f9d0b69" />

### User Story 22
<img width="534" alt="Screenshot 2025-05-15 at 13 13 24" src="https://github.com/user-attachments/assets/0f9ce6e2-7e90-4790-abcd-f0b3f9b9f38f" />

<img width="532" alt="Screenshot 2025-05-15 at 14 07 11" src="https://github.com/user-attachments/assets/d55a4664-784b-4995-890b-1e86e75e98ad" />
<img width="532" alt="Screenshot 2025-05-15 at 14 07 48" src="https://github.com/user-attachments/assets/dab42554-977a-4a84-b502-94fa3c6d8f0a" />





### User Story 23
<img width="534" alt="Screenshot 2025-05-15 at 13 13 24" src="https://github.com/user-attachments/assets/0f9ce6e2-7e90-4790-abcd-f0b3f9b9f38f" />


<img width="538" alt="Screenshot 2025-05-15 at 14 09 59" src="https://github.com/user-attachments/assets/db61732e-7042-497e-9e04-a870261b906d" />

### User Story 24
<img width="534" alt="Screenshot 2025-05-15 at 13 13 24" src="https://github.com/user-attachments/assets/0f9ce6e2-7e90-4790-abcd-f0b3f9b9f38f" />

<img width="533" alt="Screenshot 2025-05-15 at 14 10 31" src="https://github.com/user-attachments/assets/8f516c4a-90c5-48aa-a1a6-bc653962406e" />
<img width="530" alt="Screenshot 2025-05-15 at 14 10 39" src="https://github.com/user-attachments/assets/6f2568d4-ce2b-4f24-9349-1668616fb2e7" />


### User Story 25
<img width="534" alt="Screenshot 2025-05-15 at 13 13 24" src="https://github.com/user-attachments/assets/0f9ce6e2-7e90-4790-abcd-f0b3f9b9f38f" />
<img width="532" alt="Screenshot 2025-05-15 at 14 12 04" src="https://github.com/user-attachments/assets/79e8a2b1-8512-4e5e-abb3-c5b7effa32a9" />


## Sequence Diagram







