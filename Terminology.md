The following are definitions of items, models, products, etc..., related to our system's architecture.

### Channel

An organization registered with our platform. Examples would be _Ted_, _Kiva_, _Change.org_, _Santa Clara University_, _Los Gatos_, etc...

### Interest

Functioning as filters, _interests_ are function similar to channels, however, a feed from an interest may be made up of items from many different channels. Examples: _local_, _political_, _serendipity_, etc...

### Feed

A _feed_ list a items organized by organization, interest area, etc... Each item has certain information associated with it, like a title, description, image, and in the case of _Serendipity_, action objects which allow users to interact with items in a feed.

### Atom

A _atom_ is an individual item in a feed (similar to an _atom_ in an RSS feed). What differentiates these is the action object (also called a _quark_) associated with each one, based on it's particular action verb. 

### Quark

A _quark_ is a sub-piece of an _atom_ that defines the action a user can take, and what particular info is needed for that action. Just as real quarks come in different "flavors", these quarks each have different flavors relevant to their action type.

### Serendipity

_Serendipity_ is the internal name of the custom recommendation algorithm associated with the product. 

**Background:** The name derives from the discovery and personalization aspects of the recommendation engine...all with the goal of creating "engineered serendipity" for the user.