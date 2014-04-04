Each [Atom](Terminology#atom) has an action object ([Quark](Terminology#quark)) associated with it...this is what a user can interact with. Action objects come in several different flavors (types), and in two classes &mdash;_active_ and _passive_.

**Active** action types have a callback url to send information related to taking the action (examples would include _vote_, which would require a _user object_, _yes/no_ response; or _buy_, which would require such things as a _payment object_, _address object_, _item_, etc...).

**Passive** action types do not send out information related to an action, rather, the user receives the information themselves (examples are _view_, _watch_, _learn_, etc...).

### Watch

Type: **_passive_** - Used for videos.

Color: light blue (#008cb7) ![light blue](http://www.social-inertia.com/images/color-008cb7.png)

| name | type | description |
|-----|----|-------|
| url | string | location of video to be played |
| length* | int | length of video in seconds |
| width* | int | width of viewing window in pixels |
| height* | int | height of viewing window in pixels |


***

### View

Type: **_passive_** - Used for generic resources, either videos, images, articles, etc...

Color: light blue (#008cb7) ![light blue](http://www.social-inertia.com/images/color-008cb7.png)

| name | type | description |
|-----|----|-------|
| url | string | location of resource to be viewed |


***

### Listen

Type: **_passive_** - Used for audio clips. Similar to _watch_.

Color: light blue (#008cb7) ![light blue](http://www.social-inertia.com/images/color-008cb7.png)

| name | type | description |
|-----|----|-------|
| url | string | location of audio to be played |
| length* | int | length of audio clip in seconds |
| volume* | int | starting volume (0 to 100) |
| transcript* | string | text transcript of audio content |


***

### Learn / Inform

Type: **_passive_** - Used to return a user to a website, article, etc..., with more information on an item.

Color: green (#7ec247) ![green](http://www.social-inertia.com/images/color-7ec247.png)

| name | type | description |
|-----|----|-------|
| url* | string | location of audio to be played |


***

### Email / Compose

Type: **_active_** - Used to contact someone related with an organization.

Color: blue (#)

| name | type | description |
|------|------|-------------|
| toEmail | mixed | (string) email address to send email to. (array) list of email addresses to send to. |
| toEmailCC* | mixed | same as _toEmail_ but puts addresses in CC field (default = _null_)|
| subject | string | subject line of email |
| body | string | body text of email (used as a template) |


***

### Sign

Type: **_active_** - Used for signing a petition (examples would be Change.org or MoveOn.org).

Color: red-orange (#d65b1f) ![red-orange](http://www.social-inertia.com/images/color-d65b1f.png)

| name | type | description |
|------|------|-------------|
| url* | string | location of page with document/petition that is being signed |
| callback | string | url to send info to |
| title | string | title of item to be signed |
| description | string | description of what is being signed |


***

### Back / Fund

Type: **_active_** - Used to support a project (examples would be Kickstarter, Indiegogo).

Color: <span style="color:blue">blue</span> (#76cc1e)![light blue](http://www.social-inertia.com/images/color-76cc1e.png)

| name | type | description |
|------|------|-------------|
| url | string | location of page with document/petition that is being signed |
| callback* | string | url to send info to |


***

### Buy / Purchase

Type: **_active_** - Used for purchasing goods and services.

Color: <span style="color:blue">blue</span> (#)

| name | type | description |
|------|------|-------------|
| url | string | location of page with more info on item |
| callback* | string | url to send callback info to |
| name | string | name of item to be purchased |
| description | string | description of item |
| images | mixed | (string) comma-separated list of image urls, or (array) an array of image urls |
| options* | mixed | multi-dimensional array of options |
| cost | float | cost of item to two decimal places |
| currency* | string | currency type for purchase. Default is 'USD' |


***

### Attend

Type: **_active_** - Used for signing up for an event.

Color: (#)

| name | type | description |
|------|------|-------------|
| url | string | location of page with more info on item |
| callback* | string | url to send callback info to |
| title | string | name of event |
| description | string | description of item |
| location | string | address of event |
| allDay* | binary | is this an all-day event? (default = _false_) |
| startDate | datetime | start of event |
| endDate | datetime | end of event (optional if allDay is _true_) |
| repeat* | string | repeat frequency (default = _once_) |

***

### Loan

Type: **_active_** - Used for micro-loans (an example would be Kiva).

Color: (#)

| name | type | description |
|------|------|-------------|
| url | string | location of page with more info on item |
| callback* | string | url to send callback info to |
| name* | string | name of item to be purchased |
| description* | string | description of item |
| images* | mixed | (string) comma-separated list of image urls, or (array) an array of image urls |
| options* | mixed | multi-dimensional array of options |

**Return Data**

| name | type | description |
|------|------|-------------|
| payment | [payment object] | a payment object containing either CC information, or some other method of payment |


***

### Register

Type: **_active_** - Used to register a user for an event, promotion, etc...

Color: dark teal (#0a697f)![dark teal](http://www.social-inertia.com/images/color-0a697f.png)

| name | type | description |
|------|------|-------------|
| url | string | location of page with more info on item |
| callback* | string | url to send callback info to |

**Return Data**

| name | type | description |
|------|------|-------------|
| user | [user object] | a user object with data containing their name, email, etc... |


***

### Subscribe

Type: **_active_** - Used to subscribe to something, such as a mailing list, magazine, etc...

Color: dark teal (#0a697f)![dark teal](http://www.social-inertia.com/images/color-0a697f.png)

| name | type | description |
|------|------|-------------|
| url | string | location of page with more info on item |
| callback* | string | url to send callback info to |

**Return Data**

| name | type | description |
|------|------|-------------|
| user | [user object] | a user object with data containing their name, email, etc... |


***

### Join

Type: **_active_** - Adds a user to a list (such as a mailing list, group, etc). Differs from Register in that it is not time or event-dependent, but rather, a long-term commitment. 

Color: dark teal (#0a697f)![dark teal](http://www.social-inertia.com/images/color-0a697f.png)

| name | type | description |
|------|------|-------------|
| url | string | location of page with more info on item |
| user | [user object] | a user object containing the user's information |
| callback | string | url to send callback info to |

**Return Data**

| name | type | description |
|------|------|-------------|
| user | [user object] | a user object with data containing their name, email, etc... |


***

### Vote / Take Poll

Type: **_active_** - Submit a response to a question

Color: purple (#a04db7)![dark teal](http://www.social-inertia.com/images/color-a04db7.png)

| name | type | description |
|------|------|-------------|
| url | string | location of page with more info on item |
| question* | string | question being asked |
| responses* | mixed | (string) a comma-delimited set of answers, or (array) an array of answers |
| multiple* | boolean | true or false can multiple responses be selected |
| callback* | string | url to send callback info to |

**Return Data**

| name | type | description |
|------|------|-------------|
| user | [user object] | a user object with data containing their name, email, etc... |
| response | mixed | an array of integers indicating which response was selected (0 for first item in array, 1 for second item, etc...). If _multiple_ is set to false, only one response is sent. |


***


### Respond / Survey / Give Opinion

Type: **_active_** - Submit a response to a survey

Color: purple (#a04db7)![dark teal](http://www.social-inertia.com/images/color-a04db7.png)

| name | type | description |
|------|------|-------------|
| url | string | location of page with more info on item |
| title | string | title of survey being conducted |
| questions | json | a json object of questions and valid response arrays. (See question array for more info.) |
| callback | string | url to send return data |

**Question Object**

| name | type | description |
|------|------|-------------|
| title | string | title of the question |
| type | string | what type of question is this |
| question | string | text of the question |
| responses | mixed | optional, depending on question type. Array of possible values |

**Example:**

`...
questions : [
{
'title' : 'Question 1',
'type' : 'multipleChoice',
'question' : 'How much chuck could a wood chuck chuck?',
'responses' : {'10', '17', 'Don't know'}
}
]
...`

**Return Data**

| name | type | description |
|------|------|-------------|
| user | [user object] | a user object with data containing their name, email, etc... |
| answers | json | an array of responses in order of question asked. Each response can be a bool, int, string, or null |


***

### Donate

Type: **_active_** - Used for giving donation to an organization.

Color: light blue (#1a6a7d) ![light blue](http://www.social-inertia.com/images/color-1a6a7d.png)

| name | type | description |
|------|------|-------------|
| url | string | location of page with more info on item |
| callback* | string | url to send callback info to |
| options* | mixed | multi-dimensional array of options |

**Return Data**

| name | type | description |
|------|------|-------------|
| payment | [payment object] | a payment object containing either CC information, or some other method of payment |


***

### Volunteer

Type: **_active_** - Used for registering to volunteer

| name | type | description |
|------|------|-------------|
| url | string | location of page with more info on item |
| callback* | string | url to send callback info to |

**Return Data**

| name | type | description |
|------|------|-------------|
| user | [user object] | a user object containing the info of the person signing up |


***


### Download / Install

Type: **_active_** - Used to add software to a system or get an app.

Color:

| name | type | description |
|------|------|-------------|
| url | string | location of item to be installed (.exe file, iTunes store link, Google Play link, etc...) |

## Social Actions

### Share

Type: **_active_** - Promote an item to your friends via social media.

### Tweet

Type: **_active_** - Promote an item to your friends via Twitter.

### Share

Type: **_active_** - Promote an item to your friends via Twitter.


***
\* = optional parameters